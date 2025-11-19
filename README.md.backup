# ShipIt 🚀

A terminal-based CLI framework with developer and tester personalities for Claude Code and Gemini CLI.

**Build it. Test it. Ship it.**

Inspired by [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD), ShipIt provides a streamlined, terminal-focused workflow system with just two essential personalities: Developer and Tester.

## Why ShipIt?

- **Simple & Focused**: Just two personalities - no complexity overhead
- **Terminal-First**: Pure CLI experience, works anywhere
- **Multi-Platform**: Claude Code and Gemini CLI support
- **Workflow-Driven**: Guided processes for common tasks
- **Easy to Customize**: Markdown files you can edit

## Features

- **Two Personalities**: Switch between Developer and Tester modes with specialized prompts
- **Simple Commands**: `/coder` and `/tester` to assume different roles
- **Multi-Platform**: Works with Claude Code and Gemini CLI
- **Terminal-Only**: Pure CLI experience, no IDE dependencies
- **Workflow-Driven**: Guided workflows for common dev and test tasks
- **Zero Dependencies**: Just markdown files - no installation needed

## Project Structure

```
shipit/
  .claude/
    commands/
      coder.md          # Developer personality
      tester.md         # Tester personality
  .gemini/
    commands/
      coder.md          # Developer personality
      tester.md         # Tester personality
  personalities/
    developer.md        # Developer personality definition
    tester.md           # Tester personality definition
  workflows/
    developer/
      implement-feature.md
      refactor-code.md
      debug-issue.md
    tester/
      create-test-plan.md
      write-tests.md
      review-coverage.md
  README.md
  INSTALL.md
  USAGE.md
  QUICKREF.md
```

## Installation

ShipIt is just markdown files - no npm install, no dependencies. Simply copy the files you need.

### For Claude Code

```bash
# Copy the .claude folder to your project
cp -r /path/to/shipit/.claude /path/to/your/project/

# That's it! Now you can use:
/coder    # Activate developer mode
/tester   # Activate tester mode
```

### For Gemini CLI

```bash
# Copy the .gemini folder to your project
cp -r /path/to/shipit/.gemini /path/to/your/project/

# That's it! Now you can use:
/coder    # Activate developer mode
/tester   # Activate tester mode
```

### Optional: Add Personalities & Workflows (Recommended)

```bash
# Copy personality definitions (referenced by commands)
cp -r /path/to/shipit/personalities /path/to/your/project/

# Copy workflow guides (helpful references)
cp -r /path/to/shipit/workflows /path/to/your/project/
```

**That's all!** No build steps, no configuration files, just copy and use.

## Usage

### Developer Mode (`/coder`)

```bash
/coder
```

Activates developer personality with workflows for:

**Feature Implementation**
- Requirements analysis
- Architecture design
- Clean code implementation
- Documentation

**Code Refactoring**
- Test coverage verification
- Code smell identification
- Incremental improvements
- Quality validation

**Debugging**
- Issue reproduction
- Root cause analysis
- Systematic fixing
- Regression prevention

### Tester Mode (`/tester`)

```bash
/tester
```

Activates tester personality with workflows for:

**Test Planning**
- Scenario identification
- Coverage strategy
- Test pyramid design
- Priority setting

**Test Implementation**
- Unit test writing
- Integration testing
- E2E test creation
- Mock/stub usage

**Coverage Analysis**
- Metrics review
- Gap identification
- Quality improvement
- Trend monitoring

### Complete Development Cycle

```bash
# 1. Implement feature
/coder
> "Implement user authentication"

# 2. Write tests
/tester
> "Create test plan for authentication"

# 3. Check coverage
/tester
> "Analyze test coverage"

# 4. Refine implementation
/coder
> "Refactor based on test insights"
```

See [USAGE.md](USAGE.md) for detailed usage guide.

## Workflows

Each personality includes detailed workflow guides:

### Developer Workflows
- **implement-feature.md** - Systematic feature development
- **refactor-code.md** - Safe code improvement
- **debug-issue.md** - Bug tracking and fixing

### Tester Workflows
- **create-test-plan.md** - Test strategy design
- **write-tests.md** - Test implementation guide
- **review-coverage.md** - Coverage analysis

All workflows are in the `workflows/` directory.

## Customization

ShipIt is fully customizable:

### Customize Personalities

```bash
# Copy personalities to your project
cp -r shipit/personalities ./

# Edit to match your needs
nano personalities/developer.md
nano personalities/tester.md
```

### Add Custom Workflows

```bash
# Copy workflow templates
cp -r shipit/workflows ./

# Add your own
nano workflows/developer/my-workflow.md
```

### Team Configuration

Create team-specific configurations:

```bash
# In your team repo
.claude/commands/          # Team slash commands
personalities/             # Team coding standards
workflows/                 # Team processes
```

## Documentation

- [Installation Guide](INSTALL.md) - Setup instructions
- [Usage Guide](USAGE.md) - How to use ShipIt effectively
- [Workflows](workflows/) - Detailed workflow guides

## Comparison with BMAD-METHOD

| Feature | BMAD-METHOD | ShipIt |
|---------|-------------|--------|
| Personalities | 19+ agents | 2 (Developer, Tester) |
| Workflows | 50+ workflows | 6 core workflows |
| Focus | Enterprise development | Terminal CLI simplicity |
| Platform | IDE + CLI | Terminal only |
| Complexity | Full-featured | Minimal & focused |
| Installation | npm package | Copy markdown files |

ShipIt is for developers who want the BMAD-METHOD workflow concept but prefer:
- Terminal-only usage
- Minimal complexity
- Easy customization
- Just the essentials

## Examples

### Example 1: New Feature

```bash
$ /coder
> "I need to add a shopping cart feature"

[Developer guides through implementation...]

$ /tester
> "Write tests for the shopping cart"

[Tester guides through test creation...]
```

### Example 2: Bug Fix

```bash
$ /coder
> "Users getting 500 errors on checkout"

[Developer guides through debugging...]

$ /tester
> "Add regression tests"

[Tester guides through test writing...]
```

## Contributing

Contributions welcome! Feel free to:
- Add new workflows
- Improve personalities
- Fix documentation
- Share customizations

## License

MIT

## Acknowledgments

Inspired by [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) - check it out for a more comprehensive AI development framework.

---

**Ready to build, test, and ship with confidence!** 🚀
