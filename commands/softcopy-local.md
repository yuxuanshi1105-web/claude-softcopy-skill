# Generate Chinese Software Copyright Application Form (Local Workspace)

Generate a 软件著作权申请表 (Software Copyright Application Form) from the current workspace folder.

## Usage
```
/softcopy-local
```

## Arguments
None - analyzes the current workspace directory

## Instructions

When this command is invoked, follow these steps EXACTLY:

### Step 1: Identify Current Workspace

Get the current directory and project information:

```bash
# Get current directory name (base name for project name)
basename "$(pwd)"

# Get full path
pwd
```

### Step 2: Detect Project Type and Read Metadata

Look for project configuration files and read them:

```bash
# Check for various project types
ls -la package.json pyproject.toml pom.xml go.mod Cargo.toml setup.py build.gradle composer.json 2>/dev/null || echo "Checking for config files..."
```

Read the appropriate files based on what exists:
- **package.json** → Node.js/JavaScript/TypeScript project
- **pyproject.toml** or **setup.py** → Python project
- **pom.xml** or **build.gradle** → Java project
- **go.mod** → Go project
- **Cargo.toml** → Rust project
- **composer.json** → PHP project

### Step 3: Extract Project Metadata

**For Node.js projects (package.json):**
```javascript
{
  "name": "project-name",           // → 软件简称
  "version": "1.0.0",               // → 版本号
  "description": "...",             // → 开发目的
  "keywords": ["ai", "cli"],        // → 技术特点分类
  "repository": {"url": "..."},     // → Reference
  "engines": {"node": ">=20.0.0"}   // → 运行支撑环境
}
```

**For Python projects (pyproject.toml):**
```toml
[tool.poetry]
name = "project-name"               # → 软件简称
version = "0.1.0"                   # → 版本号
description = "..."                 # → 开发目的

[tool.poetry.dependencies]
python = "^3.10"                    # → 运行支撑环境
```

**For Java projects (pom.xml):**
```xml
<artifactId>project-name</artifactId>  <!-- 软件简称 -->
<version>1.0.0</version>               <!-- 版本号 -->
<description>...</description>         <!-- 开发目的 -->
```

**For Go projects (go.mod):**
```
module github.com/user/project-name  // → 软件简称
go 1.21                              // → 运行支撑环境
```

**For Rust projects (Cargo.toml):**
```toml
[package]
name = "project-name"               # → 软件简称
version = "0.1.0"                   # → 版本号
description = "..."                 # → 开发目的
```

### Step 4: Read README for Project Description

Look for README files and extract key information:

```bash
# Find README
ls -la README.md README.zh.md README.txt readme.md 2>/dev/null
```

Extract from README:
- Project description/overview → 开发目的
- Main features → 软件的主要功能
- Technology stack → 编程语言、技术特点
- Installation requirements → 运行支撑环境

### Step 5: Count Lines of Code

Count source code lines, excluding dependencies and build artifacts:

```bash
# Count lines of code by file type
find . -type f \( \
  -name "*.py" -o -name "*.js" -o -name "*.ts" -o -name "*.tsx" -o -name "*.jsx" \
  -o -name "*.go" -o -name "*.java" -o -name "*.c" -o -name "*.cpp" -o -name "*.h" -o -name "*.hpp" \
  -o -name "*.cs" -o -name "*.rb" -o -name "*.rs" -o -name "*.swift" -o -name "*.kt" \
  -o -name "*.scala" -o -name "*.php" -o -name "*.vue" -o -name "*.svelte" -o -name "*.dart" \
\) \
  -not -path "*/node_modules/*" \
  -not -path "*/venv/*" \
  -not -path "*/.venv/*" \
  -not -path "*/env/*" \
  -not -path "*/dist/*" \
  -not -path "*/build/*" \
  -not -path "*/.git/*" \
  -not -path "*/target/*" \
  -not -path "*/vendor/*" \
  -not -path "*/__pycache__/*" \
  -not -path "*/bundle/*" \
  -exec wc -l {} + 2>/dev/null | tail -1 | awk '{print $1}'
```

