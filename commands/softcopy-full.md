# Generate Complete Chinese Software Copyright Application Materials

Generate ALL materials required for Chinese software copyright (软著) application from a local codebase:
1. **软著申请表** (Application Form) - Excel file
2. **源代码文档** (Source Code Document) - Word file with first 30 + last 30 pages
3. **用户说明手册** (User Manual) - Word file with software documentation

## Usage
```
/softcopy-full [path]
```

## Arguments
- `path`: Optional path to the codebase. If not provided, uses current working directory.

---

## CRITICAL: Chinese Font Handling

**IMPORTANT**: All Word documents MUST use Chinese-compatible fonts to prevent characters displaying as boxes (□).

Required font settings for all text runs in Word documents:
```python
from docx.oxml.ns import qn

def set_chinese_font(run, font_name='SimSun', size=12, bold=False):
    """Set font for Chinese text - MUST be used for all text runs"""
    run.font.name = font_name
    run.font.size = Pt(size)
    run.font.bold = bold
    # CRITICAL: Set eastAsia font for Chinese character support
    run._element.rPr.rFonts.set(qn('w:eastAsia'), font_name)
```

**Font guidelines:**
- Title text: Use `SimHei` (黑体) - bold, larger size
- Body text: Use `SimSun` (宋体) - regular weight
- Code blocks: Use `Courier New` or `Consolas`
- NEVER leave font as None - always explicitly set fonts

---

## PHASE 1: Analyze Codebase

### Step 1.1: Identify Project
```bash
# Get project path
PROJECT_PATH="${ARGUMENTS:-$(pwd)}"
cd "$PROJECT_PATH"

# Get project name
PROJECT_NAME=$(basename "$PROJECT_PATH")
echo "Project: $PROJECT_NAME"
echo "Path: $PROJECT_PATH"
```

### Step 1.2: Detect Project Configuration
Read configuration files to extract metadata:
- **package.json** (Node.js) → name, version, description, engines
- **pyproject.toml** / **setup.py** (Python) → name, version, description
- **go.mod** (Go) → module name, go version
- **Cargo.toml** (Rust) → name, version, description
- **pom.xml** / **build.gradle** (Java) → artifactId, version
- **composer.json** (PHP) → name, version, description

### Step 1.3: Read README
```bash
# Find and read README
cat README.md README.zh.md README.txt readme.md 2>/dev/null | head -500
```

### Step 1.4: Count Source Code Lines
```bash
# Count lines excluding dependencies and build artifacts
find . -type f \( \
  -name "*.py" -o -name "*.js" -o -name "*.ts" -o -name "*.tsx" -o -name "*.jsx" \
  -o -name "*.go" -o -name "*.java" -o -name "*.c" -o -name "*.cpp" -o -name "*.h" \
  -o -name "*.cs" -o -name "*.rb" -o -name "*.rs" -o -name "*.swift" -o -name "*.kt" \
  -o -name "*.scala" -o -name "*.php" -o -name "*.vue" -o -name "*.svelte" \
\) \
  -not -path "*/node_modules/*" \
  -not -path "*/venv/*" \
  -not -path "*/.venv/*" \
  -not -path "*/dist/*" \
  -not -path "*/build/*" \
  -not -path "*/.git/*" \
  -not -path "*/target/*" \
  -not -path "*/vendor/*" \
  -not -name "*.test.*" \
  -not -name "*.spec.*" \
  -exec wc -l {} + 2>/dev/null | tail -1
```

### Step 1.5: Detect Programming Languages
```bash
# Count files by extension
find . -type f \
  -not -path "*/node_modules/*" \
  -not -path "*/.git/*" \
  -not -path "*/dist/*" \
  | sed 's/.*\.//' | sort | uniq -c | sort -rn | head -15
```

Map to language names:
- `.ts`, `.tsx` → TypeScript
- `.js`, `.jsx` → JavaScript
- `.py` → Python
- `.go` → Go
- `.java` → Java
- `.c`, `.h` → C
- `.cpp`, `.hpp` → C++
- `.rs` → Rust
- `.cs` → C#
- `.rb` → Ruby
- `.php` → PHP
- `.swift` → Swift
- `.kt` → Kotlin
- `.vue` → Vue.js
- `.svelte` → Svelte

