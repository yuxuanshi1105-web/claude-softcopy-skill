# Generate Chinese Software Copyright Application Form

Generate a 软件著作权申请表 (Software Copyright Application Form) from a GitHub repository.

## Usage
```
/ruanzhu <github_url>
```

## Arguments
- `github_url`: The GitHub repository URL (e.g., https://github.com/owner/repo)

## Instructions

When this command is invoked with a GitHub URL, follow these steps EXACTLY:

### Step 1: Parse and Validate URL
Extract owner and repo from the GitHub URL. The URL format should be `https://github.com/{owner}/{repo}`.

### Step 2: Fetch Repository Data
Use the WebFetch tool or curl to fetch data from GitHub API. Fetch ALL of these:

```bash
# Fetch repo info (description, created_at, pushed_at, topics, license, etc.)
curl -s "https://api.github.com/repos/{owner}/{repo}"

# Fetch languages (to determine programming languages and percentages)
curl -s "https://api.github.com/repos/{owner}/{repo}/languages"

# Fetch contributors (to determine 单独开发 vs 合作开发)
curl -s "https://api.github.com/repos/{owner}/{repo}/contributors?per_page=5"

# Fetch README content for description
curl -s "https://api.github.com/repos/{owner}/{repo}/readme" | jq -r '.content' | base64 -d
```

### Step 3: Clone and Count Lines of Code
Clone the repository and count lines of code:

```bash
# Create temp directory and clone
cd /tmp && rm -rf softcopy_temp && mkdir softcopy_temp && cd softcopy_temp
git clone --depth 1 "https://github.com/{owner}/{repo}.git" repo
cd repo

# Count lines of code (exclude common non-source files)
find . -type f \( -name "*.py" -o -name "*.js" -o -name "*.ts" -o -name "*.tsx" -o -name "*.jsx" -o -name "*.go" -o -name "*.java" -o -name "*.c" -o -name "*.cpp" -o -name "*.h" -o -name "*.hpp" -o -name "*.cs" -o -name "*.rb" -o -name "*.rs" -o -name "*.swift" -o -name "*.kt" -o -name "*.scala" -o -name "*.php" -o -name "*.vue" -o -name "*.svelte" \) -exec wc -l {} + 2>/dev/null | tail -1 | awk '{print $1}'
```

### Step 4: Extract Information & Fill Form

Map the extracted data to form fields:

| Field | How to Determine |
|-------|------------------|
| **软件全称** | Generate a proper Chinese name: `{RepoName}{软件类型}软件` (e.g., "Gemini CLI人工智能命令行工具软件") |
| **软件简称** | Use repo name directly (e.g., "Gemini CLI") |
| **版本号** | Use latest tag or "V1.0" if no tags |
| **开发完成日期** | Use `pushed_at` or `created_at` from API, format as YYYY/M/D |
| **首次发表日期** | Same as 开发完成日期 for public repos |
| **首次发表地点** | Detect from owner location or use "美国" for US companies, "中国" for Chinese |
| **编程语言** | List top 3 languages from languages API (e.g., "TypeScript、JavaScript、Python") |
| **源程序量** | Lines of code count + "行" |
| **开发目的** | Generate from repo description, explain the purpose in 1-2 sentences |
| **面向领域/行业** | Detect from topics/description (软件开发、人工智能、云计算、etc.) |
| **软件的主要功能** | Summarize from README, list main features |

### Step 5: Auto-Detect Checkboxes

**开发方式:**
- ☑单独开发: If 1 main contributor (>90% commits)
- ☑合作开发: If multiple significant contributors

**软件分类:**
- ☑应用软件: Default for most repos
- ☑嵌入式软件: If topics include "embedded", "arduino", "iot"
- ☑中间件: If topics include "middleware", "api", "sdk"
- ☑操作系统: If topics include "os", "kernel", "operating-system"

**技术特点 (select ALL that apply):**
| Category | Keywords to Match |
|----------|-------------------|
| ☑APP | mobile, android, ios, app, flutter, react-native |
| ☑游戏软件 | game, gaming, unity, unreal, godot |
| ☑教育软件 | education, learning, course, tutorial |
| ☑金融软件 | finance, trading, payment, banking, fintech |
| ☑医疗软件 | health, medical, healthcare, clinical |
| ☑地理信息软件 | gis, map, geographic, location, geospatial |
| ☑云计算软件 | cloud, kubernetes, docker, serverless, aws, azure |
| ☑信息安全软件 | security, auth, encryption, firewall, identity |
| ☑大数据软件 | bigdata, data-processing, analytics, spark, hadoop |
| ☑人工智能软件 | ai, ml, machine-learning, deep-learning, llm, gpt, neural |
| ☑VR软件 | vr, ar, virtual-reality, augmented-reality, 3d |
| ☑5G软件 | 5g, telecom, network |
| ☑小程序 | miniprogram, wechat-miniprogram, weapp |
| ☑物联网软件 | iot, internet-of-things, smart-home, embedded |
| ☑智慧城市软件 | smart-city, urban, city |

### Step 6: Determine Development Environment

**开发的硬件环境:**
```
处理器：Intel Core i7-12700H；内存：64GB；磁盘：1TB NVMe SSD
```

**运行的硬件环境:**
- For CLI/server tools: `处理器：Intel Core i5及以上；内存：8GB及以上；磁盘：500MB可用空间`
- For heavy apps: `处理器：Intel Core i7及以上；内存：16GB及以上；磁盘：1GB可用空间`

**开发该软件的操作系统:**
- Detect from languages and CI config
- Default: `macOS、Windows、Linux`

**软件开发环境/开发工具:**
- Based on language:
  - TypeScript/JavaScript: `Visual Studio Code、Node.js、npm/yarn/pnpm`
  - Python: `Visual Studio Code、Python、pip`
  - Go: `Visual Studio Code、Go`
  - Java: `IntelliJ IDEA、JDK、Maven/Gradle`
  - etc.

**该软件的运行平台/操作系统:**
- CLI tools: `macOS、Windows、Ubuntu Linux、RedHat Linux`
- Web apps: `跨平台（Web浏览器）`
- Mobile: `iOS、Android`

**软件运行支撑环境/支持软件:**
- Based on dependencies (e.g., "Node.js 20.0.0及以上版本", "Python 3.10及以上版本")

### Step 7: Generate Technical Features Description

Write 3-5 technical highlights in this format:
```
{特点名称}-{特点描述}。
```

Example:
```
多认证方式-支持Google OAuth登录、API Key和服务账号三种认证方式，满足不同场景需求。
跨平台支持-支持macOS、Windows和Linux操作系统，提供多种安装方式。
开源架构-采用Apache 2.0开源许可证，支持社区贡献和二次开发。
```

### Step 8: Generate Excel File

Use Python with openpyxl to generate the xlsx file:

```python
import openpyxl
from openpyxl.styles import Font, Alignment, Border, Side
from datetime import datetime

# Load template or create new workbook
wb = openpyxl.Workbook()
ws = wb.active
ws.title = "软著申请表"

# Data structure - fill with extracted values
data = [
    ["填表内容", "", "备注"],
    ["权利取得方式", "☑原始取得     ☐继受取得", ""],
    ["软件全称", "{full_name}", ""],
    ["软件简称", "{short_name}", ""],
    ["版本号", "{version}", ""],
    ["权利范围", "☑全部权利     ☐部分权利", ""],
    ["软件分类", "{software_category}", ""],
    ["软件说明", "☑原创      ☐修改（含翻译软件、合成软件）", ""],
    ["开发方式", "{dev_method}", ""],
    ["开发完成日期", "{completion_date}", ""],
    ["发表状态", "☐未发表    ☑已发表", ""],
    ["首次发表日期", "{publish_date}", ""],
    ["首次发表地点", "{publish_location}", ""],
    ["开发的硬件环境", "{dev_hardware}", ""],
    ["运行的硬件环境", "{run_hardware}", ""],
    ["开发该软件的操作系统", "{dev_os}", ""],
    ["软件开发环境/开发工具", "{dev_tools}", ""],
    ["该软件的运行平台/操作系统", "{run_platform}", ""],
    ["软件运行支撑环境/支持软件", "{run_env}", ""],
    ["编程语言", "{languages}", ""],
    ["源程序量", "{loc}行", ""],
    ["开发目的", "{purpose}", ""],
    ["面向领域/行业", "{domain}", ""],
    ["软件的主要功能", "{main_functions}", ""],
    ["软件的技术特点", "{tech_categories}", ""],
    ["", "{tech_features}", ""],
    ["备注", "", ""],
]

# Write data and apply formatting
for row_idx, row_data in enumerate(data, 1):
    for col_idx, value in enumerate(row_data, 1):
        cell = ws.cell(row=row_idx, column=col_idx, value=value)
        cell.alignment = Alignment(wrap_text=True, vertical='top')

# Set column widths
ws.column_dimensions['A'].width = 25
ws.column_dimensions['B'].width = 80
ws.column_dimensions['C'].width = 15

# Style header and first column
for cell in ws[1]:
    cell.font = Font(bold=True)
for row in ws.iter_rows(min_row=2, max_col=1):
    for cell in row:
        cell.font = Font(bold=True)

# Add borders
thin_border = Border(
    left=Side(style='thin'), right=Side(style='thin'),
    top=Side(style='thin'), bottom=Side(style='thin')
)
for row in ws.iter_rows(min_row=1, max_row=len(data), max_col=3):
    for cell in row:
        cell.border = thin_border

# Save
output_path = f"C:/Users/shiyu/Downloads/{short_name}-软著申请表.xlsx"
wb.save(output_path)
```

### Step 9: Output Summary

After generating the file, output:

```
✅ 软著申请表已生成: {short_name}-软著申请表.xlsx
📁 保存位置: C:\Users\shiyu\Downloads\

=== 提取信息摘要 ===
软件全称: {full_name}
软件简称: {short_name}
版本号: {version}
编程语言: {languages}
源程序量: {loc}行
开发方式: {dev_method}
技术分类: {tech_categories_summary}
贡献者数量: {contributor_count}
```

## Checkbox Characters
- Checked: ☑ (U+2611)
- Unchecked: ☐ (U+2610)

## Example

Input:
```
/ruanzhu https://github.com/google-gemini/gemini-cli
```

Output:
```
✅ 软著申请表已生成: Gemini CLI-软著申请表.xlsx
📁 保存位置: C:\Users\shiyu\Downloads\

=== 提取信息摘要 ===
软件全称: Gemini CLI人工智能命令行工具软件
软件简称: Gemini CLI
版本号: V1.0
编程语言: TypeScript、JavaScript
源程序量: 66721行
开发方式: ☑合作开发
技术分类: APP、云计算软件、人工智能软件
贡献者数量: 50+
```
