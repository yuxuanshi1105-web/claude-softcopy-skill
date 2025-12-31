# Claude Code Softcopy Skill

Claude Code skills for generating Chinese Software Copyright (软件著作权) application materials.

## Features

This skill package includes three commands:

| Command | Description |
|---------|-------------|
| `/softcopy-full [path]` | Generate ALL materials (application form, source code doc, user manual) from local codebase |
| `/softcopy <github-url>` | Generate application form from a GitHub repository URL |
| `/softcopy-local` | Generate application form from current workspace |

### Generated Documents

1. **软著申请表.xlsx** - Application form in Excel format
2. **源代码.docx** - Source code document (first 30 + last 30 pages)
3. **用户说明手册.docx** - User manual document

## Installation

### Method 1: Copy to User Commands (Personal Use)

Copy the command files to your Claude Code commands directory:

**Windows:**
```powershell
# Clone the repository
git clone https://github.com/YOUR_USERNAME/claude-softcopy-skill.git

# Copy to Claude commands directory
xcopy /E /I claude-softcopy-skill\commands %USERPROFILE%\.claude\commands
```

**macOS/Linux:**
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/claude-softcopy-skill.git

# Copy to Claude commands directory
cp -r claude-softcopy-skill/commands/* ~/.claude/commands/
```

### Method 2: Project-Level Installation (Team Sharing)

Add to your project's `.claude/commands/` directory:

```bash
# In your project root
mkdir -p .claude/commands
cp claude-softcopy-skill/commands/* .claude/commands/
git add .claude/commands
git commit -m "Add softcopy skills"
```

Anyone who clones your project will automatically have access to these skills.

## Usage

### Generate Full Application Materials

```
/softcopy-full /path/to/your/project
```

Or use current directory:
```
/softcopy-full
```

### Generate from GitHub Repository

```
/softcopy https://github.com/owner/repo
```

### Generate from Current Workspace

```
/softcopy-local
```

## Requirements

The following Python packages are required for document generation:

```bash
pip install openpyxl python-docx pyyaml
```

## Output Location

Generated files are saved to `C:\Users\shiyu\Downloads\` by default (configurable in the skill files).

## Auto-Detected Information

The skills automatically detect:
- Project name and version from config files (package.json, pyproject.toml, etc.)
- Programming languages used
- Lines of code count
- Development method (solo vs collaborative) from git history
- Technical categories based on keywords
- Main features from README

## Supported Project Types

- Node.js (package.json)
- Python (pyproject.toml, setup.py)
- Go (go.mod)
- Java (pom.xml, build.gradle)
- Rust (Cargo.toml)
- PHP (composer.json)
- And more...

## Contributing

Feel free to submit issues and pull requests to improve these skills.

## License

MIT License
