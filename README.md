# ShipIt 🚀

A terminal-based CLI framework with **spec-driven development** personalities for Claude Code and Gemini CLI.

**Architect it. Build it. Test it. Ship it.**

Inspired by [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) and the Architect-Builder pattern for AI development, ShipIt provides a streamlined, specification-driven workflow system with three essential roles: Architect, Builder, and Tester.

## Why ShipIt?

- **Spec-Driven**: Specifications first, implementation second - eliminate "vibe coding"
- **Role Separation**: Clear separation between planning, building, and testing
- **95%+ Accuracy**: AI executes specs with precision when given clarity
- **Terminal-First**: Pure CLI experience, works anywhere
- **Multi-Platform**: Claude Code and Gemini CLI support
- **Easy to Customize**: Markdown files you can edit

## The 50-20-30 Rule

ShipIt follows the proven time allocation for AI-assisted development:

- **50% Planning & Thinking** (Architect) - Requirements, specs, architecture
- **20% Building with AI** (Builder) - Precision implementation
- **30% Testing & Validation** (Tester) - Spec validation and quality assurance

## Core Philosophy

**"AI is an incredible executor, but a terrible architect."**

ShipIt separates these concerns:
- **Humans** define the "what" and "how" with explicit specifications
- **AI** executes the "build" with 95%+ accuracy
- **Tests** validate the contract between spec and implementation

## Features

- **Three Personalities**: Switch between Architect, Builder, and Tester modes
- **Spec-Driven Workflows**: Guided processes from brainstorming to validation
- **No Vibe Coding**: Reject ambiguity, demand explicit specifications
- **Multi-Platform**: Works with Claude Code and Gemini CLI
- **Terminal-Only**: Pure CLI experience, no IDE dependencies
- **Zero Dependencies**: Just markdown files - no installation needed

## Project Structure

```
shipit/
  .claude/commands/          # Claude Code slash commands
    architect.md            # /architect command
    builder.md              # /builder command
    tester.md               # /tester command
  .gemini/commands/          # Gemini CLI slash commands
    architect.md            # /architect command
    builder.md              # /builder command
    tester.md               # /tester command
  personalities/             # Personality definitions
    architect.md            # Architect role & principles
    builder.md              # Builder role & principles
    tester.md               # Tester role & principles
  workflows/                 # Step-by-step workflow guides
    architect/
      brainstorm-and-document.md
      plan-and-specify.md
    builder/
      implement-from-spec.md
    tester/
      validate-against-spec.md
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
/architect    # Activate architect mode
/builder      # Activate builder mode
/tester       # Activate tester mode
```

### For Gemini CLI

```bash
# Copy the .gemini folder to your project
cp -r /path/to/shipit/.gemini /path/to/your/project/

# That's it! Now you can use:
/architect    # Activate architect mode
/builder      # Activate builder mode
/tester       # Activate tester mode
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

### Architect Mode (`/architect`)

```bash
/architect
```

Activates architect personality focused on:

**Brainstorming & Documentation**
- Requirements analysis
- Problem space exploration
- PRD creation
- Success criteria definition

**Planning & Specification**
- Architecture design
- Technical decisions with justifications
- API contracts and data models
- Explicit implementation specs
- Edge case enumeration

**Key Principles**:
- "No Vibe Coding" - Reject ambiguity
- Explicit over implicit
- Concrete over abstract
- Complete over partial

### Builder Mode (`/builder`)

```bash
/builder
```

Activates builder personality focused on:

**Precision Implementation**
- Build exactly to specification
- 95%+ accuracy on first attempt
- AI-assisted coding with precise prompts
- Continuous validation against spec

**Code Quality**
- Clean, maintainable code
- SOLID principles
- Proper error handling
- Inline documentation

**Key Principles**:
- Spec first, always
- Question ambiguity
- Defer architectural decisions to Architect
- Validate continuously

### Tester Mode (`/tester`)

```bash
/tester
```

Activates tester personality focused on:

**Spec Validation**
- Validate implementation against specification
- 100% spec coverage
- 1:1 mapping of tests to requirements
- Precise deviation reporting

**Test Automation**
- Unit, integration, and E2E tests
- Edge case testing
- Error condition testing
- Performance validation

**Key Principles**:
- Test the spec, not assumptions
- Report deviations precisely
- 100% spec requirement coverage

### Complete Development Cycle

```bash
# 1. Architect the solution
/architect
> "I need to add a discount calculation feature"
[Creates PRD, designs API, writes implementation spec]

