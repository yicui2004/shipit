# ShipIt Project Summary

## What is ShipIt?

ShipIt is a terminal-based CLI framework inspired by BMAD-METHOD, but simplified to focus on just two essential personalities: **Developer** and **Tester**. It works with both Claude Code and Gemini CLI.

## Project Goals

1. **Simplicity**: Just two personalities, no complex setup
2. **Terminal-First**: Pure CLI experience, works anywhere
3. **Workflow-Driven**: Guided processes for common dev/test tasks
4. **Multi-Platform**: Support both Claude Code and Gemini CLI
5. **Easy Customization**: Plain markdown files you can edit

## What's Included

### Core Components

1. **Two Personalities**
   - Developer: Focus on building, refactoring, debugging
   - Tester: Focus on test planning, writing tests, coverage analysis

2. **Six Workflow Guides**
   - Developer: implement-feature, refactor-code, debug-issue
   - Tester: create-test-plan, write-tests, review-coverage

3. **Multi-Platform Support**
   - Claude Code slash commands (`.claude/commands/`)
   - Gemini CLI slash commands (`.gemini/commands/`)

4. **Complete Documentation**
   - README.md: Overview and introduction
   - INSTALL.md: Installation instructions
   - USAGE.md: Detailed usage guide
   - QUICKREF.md: One-page quick reference
   - LICENSE: MIT license

### File Structure

```
shipit/
  .claude/                    # Claude Code integration
    commands/
      coder.md                # /coder command
      tester.md               # /tester command

  .gemini/                    # Gemini CLI integration
    commands/
      coder.md                # /coder command
      tester.md               # /tester command

  personalities/              # Personality definitions
    developer.md              # Developer personality & principles
    tester.md                 # Tester personality & principles

  workflows/                  # Detailed workflow guides
    developer/
      implement-feature.md
      refactor-code.md
      debug-issue.md
    tester/
      create-test-plan.md
      write-tests.md
      review-coverage.md

  README.md                   # Main documentation
  INSTALL.md                  # Installation guide
  USAGE.md                    # Usage guide
  QUICKREF.md                 # Quick reference
  SUMMARY.md                  # This file
  LICENSE                     # MIT license
```

## How It Works

### Claude Code Integration

The `.claude/commands/` directory contains markdown files that Claude Code recognizes as slash commands:

- `/coder` → Loads `coder.md` → Activates developer personality
- `/tester` → Loads `tester.md` → Activates tester personality

Each command file:
1. Uses frontmatter to describe the command
2. References personality files using `{{file:personalities/*.md}}`
3. Provides context and guidance for the AI

### Gemini CLI Integration

The `.gemini/commands/` directory works similarly for Gemini CLI:

- `/coder` → Loads developer personality with inline definitions
- `/tester` → Loads tester personality with inline definitions

Note: Gemini commands include personality content inline since Gemini CLI may not support file references.

### Personalities

Each personality file defines:
- **Role**: What the AI should focus on
- **Expertise**: Areas of knowledge
- **Approach**: How to tackle problems
- **Principles**: Core guidelines (SOLID, DRY, KISS, etc.)
- **Focus Areas**: What to prioritize
- **Communication Style**: How to interact with users

### Workflows

Each workflow provides a step-by-step guide for common tasks:
- Phases to follow
- Checklists to complete
- Best practices to apply
- Common pitfalls to avoid

## Key Features

### 1. Simple Commands

```bash
/coder    # Developer mode
/tester   # Tester mode
```

### 2. Context Switching

```bash
/coder    # Build feature
/tester   # Test feature
/coder    # Refactor based on tests
```

### 3. Workflow Guidance

Each personality has structured workflows:
- Developer: implement → refactor → debug
- Tester: plan → write → analyze

### 4. Customizable

Everything is markdown files:
- Edit personalities to match your style
- Add custom workflows
- Modify for your tech stack
- Create team versions

## Usage Patterns

### Pattern 1: Feature Development

```
/coder → implement feature
/tester → create test plan
/tester → write tests
/coder → refactor
```

### Pattern 2: Bug Fix

```
/coder → debug issue
/coder → fix bug
/tester → add regression tests
```

### Pattern 3: Refactoring

```
/tester → check coverage
/coder → refactor code
/tester → verify tests pass
```

## Comparison with BMAD-METHOD

| Aspect | BMAD-METHOD | ShipIt |
|--------|-------------|--------|
| **Scope** | Full enterprise development | Essential dev/test workflow |
| **Agents** | 19+ specialized agents | 2 personalities |
| **Workflows** | 50+ workflows | 6 core workflows |
| **Installation** | npm package | Copy markdown files |
| **Platform** | IDE + CLI | Terminal only |
| **Complexity** | Comprehensive | Minimal |
| **Customization** | Config files | Edit markdown |
| **Best For** | Enterprise teams | Individual devs, small teams |

## Design Decisions

### Why Only Two Personalities?

**Developer** and **Tester** cover 80% of daily coding tasks:
- Building features (Developer)
- Writing tests (Tester)
- Debugging (Developer)
- Ensuring quality (Tester)

Adding more personalities adds complexity without proportional value for most developers.

### Why Terminal-Only?

- Works with any AI CLI tool
- No IDE dependencies
- Easy to version control
- Simple to customize
- Fast to install

### Why Markdown Files?

- Human-readable
- Easy to edit
- No build step
- Version control friendly
- Platform independent

### Why Workflows?

- Systematic approach to common tasks
- Share best practices
- Reduce cognitive load
- Ensure consistency
- Onboard new team members

## Target Audience

ShipIt is ideal for:

1. **Individual Developers**
   - Want structured AI assistance
   - Prefer terminal workflows
   - Need both dev and test guidance

2. **Small Teams**
   - Want shared conventions
   - Need simple onboarding
   - Value customization

3. **Terminal Enthusiasts**
   - Prefer CLI tools
   - Like minimal setups
   - Enjoy markdown-based configs

4. **BMAD-METHOD Users**
   - Want simpler alternative
   - Need terminal-only version
   - Prefer fewer personalities

## Future Enhancements

Possible additions:
- More workflow templates
- Additional personality variations
- Team collaboration workflows
- CI/CD integration guides
- Language-specific customizations

## Getting Started

1. **Quick Start** (5 minutes)
   ```bash
   cp -r shipit/.claude /your/project/
   # or
   cp -r shipit/.gemini /your/project/
   ```

2. **Try It Out**
   ```bash
   /coder
   # "Implement a simple calculator function"
   ```

3. **Customize** (optional)
   ```bash
   cp -r shipit/personalities ./
   nano personalities/developer.md
   ```

4. **Learn More**
   - Read USAGE.md for detailed guide
   - Check QUICKREF.md for quick reference
   - Explore workflows/ for detailed guides

## Support & Contributing

- **Issues**: Report bugs or request features
- **Contributions**: Add workflows, improve docs
- **Customizations**: Share your personality variants

## License

MIT License - Use freely, modify as needed, share with others.

## Acknowledgments

Inspired by [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) - a comprehensive AI-driven agile development framework. Check it out for a more full-featured solution.

---

**Build it. Test it. Ship it.** 🚀