### Step 6: Detect Programming Languages

Analyze file extensions to determine languages and their usage:

```bash
# Count files by extension and sort by frequency
find . -type f \
  -not -path "*/node_modules/*" \
  -not -path "*/venv/*" \
  -not -path "*/.venv/*" \
  -not -path "*/dist/*" \
  -not -path "*/build/*" \
  -not -path "*/.git/*" \
  -not -path "*/target/*" \
  -not -path "*/vendor/*" \
  | sed 's/.*\.//' | sort | uniq -c | sort -rn | head -20
```

Map extensions to languages:
- `.py` → Python
- `.js`, `.jsx`, `.mjs`, `.cjs` → JavaScript
- `.ts`, `.tsx` → TypeScript
- `.go` → Go
- `.java` → Java
- `.cpp`, `.cc`, `.cxx`, `.hpp` → C++
- `.c`, `.h` → C
- `.rs` → Rust
- `.rb` → Ruby
- `.php` → PHP
- `.cs` → C#
- `.swift` → Swift
- `.kt`, `.kts` → Kotlin
- `.scala` → Scala
- `.vue` → Vue.js
- `.svelte` → Svelte
- `.dart` → Dart

**编程语言 field:** List top 3 languages separated by 顿号 (e.g., "TypeScript、JavaScript、Python")

### Step 7: Determine Development Method (开发方式)

Analyze git history to determine if it's 单独开发 or 合作开发:

```bash
# Count total contributors
git shortlog -s -n --all 2>/dev/null | wc -l

# Get top contributor's commit count and percentage
total_commits=$(git rev-list --all --count 2>/dev/null)
top_contributor_commits=$(git shortlog -s -n --all 2>/dev/null | head -1 | awk '{print $1}')

# Show top 5 contributors
git shortlog -s -n --all 2>/dev/null | head -5
```

**Decision logic:**
- ☑单独开发: If only 1 contributor OR top contributor has ≥90% of commits
- ☑合作开发: If 2+ significant contributors (top contributor <90% of commits)

If not a git repo, default to ☑单独开发

### Step 8: Auto-Detect Software Category (软件分类)

Analyze project type and keywords to determine category:

**应用软件** (Default for most projects):
- CLI tools, desktop apps, mobile apps, web applications

**嵌入式软件**:
- Keywords: embedded, arduino, iot, firmware, microcontroller
- Files: `.ino`, `.hex`

**中间件**:
- Keywords: middleware, api, sdk, library, framework
- Has: package.json with "library" in description, or pom.xml with packaging=jar

**操作系统**:
- Keywords: os, kernel, operating-system, bootloader

### Step 9: Auto-Detect Technical Features (技术特点)

Scan README, package keywords, project description, and code for these categories:

| Category | Keywords to Match | Additional Checks |
|----------|-------------------|-------------------|
| ☑APP | mobile, android, ios, app, flutter, react-native, swift, kotlin | .xcodeproj/, android/, .apk |
| ☑游戏软件 | game, gaming, unity, unreal, godot, game-engine | .unity, UnityEngine |
| ☑教育软件 | education, learning, course, tutorial, elearning, training | |
| ☑金融软件 | finance, trading, payment, banking, fintech, cryptocurrency, blockchain | |
| ☑医疗软件 | health, medical, healthcare, clinical, hospital, patient | |
| ☑地理信息软件 | gis, map, geographic, location, geospatial, leaflet, mapbox | |
| ☑云计算软件 | cloud, kubernetes, k8s, docker, serverless, aws, azure, gcp, google-cloud | Dockerfile, k8s/, .yaml with "apiVersion" |
| ☑信息安全软件 | security, auth, authentication, encryption, firewall, oauth, identity, crypto | |
| ☑大数据软件 | bigdata, big-data, data-processing, analytics, spark, hadoop, etl | |
| ☑人工智能软件 | ai, ml, machine-learning, deep-learning, llm, gpt, neural, tensorflow, pytorch, openai, gemini | .ipynb, model/, weights/ |
| ☑VR软件 | vr, ar, virtual-reality, augmented-reality, 3d, webxr, oculus | |
| ☑5G软件 | 5g, telecom, network, telecommunications | |
| ☑小程序 | miniprogram, wechat-miniprogram, weapp, mini-program | |
| ☑物联网软件 | iot, internet-of-things, smart-home, embedded, mqtt, zigbee | |
| ☑智慧城市软件 | smart-city, urban, city, traffic, municipal | |