### Step 1.6: Analyze Git History
```bash
# Get contributor count
git shortlog -s -n --all 2>/dev/null | wc -l

# Get top contributors
git shortlog -s -n --all 2>/dev/null | head -5

# Get last commit date
git log -1 --format=%cd --date=format:'%Y/%m/%d' 2>/dev/null
```

---

## PHASE 2: Generate Application Form (软著申请表)

### Step 2.1: Prepare Form Data

Extract and generate all required fields:

| Field | Source |
|-------|--------|
| 软件全称 | `{ProjectName}{类型}软件` (e.g., "Gemini CLI人工智能命令行工具软件") |
| 软件简称 | Project name from config |
| 版本号 | Version from config or "V1.0" |
| 编程语言 | Top 3 languages separated by 、|
| 源程序量 | Line count + "行" |
| 开发完成日期 | Last commit date or current date (YYYY/M/D) |
| 首次发表日期 | Same as completion date |
| 首次发表地点 | "中国" (default) |
| 开发方式 | ☑单独开发 (1 contributor) or ☑合作开发 (2+) |
| 软件分类 | ☑应用软件 (default) |
| 开发目的 | From README/description |
| 面向领域/行业 | Detect from keywords |
| 主要功能 | Extract from README |
| 技术特点 | Detect from keywords + generate descriptions |

**Technical Feature Categories** (check all that apply):
| Category | Keywords |
|----------|----------|
| ☑APP | mobile, android, ios, flutter, react-native |
| ☑游戏软件 | game, unity, unreal, godot |
| ☑教育软件 | education, learning, course |
| ☑金融软件 | finance, trading, payment, banking |
| ☑医疗软件 | health, medical, healthcare |
| ☑地理信息软件 | gis, map, geographic, location |
| ☑云计算软件 | cloud, kubernetes, docker, serverless |
| ☑信息安全软件 | security, auth, encryption, identity |
| ☑大数据软件 | bigdata, analytics, spark, hadoop |
| ☑人工智能软件 | ai, ml, machine-learning, llm, gpt |
| ☑VR软件 | vr, ar, virtual-reality, 3d |
| ☑5G软件 | 5g, telecom, network |
| ☑小程序 | miniprogram, wechat, weapp |
| ☑物联网软件 | iot, smart-home, mqtt |
| ☑智慧城市软件 | smart-city, urban |

**Environment Fields:**
- 开发的硬件环境: `处理器：Intel Core i7-12700H；内存：64GB；磁盘：1TB NVMe SSD`
- 运行的硬件环境: Based on project type
- 开发该软件的操作系统: `macOS、Windows、Linux`
- 软件开发环境/开发工具: Based on language
- 该软件的运行平台/操作系统: Based on project type
- 软件运行支撑环境/支持软件: From config (e.g., "Node.js 20.0.0及以上版本")

### Step 2.2: Generate Excel File

```python
import openpyxl
from openpyxl.styles import Font, Alignment, Border, Side
import os

# Create workbook
wb = openpyxl.Workbook()
ws = wb.active
ws.title = "软著申请表"

# Form data (replace placeholders with actual values)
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
    ["首次发表地点", "中国", ""],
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

# Write and format
for row_idx, row_data in enumerate(data, 1):
    for col_idx, value in enumerate(row_data, 1):
        cell = ws.cell(row=row_idx, column=col_idx, value=value)
        cell.alignment = Alignment(wrap_text=True, vertical='top')

ws.column_dimensions['A'].width = 25
ws.column_dimensions['B'].width = 80
ws.column_dimensions['C'].width = 15

# Save - use English filename to avoid encoding issues on Windows
wb.save(f"C:/Users/shiyu/Downloads/{short_name}-softcopy-form.xlsx")
```

---

## PHASE 3: Generate Source Code Document (源代码文档)

### Requirements:
- First 30 pages + Last 30 pages of source code
- Each page: minimum 50 lines of code
- Header on each page: `{软件名称} {版本号}`
- Page numbers at bottom
- **MUST use Chinese-compatible fonts**

### Step 3.1: Collect Source Files

