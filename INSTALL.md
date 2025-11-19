# ShipIt Installation Guide

ShipIt is just markdown files - no dependencies, no build process. Installation means copying files.

## Quick Install

### For Claude Code

```bash
# From your project directory
cp -r /path/to/shipit/.claude .

# Done! You can now use:
# /architect
# /builder
# /tester
```

### For Gemini CLI

```bash
# From your project directory
cp -r /path/to/shipit/.gemini .

# Done! You can now use:
# /architect
# /builder
# /tester
```

## Recommended Install

For best experience, also copy personalities and workflows:

```bash
# Copy command files
cp -r /path/to/shipit/.claude .   # Or .gemini

# Copy personality definitions (referenced by commands)
cp -r /path/to/shipit/personalities .

# Copy workflow guides (helpful references)
cp -r /path/to/shipit/workflows .
```

Your project structure will be:

```
your-project/
  .claude/              # or .gemini/
    commands/
      architect.md
      builder.md
      tester.md
  personalities/
    architect.md
    builder.md
    tester.md
  workflows/
    architect/
      brainstorm-and-document.md
      plan-and-specify.md
    builder/
      implement-from-spec.md
    tester/
      validate-against-spec.md
  [your code files...]
```

## Platform-Specific Instructions

### Claude Code

Claude Code automatically discovers slash commands in `.claude/commands/`:

1. Copy `.claude/` folder to your project root
2. Restart Claude Code or run `/help` to refresh commands
3. Run `/architect`, `/builder`, or `/tester`

**File References:**
Claude Code commands use `{{file:personalities/architect.md}}` to include personality files. This requires the `personalities/` folder.

### Gemini CLI

Gemini CLI automatically discovers slash commands in `.gemini/commands/`:

1. Copy `.gemini/` folder to your project root
2. Restart Gemini CLI or reload commands
3. Run `/architect`, `/builder`, or `/tester`

**Inline Content:**
Gemini commands have personality content inline (not referenced), so the `personalities/` folder is optional.

## Verification

Test your installation:

```bash
# List available commands
/help

# Should show:
# /architect - Activate Architect personality for specification and design
# /builder - Activate Builder personality for precision implementation
# /tester - Activate Tester personality for spec validation

# Test a command
/architect

# You should see the architect personality activation message
```

## Customization After Install

### Customize for Your Team

```bash
# Edit personalities to match your tech stack
nano personalities/architect.md

# Add section:
## Your Tech Stack
- Language: [Your language]
- Framework: [Your framework]
- Database: [Your database]
```

### Add Custom Workflows

```bash
# Create custom workflow
nano workflows/architect/your-custom-workflow.md

# Reference it in your work
/architect
> "Follow the your-custom-workflow"
```

### Version Control

Add to your `.gitignore` if you want to keep ShipIt project-specific:

```gitignore
# Don't commit ShipIt files (team members install separately)
.claude/commands/
.gemini/commands/
personalities/
workflows/
```

Or commit them if you want team-wide standard:

```bash
# Commit to share with team
git add .claude/ personalities/ workflows/
git commit -m "Add ShipIt spec-driven development framework"
```

## Multiple Projects

### Option 1: Install in Each Project

```bash
# Project 1
cd ~/projects/app1
cp -r ~/shipit/.claude .

# Project 2
cd ~/projects/app2
cp -r ~/shipit/.claude .
```

**Pros:**
- Customize per project
- Changes don't affect other projects

**Cons:**
- Must update each project separately

### Option 2: Global Install (Symlink)

```bash
# Install once globally
mkdir -p ~/.shipit
cp -r /path/to/shipit/* ~/.shipit/

# Symlink in each project
cd ~/projects/app1
ln -s ~/.shipit/.claude .claude
ln -s ~/.shipit/personalities personalities
ln -s ~/.shipit/workflows workflows

cd ~/projects/app2
ln -s ~/.shipit/.claude .claude
ln -s ~/.shipit/personalities personalities
ln -s ~/.shipit/workflows workflows
```

**Pros:**
- Update once, affects all projects
- Consistent across projects

**Cons:**
- Can't customize per project
- Some tools don't follow symlinks

## Updating ShipIt

When new versions of ShipIt are released:

```bash
# Backup your customizations
cp -r .claude .claude.backup
cp -r personalities personalities.backup

# Pull new version
cd /path/to/shipit
git pull

# Copy updates to your project
cd ~/your-project
cp -r /path/to/shipit/.claude .
cp -r /path/to/shipit/personalities .
cp -r /path/to/shipit/workflows .

# Merge your customizations if needed
# Compare .backup files with new files
```

## Uninstalling

```bash
# Remove ShipIt files
rm -rf .claude/commands/architect.md
rm -rf .claude/commands/builder.md
rm -rf .claude/commands/tester.md
rm -rf personalities/
rm -rf workflows/

# Or remove everything
rm -rf .claude
rm -rf .gemini
rm -rf personalities
rm -rf workflows
```

## Troubleshooting

### Commands Not Showing Up

**Claude Code:**
1. Verify `.claude/commands/` exists in project root
2. Check file permissions (should be readable)
3. Restart Claude Code
4. Run `/help` to refresh

**Gemini CLI:**
1. Verify `.gemini/commands/` exists in project root
2. Check file permissions
3. Restart Gemini CLI
4. Check for command conflicts

### File Reference Errors

```
Error: File not found: personalities/architect.md
```

**Fix:**
```bash
# Copy personalities folder
cp -r /path/to/shipit/personalities .
```

Claude Code commands use `{{file:...}}` references. Ensure referenced files exist.

### Permission Errors

```bash
# Fix permissions
chmod -R 644 .claude/commands/*.md
chmod -R 644 personalities/*.md
chmod -R 644 workflows/**/*.md
```

### Command Conflicts

If you have existing commands named `/architect`, `/builder`, or `/tester`:

1. Rename ShipIt commands:
```bash
mv .claude/commands/architect.md .claude/commands/spec-architect.md
# Update frontmatter 'description' in file
```

2. Or rename your existing commands

## Advanced Setup

### Team Configuration

Create a team repo for shared ShipIt configuration:

```bash
# team-shipit-config/
.claude/
  commands/
    architect.md      # Team-customized
    builder.md
    tester.md
personalities/
  architect.md        # Team standards
  builder.md
  tester.md
workflows/
  architect/
    team-api-design.md  # Team-specific workflows
    team-security.md
  builder/
    team-implementation.md
  tester/
    team-testing.md
README.md            # Team usage guide
```

Team members install:

```bash
git clone https://github.com/your-team/shipit-config
cd your-project
cp -r ../shipit-config/.claude .
cp -r ../shipit-config/personalities .
cp -r ../shipit-config/workflows .
```

### CI/CD Integration

```yaml
# .github/workflows/shipit-validate.yml
name: Validate Spec Coverage

on: [pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Check for specs
        run: |
          # Ensure specs exist for new features
          if [ ! -f "specs/feature.md" ]; then
            echo "Error: No spec found. Run /architect first!"
            exit 1
          fi
      - name: Run tests
        run: npm test
      - name: Check coverage
        run: |
          # Ensure 80%+ coverage
          npm test -- --coverage --coverageThreshold='{"global":{"lines":80}}'
```

## Next Steps

1. ✅ Installation complete
2. Read [QUICKREF.md](QUICKREF.md) for quick reference
3. Read [USAGE.md](USAGE.md) for detailed usage guide
4. Try a small feature:
   ```bash
   /architect
   > "I want to add a simple calculator function"
   ```

---

**Installation complete! Start shipping with confidence.** 🚀