### Step 10: Determine Development & Runtime Environment

**开发的硬件环境:**
```
处理器：Intel Core i7-12700H；内存：64GB；磁盘：1TB NVMe SSD
```

**运行的硬件环境:**
Based on project type:
- CLI/server tools: `处理器：Intel Core i5及以上；内存：8GB及以上；磁盘：500MB可用空间`
- Heavy apps (AI, data processing): `处理器：Intel Core i7及以上；内存：16GB及以上；磁盘：1GB可用空间`
- Web apps: `处理器：Intel Core i3及以上；内存：4GB及以上；磁盘：100MB可用空间`
- Mobile apps: `对应移动设备处理器；内存：2GB及以上；磁盘：100MB可用空间`

**开发该软件的操作系统:**
Default: `macOS、Windows、Linux`

**软件开发环境/开发工具:**
Based on detected languages:
- TypeScript/JavaScript: `Visual Studio Code、Node.js、npm/yarn/pnpm`
- Python: `Visual Studio Code、Python、pip/poetry`
- Go: `Visual Studio Code、Go、Go Modules`
- Java: `IntelliJ IDEA、JDK、Maven/Gradle`
- C++: `Visual Studio、GCC/Clang、CMake`
- Rust: `Visual Studio Code、Rust、Cargo`
- C#: `Visual Studio、.NET SDK`
- Swift: `Xcode、Swift`
- Kotlin: `IntelliJ IDEA、Kotlin、Gradle`
- PHP: `Visual Studio Code、PHP、Composer`

**该软件的运行平台/操作系统:**
- CLI tools: `macOS、Windows、Ubuntu Linux、RedHat Linux`
- Web apps: `跨平台（Web浏览器）`
- Desktop apps: `Windows、macOS、Linux`
- Mobile apps (iOS): `iOS 13.0及以上版本`
- Mobile apps (Android): `Android 8.0及以上版本`
- Cross-platform mobile: `iOS、Android`

**软件运行支撑环境/支持软件:**
Extract from config files:
- Node.js: Check `package.json` engines → "Node.js 18.0.0及以上版本"
- Python: Check `pyproject.toml` or `setup.py` → "Python 3.10及以上版本"
- Java: Check `pom.xml` or `build.gradle` → "JRE 17及以上版本"
- .NET: Check `.csproj` → ".NET 8.0及以上版本"
- Go: Check `go.mod` → "Go 1.21及以上版本"
- Rust: Check `Cargo.toml` → "Rust 1.70及以上版本"

### Step 11: Generate Software Name (软件全称)

Create a proper Chinese full name by combining:
1. Project name (from folder/config)
2. Software type (based on detected category)
3. "软件" suffix

**Examples:**
- CLI tool → `{ProjectName}命令行工具软件`
- Web app → `{ProjectName}网络应用软件`
- Mobile app → `{ProjectName}移动应用软件`
- AI tool → `{ProjectName}人工智能软件`
- Data platform → `{ProjectName}数据分析平台软件`
- Library/SDK → `{ProjectName}开发工具包软件`

### Step 12: Generate Technical Features Description

Analyze the code, README, and architecture to write 3-5 technical highlights.

Format each as: `{特点名称}-{特点描述}。`

**Common patterns to look for:**
- Modular architecture → `模块化设计-采用模块化架构，支持插件扩展和自定义功能。`
- Cross-platform → `跨平台支持-支持Windows、macOS和Linux操作系统。`
- High performance → `高性能架构-采用异步处理和缓存机制，提升系统响应速度。`
- Microservices → `微服务架构-采用微服务设计，支持独立部署和横向扩展。`
- AI integration → `人工智能集成-集成先进AI模型，提供智能化功能支持。`
- Security → `安全加密-采用行业标准加密算法，保障数据传输和存储安全。`
- Real-time → `实时处理-支持实时数据处理和推送，确保数据时效性。`
- Open source → `开源架构-采用{License}开源许可证，支持社区贡献和二次开发。`
- Cloud-native → `云原生设计-采用容器化部署，支持Kubernetes编排和弹性伸缩。`
- API-first → `API优先-提供完整RESTful API，支持第三方系统集成。`