```bash
# Get all source files sorted by path
find . -type f \( \
  -name "*.py" -o -name "*.js" -o -name "*.ts" -o -name "*.tsx" -o -name "*.jsx" \
  -o -name "*.go" -o -name "*.java" -o -name "*.c" -o -name "*.cpp" -o -name "*.h" \
  -o -name "*.cs" -o -name "*.rb" -o -name "*.rs" -o -name "*.swift" -o -name "*.kt" \
  -o -name "*.php" -o -name "*.vue" -o -name "*.svelte" \
\) \
  -not -path "*/node_modules/*" \
  -not -path "*/venv/*" \
  -not -path "*/dist/*" \
  -not -path "*/build/*" \
  -not -path "*/.git/*" \
  -not -path "*/target/*" \
  -not -name "*.test.*" \
  -not -name "*.spec.*" \
  | sort
```

### Step 3.2: Generate Word Document

```python
# -*- coding: utf-8 -*-
from docx import Document
from docx.shared import Pt, Cm
from docx.enum.text import WD_ALIGN_PARAGRAPH
from docx.oxml.ns import qn
import os
import glob

# Configuration
SOFTWARE_NAME = "{软件全称}"
VERSION = "{版本号}"
LINES_PER_PAGE = 50
PROJECT_PATH = "{project_path}"

# Create document
doc = Document()

# Set page margins
for section in doc.sections:
    section.top_margin = Cm(2.5)
    section.bottom_margin = Cm(2.5)
    section.left_margin = Cm(2.5)
    section.right_margin = Cm(2.5)

# CRITICAL: Helper function for Chinese fonts
def set_chinese_font(run, font_name='SimSun', size=12, bold=False):
    run.font.name = font_name
    run.font.size = Pt(size)
    run.font.bold = bold
    run._element.rPr.rFonts.set(qn('w:eastAsia'), font_name)

# Create header with Chinese font
header = doc.sections[0].header
header_para = header.paragraphs[0]
hr = header_para.add_run(SOFTWARE_NAME + " " + VERSION)
set_chinese_font(hr, 'SimSun', 10)
header_para.alignment = WD_ALIGN_PARAGRAPH.CENTER

# Collect source files
source_extensions = ['*.py', '*.rs', '*.swift', '*.ts', '*.js', '*.go', '*.java', '*.c', '*.cpp', '*.h']
source_files = []
for ext in source_extensions:
    pattern = os.path.join(PROJECT_PATH, '**', ext)
    source_files.extend(glob.glob(pattern, recursive=True))

# Filter out unwanted paths
exclude_patterns = ['node_modules', 'venv', '.venv', 'dist', 'build', '.git', 'target', '__pycache__', 'test', 'spec', 'tests']
filtered_files = [f for f in source_files if not any(x in f for x in exclude_patterns)]
filtered_files.sort()

# Read all code into lines
all_lines = []
for file_path in filtered_files:
    try:
        rel_path = os.path.relpath(file_path, PROJECT_PATH)
        with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
            lines = f.readlines()
            if lines:
                all_lines.append(f"// ===== {rel_path} =====")
                for line in lines:
                    all_lines.append(line.rstrip())
                all_lines.append("")
    except:
        pass

# Calculate pages
lines_for_front = 30 * LINES_PER_PAGE  # 1500 lines
lines_for_back = 30 * LINES_PER_PAGE   # 1500 lines
front_lines = all_lines[:lines_for_front]
total_lines = len(all_lines)
if total_lines > lines_for_front + lines_for_back:
    back_lines = all_lines[-lines_for_back:]
else:
    back_lines = all_lines[lines_for_front:]

# Helper for code paragraphs
def add_code_paragraph(doc, text):
    para = doc.add_paragraph()
    run = para.add_run(text)
    run.font.name = 'Consolas'
    run.font.size = Pt(9)
    para.paragraph_format.space_before = Pt(0)
    para.paragraph_format.space_after = Pt(0)
    para.paragraph_format.line_spacing = 1.0
    return para

# Title page
title = doc.add_paragraph()
title.alignment = WD_ALIGN_PARAGRAPH.CENTER
tr = title.add_run(SOFTWARE_NAME)
set_chinese_font(tr, 'SimHei', 22, True)

subtitle = doc.add_paragraph()
subtitle.alignment = WD_ALIGN_PARAGRAPH.CENTER
sr = subtitle.add_run("\n\n源代码文档\n\n")
set_chinese_font(sr, 'SimHei', 18)

version_para = doc.add_paragraph()
version_para.alignment = WD_ALIGN_PARAGRAPH.CENTER
vr = version_para.add_run("版本：" + VERSION + "\n日期：2025年12月24日")
set_chinese_font(vr, 'SimSun', 14)

doc.add_page_break()

# Front pages header
front_header = doc.add_paragraph()
fhr = front_header.add_run("【前30页源代码】")
set_chinese_font(fhr, 'SimHei', 14, True)
doc.add_paragraph()

# Write front pages
line_count = 0
for line in front_lines:
    add_code_paragraph(doc, line)
    line_count += 1
    if line_count % LINES_PER_PAGE == 0 and line_count < len(front_lines):
        doc.add_page_break()

# Separator
doc.add_page_break()
separator = doc.add_paragraph()
spr = separator.add_run("【后30页源代码】")
set_chinese_font(spr, 'SimHei', 14, True)
doc.add_paragraph()

# Write back pages
line_count = 0
for line in back_lines:
    add_code_paragraph(doc, line)
    line_count += 1
    if line_count % LINES_PER_PAGE == 0 and line_count < len(back_lines):
        doc.add_page_break()

# Save - use English filename to avoid encoding issues
doc.save(f"C:/Users/shiyu/Downloads/{short_name}-source-code.docx")
```