# 2. Build to specification
/builder
> "Implement the discount calculation per spec"
[Builds with 95%+ accuracy to spec]

# 3. Validate against spec
/tester
> "Validate discount calculation implementation"
[Tests all requirements, edge cases, error conditions]

# 4. Refine if needed
/builder  # Fix any spec violations
/architect  # Update spec if gaps found
```

## Workflows

Each personality includes detailed workflow guides:

### Architect Workflows
- **brainstorm-and-document.md** - Problem exploration and PRD creation
- **plan-and-specify.md** - Technical design and implementation specs

### Builder Workflows
- **implement-from-spec.md** - Precision implementation guide

### Tester Workflows
- **validate-against-spec.md** - Spec validation and testing

All workflows are in the `workflows/` directory.

## Examples

### Example 1: New Feature

```bash
$ /architect
> "Add shopping cart functionality"

[Architect creates PRD with requirements, designs API, writes specs...]

$ /builder
> "Implement shopping cart per specification"

[Builder implements exactly to spec with 95%+ accuracy...]

$ /tester
> "Validate shopping cart implementation"

[Tester validates all requirements, finds 2 spec violations...]

$ /builder
> "Fix violations in shopping cart"

[Builder fixes issues, validates again...]

$ /tester
> "Re-validate shopping cart"

[All tests pass - ready to ship! ✅]
```

### Example 2: Bug Fix

```bash
$ /architect
> "Users getting 500 errors on checkout - spec the fix"

[Architect analyzes issue, updates spec with fix requirements...]

$ /builder
> "Implement checkout fix per spec"

[Builder fixes implementation to match spec...]

$ /tester
> "Add regression tests for checkout bug"

[Tester creates tests to prevent regression...]
```

## Customization

ShipIt is fully customizable:

### Customize Personalities

```bash
# Copy personalities to your project
cp -r shipit/personalities ./

# Edit to match your needs
nano personalities/architect.md
nano personalities/builder.md
nano personalities/tester.md
```

### Add Custom Workflows

```bash
# Copy workflow templates
cp -r shipit/workflows ./

# Add your own
nano workflows/architect/my-workflow.md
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
- [Quick Reference](QUICKREF.md) - One-page cheat sheet
- [Workflows](workflows/) - Detailed workflow guides

## Comparison with BMAD-METHOD

| Feature | BMAD-METHOD | ShipIt |
|---------|-------------|--------|
| Approach | 19+ agents | 3 roles (Architect, Builder, Tester) |
| Workflows | 50+ workflows | 4 core workflows |
| Focus | Enterprise development | Spec-driven AI development |
| Philosophy | Multi-agent collaboration | Role separation + specs |
| Platform | IDE + CLI | Terminal only |
| Complexity | Full-featured | Minimal & focused |
| Installation | npm package | Copy markdown files |

ShipIt is for developers who want:
- Spec-driven AI development
- Clear role separation
- Terminal-only usage
- Minimal complexity
- High implementation accuracy

## Contributing

Contributions welcome! Feel free to:
- Add new workflows
- Improve personalities
- Fix documentation
- Share customizations

## License

MIT

## Acknowledgments

- Inspired by [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)
- Based on the Architect-Builder pattern for AI development
- Informed by spec-driven development methodology

---

**Ready to architect, build, test, and ship with confidence!** 🚀