### Step 13: Extract Main Functions (软件的主要功能)

From README, extract 3-5 main features in Chinese. Format as bullet points or numbered list.

**Example:**
```
1. 支持多种AI模型接入，提供统一的命令行交互界面
2. 内置文件操作、Shell命令执行等工具集成
3. 支持MCP协议扩展，可接入自定义工具
4. 提供多种认证方式，包括OAuth、API Key等
5. 支持对话检查点，可保存和恢复会话
```

### Step 14: Determine Dates (开发完成日期/首次发表日期)

```bash
# Get the last commit date (if git repo)
git log -1 --format=%cd --date=format:'%Y/%m/%d' 2>/dev/null

# Or use current date
date +'%Y/%m/%d'
```

- 开发完成日期: Last commit date or current date
- 首次发表日期: Same as 开发完成日期 (for completed projects)

### Step 15: Generate Excel File

Use Python with openpyxl to generate the xlsx file:

```python
import openpyxl
from openpyxl.styles import Font, Alignment, Border, Side
from datetime import datetime
import os

# Get project name from current directory
project_dir = os.getcwd()
short_name = os.path.basename(project_dir)

# Create workbook
wb = openpyxl.Workbook()
ws = wb.active
ws.title = "软著申请表"

# Data structure - fill with extracted values from previous steps
# Replace {placeholders} with actual extracted data
data = [
    ["填表内容", "", "备注"],
    ["权利取得方式", "☑原始取得     ☐继受取得", ""],
    ["软件全称", "{full_name}", "例如：数据分析平台软件V1.0"],
    ["软件简称", "{short_name}", ""],
    ["版本号", "{version}", ""],
    ["权利范围", "☑全部权利     ☐部分权利", ""],
    ["软件分类", "{software_category}", "如：☑应用软件 ☐嵌入式软件 ☐中间件 ☐操作系统"],
    ["软件说明", "☑原创      ☐修改（含翻译软件、合成软件）", ""],
    ["开发方式", "{dev_method}", "☑单独开发 或 ☑合作开发"],
    ["开发完成日期", "{completion_date}", "格式：YYYY/M/D"],
    ["发表状态", "☐未发表    ☑已发表", ""],
    ["首次发表日期", "{publish_date}", "格式：YYYY/M/D"],
    ["首次发表地点", "中国", ""],
    ["开发的硬件环境", "{dev_hardware}", ""],
    ["运行的硬件环境", "{run_hardware}", ""],
    ["开发该软件的操作系统", "{dev_os}", ""],
    ["软件开发环境/开发工具", "{dev_tools}", ""],
    ["该软件的运行平台/操作系统", "{run_platform}", ""],
    ["软件运行支撑环境/支持软件", "{run_env}", ""],
    ["编程语言", "{languages}", "用顿号分隔，如：TypeScript、JavaScript、Python"],
    ["源程序量", "{loc}行", ""],
    ["开发目的", "{purpose}", "1-2句话说明开发该软件的目的"],
    ["面向领域/行业", "{domain}", "如：软件开发、人工智能、云计算等"],
    ["软件的主要功能", "{main_functions}", "列出3-5个主要功能"],
    ["软件的技术特点", "{tech_categories}", "如：☑人工智能软件 ☑云计算软件"],
    ["", "{tech_features}", "3-5个技术特点描述"],
    ["备注", "", ""],
]

# Write data to cells
for row_idx, row_data in enumerate(data, 1):
    for col_idx, value in enumerate(row_data, 1):
        cell = ws.cell(row=row_idx, column=col_idx, value=value)
        cell.alignment = Alignment(wrap_text=True, vertical='top')

# Set column widths
ws.column_dimensions['A'].width = 25
ws.column_dimensions['B'].width = 80
ws.column_dimensions['C'].width = 15

# Style header row
for cell in ws[1]:
    cell.font = Font(bold=True)

# Style first column (labels)
for row in ws.iter_rows(min_row=2, max_col=1):
    for cell in row:
        cell.font = Font(bold=True)

# Add borders to all cells
thin_border = Border(
    left=Side(style='thin'),
    right=Side(style='thin'),
    top=Side(style='thin'),
    bottom=Side(style='thin')
)
for row in ws.iter_rows(min_row=1, max_row=len(data), max_col=3):
    for cell in row:
        cell.border = thin_border

# IMPORTANT: Use English filename to avoid Windows encoding issues
output_path = f"C:/Users/shiyu/Downloads/{short_name}-softcopy-form.xlsx"
wb.save(output_path)
print(f"✅ File saved to: {output_path}")
```