---

## PHASE 4: Generate User Manual (用户说明手册)

### Requirements:
- Comprehensive user documentation
- Header on each page: `{软件名称} {版本号} 用户说明手册`
- Professional documentation format
- **CRITICAL: All text MUST use Chinese-compatible fonts (SimSun/SimHei)**

### Step 4.1: Analyze Project for Manual Content

Read these files to extract content:
- README.md / README.zh.md
- docs/ folder contents
- CONTRIBUTING.md
- API documentation
- Configuration files
- Comments in main source files

### Step 4.2: Generate Manual Structure

The manual should include:
- 第一章 软件概述 (1.1-1.4)
- 第二章 运行环境 (2.1-2.3)
- 第三章 安装部署 (3.1-3.4)
- 第四章 功能说明 (4.1-4.4)
- 第五章 操作指南 (5.1-5.4)
- 第六章 API参考 (6.1-6.4)
- 第七章 常见问题 (7.1-7.3)
- 附录 A/B/C

### Step 4.3: Generate Word Document

```python
# -*- coding: utf-8 -*-
from docx import Document
from docx.shared import Pt, Cm
from docx.enum.text import WD_ALIGN_PARAGRAPH
from docx.oxml.ns import qn

SOFTWARE_NAME = "{软件全称}"
VERSION = "{版本号}"

doc = Document()

# Set default font for the document
doc.styles['Normal'].font.name = 'SimSun'
doc.styles['Normal']._element.rPr.rFonts.set(qn('w:eastAsia'), 'SimSun')

# Set page margins
for section in doc.sections:
    section.top_margin = Cm(2.5)
    section.bottom_margin = Cm(2.5)
    section.left_margin = Cm(3)
    section.right_margin = Cm(2.5)

# CRITICAL: Helper function for Chinese fonts
def set_chinese_font(run, font_name='SimSun', size=12, bold=False):
    """MUST be used for ALL text runs to ensure Chinese characters display correctly"""
    run.font.name = font_name
    run.font.size = Pt(size)
    run.font.bold = bold
    run._element.rPr.rFonts.set(qn('w:eastAsia'), font_name)

# Header with Chinese font
header = doc.sections[0].header
hp = header.paragraphs[0]
hr = hp.add_run(SOFTWARE_NAME + " " + VERSION + " 用户说明手册")
set_chinese_font(hr, 'SimSun', 10)
hp.alignment = WD_ALIGN_PARAGRAPH.CENTER

def add_title(text, size=14, bold=True):
    p = doc.add_paragraph()
    r = p.add_run(text)
    set_chinese_font(r, 'SimHei', size, bold)
    return p

def add_text(text, indent=True):
    p = doc.add_paragraph()
    r = p.add_run(text)
    set_chinese_font(r, 'SimSun', 12)
    if indent:
        p.paragraph_format.first_line_indent = Cm(0.74)
    p.paragraph_format.line_spacing = 1.5
    return p

def add_item(text):
    p = doc.add_paragraph()
    r = p.add_run(text)
    set_chinese_font(r, 'SimSun', 12)
    p.paragraph_format.left_indent = Cm(0.5)
    return p

def add_code(text):
    p = doc.add_paragraph()
    r = p.add_run(text)
    r.font.name = 'Courier New'
    r.font.size = Pt(10)
    p.paragraph_format.left_indent = Cm(1)
    return p

# ===== Title Page =====
p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run("\n\n\n\n")
r = p.add_run(SOFTWARE_NAME)
set_chinese_font(r, 'SimHei', 26, True)

p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run("\n")
r = p.add_run("用户说明手册")
set_chinese_font(r, 'SimHei', 22, True)
r = p.add_run("\n\n\n\n")

p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run("版本号: " + VERSION + "\n")
set_chinese_font(r, 'SimSun', 14)
r = p.add_run("编制日期: {date}")
set_chinese_font(r, 'SimSun', 14)
doc.add_page_break()

# ===== TOC =====
add_title("目  录", 16)
# Add TOC items using add_item or similar...

doc.add_page_break()

# ===== Generate all chapters =====
# Chapter 1: 软件概述
add_title("第一章 软件概述", 16)
add_title("1.1 软件简介", 14)
add_text("{从README提取的项目描述}")
# ... continue with all sections

# IMPORTANT: Always use add_title, add_text, add_item, add_code
# functions which properly set Chinese fonts

# Save - use English filename to avoid encoding issues on Windows
doc.save(f"C:/Users/shiyu/Downloads/{short_name}-user-manual.docx")
```

