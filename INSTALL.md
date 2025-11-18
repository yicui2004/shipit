# ShipIt Installation Guide

ShipIt is just markdown files - no package manager, no dependencies, no build step. Just copy and use!

## Quick Start (30 seconds)

### For Claude Code

```bash
# Copy the .claude folder to your project
cp -r /path/to/shipit/.claude /path/to/your/project/

# Done! Start using it:
/coder    # Activate developer mode
/tester   # Activate tester mode
```

### For Gemini CLI

```bash
# Copy the .gemini folder to your project
cp -r /path/to/shipit/.gemini /path/to/your/project/

# Done! Start using it:
/coder    # Activate developer mode
/tester   # Activate tester mode
```

### Optional: Add Personalities & Workflows

```bash
# Copy personality definitions (referenced by commands)
cp -r /path/to/shipit/personalities /path/to/your/project/

# Copy workflow guides (helpful references)
cp -r /path/to/shipit/workflows /path/to/your/project/
```

## Installation Options

### Option 1: Project-Specific Installation

Install ShipIt in a specific project directory:

```bash
# Navigate to your project
cd /path/to/your/project

# For Claude Code
cp -r /path/to/shipit/.claude .

# For Gemini CLI
cp -r /path/to/shipit/.gemini .
```

### Option 2: Global Installation (All Projects)

Install ShipIt globally to use in any project:

#### Claude Code Global Setup

1. Create global commands directory (if not exists):
   ```bash
   mkdir -p ~/.claude/commands
   ```

2. Copy commands:
   ```bash
   cp shipit/.claude/commands/* ~/.claude/commands/
   ```

3. Copy personality files:
   ```bash
   cp -r shipit/personalities ~/shipit-personalities
   ```

4. Update command files to reference global personalities:
   ```bash
   # Edit ~/.claude/commands/coder.md
   # Change: {{file:personalities/developer.md}}
   # To: {{file:~/shipit-personalities/developer.md}}
   ```

#### Gemini CLI Global Setup

1. Create global commands directory (if not exists):
   ```bash
   mkdir -p ~/.gemini/commands
   ```

2. Copy commands:
   ```bash
   cp shipit/.gemini/commands/* ~/.gemini/commands/
   ```

### Option 3: Template Repository

Create a template repository with ShipIt pre-installed:

```bash
# Create template repo
mkdir my-dev-template
cd my-dev-template

# Copy ShipIt structure
cp -r /path/to/shipit/.claude .
cp -r /path/to/shipit/.gemini .
cp -r /path/to/shipit/personalities .
cp -r /path/to/shipit/workflows .

# Initialize git
git init
git add .
git commit -m "Add ShipIt framework"

# Push to GitHub as template
gh repo create my-dev-template --public --template
```

Now you can use this as a template for new projects!

## Verification

### Test Claude Code Installation

```bash
# In your project directory
ls -la .claude/commands/

# You should see:
# coder.md
# tester.md
```

### Test Gemini CLI Installation

```bash
# In your project directory
ls -la .gemini/commands/

# You should see:
# coder.md
# tester.md
```

## Directory Structure After Installation

```
your-project/
  .claude/              # Claude Code integration
    commands/
      coder.md
      tester.md
  .gemini/              # Gemini CLI integration
    commands/
      coder.md
      tester.md
  personalities/        # (Optional) Local personality definitions
    developer.md
    tester.md
  workflows/            # (Optional) Workflow guides
    developer/
    tester/
```

## Customization

### Customize Personalities

1. Copy personality files to your project:
   ```bash
   cp -r shipit/personalities ./
   ```

2. Edit personality definitions:
   ```bash
   # Customize developer personality
   nano personalities/developer.md

   # Customize tester personality
   nano personalities/tester.md
   ```

### Add Custom Workflows

1. Copy workflow templates:
   ```bash
   cp -r shipit/workflows ./
   ```

2. Add your own workflows:
   ```bash
   # Add custom developer workflow
   nano workflows/developer/my-custom-workflow.md

   # Add custom tester workflow
   nano workflows/tester/my-custom-workflow.md
   ```

## Troubleshooting

### Commands Not Showing Up

**Claude Code:**
- Ensure `.claude/commands/` exists in your project root
- Check file naming: `coder.md`, `tester.md`
- Restart Claude Code if needed

**Gemini CLI:**
- Ensure `.gemini/commands/` exists in your project root
- Check file naming: `coder.md`, `tester.md`
- Restart Gemini CLI if needed

### Personality Not Loading

- Check file path references in command files
- Ensure `personalities/` directory exists if using local personalities
- Verify file permissions (should be readable)

### File References Not Working

Claude Code uses `{{file:path}}` syntax:
```markdown
{{file:personalities/developer.md}}
```

Ensure:
- Path is relative to project root
- File exists and is readable
- No syntax errors in the file

## Uninstallation

To remove ShipIt from a project:

```bash
# Remove Claude Code integration
rm -rf .claude/commands/coder.md .claude/commands/tester.md

# Remove Gemini CLI integration
rm -rf .gemini/commands/coder.md .gemini/commands/tester.md

# Remove personalities (if installed locally)
rm -rf personalities/

# Remove workflows (if installed locally)
rm -rf workflows/
```

## Next Steps

After installation:

1. **Read** [USAGE.md](USAGE.md) for detailed usage instructions
2. **Try** `/coder` to activate developer mode
3. **Try** `/tester` to activate tester mode
4. **Explore** workflow guides in `workflows/` directory
5. **Customize** personalities to fit your workflow

## Support

- Issues: https://github.com/yourusername/shipit/issues
- Documentation: [README.md](README.md)
- Workflows: See `workflows/` directory

---

**Ready to ship code with confidence!** 🚀