### Step 16: Output Summary

After generating the file, display a comprehensive summary:

```
✅ 软著申请表已生成: {short_name}-softcopy-form.xlsx
📁 保存位置: C:\Users\shiyu\Downloads\

=== 提取信息摘要 ===
软件全称: {full_name}
软件简称: {short_name}
版本号: {version}
编程语言: {languages}
源程序量: {loc}行
开发方式: {dev_method}
软件分类: {software_category}
技术特点: {tech_categories_list}
项目路径: {project_path}

=== 贡献者信息 ===
{contributor_summary}

=== 主要功能 ===
{main_functions_summary}
```

## Checkbox Characters
- Checked: ☑ (U+2611)
- Unchecked: ☐ (U+2610)

## Example Output

When run in the gemini-cli folder:

```
✅ 软著申请表已生成: gemini-cli-softcopy-form.xlsx
📁 保存位置: C:\Users\shiyu\Downloads\

=== 提取信息摘要 ===
软件全称: Gemini CLI人工智能命令行工具软件
软件简称: gemini-cli
版本号: V0.21.0
编程语言: TypeScript、TSX、JavaScript
源程序量: 86747行
开发方式: ☑合作开发
软件分类: ☑应用软件
技术特点: ☑人工智能软件 ☑云计算软件 ☑信息安全软件
项目路径: C:\Users\shiyu\software copyright\gemini-cli

=== 贡献者信息 ===
总贡献者: 50+
主要贡献者: gemini-cli-robot (403), christine betts (381), Tommaso Sciortino (338)

=== 主要功能 ===
1. 支持多种AI模型接入，提供统一的命令行交互界面
2. 内置文件操作、Shell命令执行、Web搜索等工具集成
3. 支持MCP协议扩展，可接入自定义工具
4. 提供多种认证方式，包括OAuth、API Key和Vertex AI
5. 支持对话检查点、令牌缓存等高级功能
```

## Notes

- Works with ANY programming language project
- Does NOT require GitHub repository
- Does NOT require internet connection
- Uses local files and git history only
- If not a git repo, uses file system metadata
- Supports monorepo and multi-package projects
- Automatically detects project type from files

## CRITICAL: Windows Filename Encoding

**ALWAYS use English filenames** to avoid encoding issues on Windows:

```python
# CORRECT - English filename
output_path = f"C:/Users/shiyu/Downloads/{short_name}-softcopy-form.xlsx"

# WRONG - Chinese filename may fail on Windows
output_path = f"C:/Users/shiyu/Downloads/{short_name}-软著申请表.xlsx"
```

Chinese characters in filenames can cause file creation to silently fail on Windows due to console encoding (GBK vs UTF-8).

## Troubleshooting

**File not created:**
- Use English filenames (see above)
- Check if Downloads folder exists
- Ensure no file with same name is open in Excel

**Chinese characters display as boxes in Excel:**
- This is rare with Excel (it has good font fallback)
- If needed, set cell font explicitly:
```python
from openpyxl.styles import Font
cell.font = Font(name='Microsoft YaHei')  # or 'SimSun'
```

**Permission errors:**
- Close the file if open in another program
- Use a different filename (e.g., add `-v2` suffix)