---

## PHASE 5: Output Summary

After generating all files, display:

```
============================================
     软件著作权申请材料生成完成
============================================

📁 生成文件位置: C:\Users\shiyu\Downloads\

📄 生成的文件:
   1. {short_name}-softcopy-form.xlsx    (申请表)
   2. {short_name}-source-code.docx      (源代码文档)
   3. {short_name}-user-manual.docx      (用户说明手册)

=== 软件信息摘要 ===
软件全称: {full_name}
软件简称: {short_name}
版本号: {version}
编程语言: {languages}
源程序量: {loc}行
开发方式: {dev_method}
软件分类: {software_category}
技术特点: {tech_categories}

=== 文档规格 ===
源代码文档: 共60页 (前30页 + 后30页)
用户说明手册: 7章 + 3个附录
每页行数: 源代码≥50行

=== 字体设置 ===
标题: SimHei (黑体)
正文: SimSun (宋体)
代码: Courier New

=== 下一步 ===
1. 检查生成的文件内容是否准确
2. 根据需要修改申请表中的具体信息
3. 确保源代码和说明手册页眉正确显示软件名称和版本号
4. 提交至中国版权保护中心进行登记

============================================
```

---

## Checkbox Characters
- Checked: ☑ (U+2611)
- Unchecked: ☐ (U+2610)

## Notes
- Automatically detects project type from configuration files
- Supports all major programming languages
- Works with local directories (no internet required)
- Generates properly formatted Word documents for submission
- Source code pages have consistent 50+ lines per page
- All documents include proper headers with software name and version
- **Uses English filenames to avoid Windows encoding issues**
- **All Chinese text uses SimSun/SimHei fonts with eastAsia attribute set**

## Troubleshooting

### Chinese characters display as boxes (□)
This happens when fonts are not properly set. Ensure:
1. Every text run uses `set_chinese_font()` function
2. The `w:eastAsia` attribute is set via `run._element.rPr.rFonts.set(qn('w:eastAsia'), font_name)`
3. Use SimSun for body text, SimHei for titles

### Filename encoding issues on Windows
Use English filenames for the output files (e.g., `project-source-code.docx` instead of `project-源代码.docx`)
