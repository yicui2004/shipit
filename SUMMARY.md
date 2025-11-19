# ShipIt Project Summary

## What is ShipIt?

ShipIt is a **spec-driven AI development framework** implemented as terminal-based CLI personalities for Claude Code and Gemini CLI.

Based on the **Architect-Builder pattern** and inspired by BMAD-METHOD, ShipIt transforms AI-assisted development by enforcing clear role separation and specification-first workflows.

## Core Philosophy

**"AI is an incredible executor, but a terrible architect."**

ShipIt separates these concerns:
- **Humans (Architect)** → Define specifications with clarity
- **AI (Builder)** → Execute with 95%+ precision
- **Tests (Tester)** → Validate the contract

## The 50-20-30 Rule

Time allocation for AI-assisted development:

- **50% Planning & Thinking** (Architect) - Requirements, specs, architecture
- **20% Building with AI** (Builder) - Precision implementation
- **30% Testing & Validation** (Tester) - Spec validation

## Three Personalities

### 1. Architect (`/architect`)
**Role**: Strategic planning and specification writing

**Responsibilities**:
- Explore problem space
- Create Product Requirements Documents (PRDs)
- Make technical decisions with justifications
- Design system architecture
- Write explicit implementation specifications
- Define edge cases and error handling
- Create test cases

**Key Principle**: "No Vibe Coding" - Reject ambiguity, demand explicit specifications

**Workflows**:
- `brainstorm-and-document.md` - Problem exploration to PRD
- `plan-and-specify.md` - Technical design to implementation spec

### 2. Builder (`/builder`)
**Role**: Precision implementation

**Responsibilities**:
- Implement exactly to specification
- Achieve 95%+ accuracy on first attempt
- Use AI with precise prompts
- Validate continuously against acceptance criteria
- Stop and ask when specs are ambiguous
- Never make architectural assumptions

**Key Principle**: "Execute with precision, defer to specs for decisions"

**Workflows**:
- `implement-from-spec.md` - Specification to validated code

### 3. Tester (`/tester`)
**Role**: Specification validation

**Responsibilities**:
- Validate implementation against specification
- Create 1:1 test-to-requirement mapping
- Test all edge cases per spec
- Test all error conditions per spec
- Report deviations with precision
- Achieve 100% spec coverage

**Key Principle**: "Test the spec, not your assumptions"

**Workflows**:
- `validate-against-spec.md` - Implementation to validated tests

## Development Workflow

```
1. /architect → Create specification
   - Brainstorm problem space
   - Document requirements (PRD)
   - Plan architecture
   - Write implementation spec

2. /builder → Implement to spec
   - Verify spec completeness
   - Implement with 95%+ accuracy
   - Validate continuously

3. /tester → Validate implementation
   - Map tests to requirements
   - Test all spec requirements
   - Report deviations

4. Iterate as needed:
   - Spec violations → /builder fixes
   - Spec gaps → /architect updates
   - Spec ambiguity → /architect clarifies

5. Ship when all tests pass ✅
```

## Key Features

### Spec-Driven Development
- Specifications first, implementation second
- Eliminates "vibe coding"
- Achieves 95%+ implementation accuracy

### Role Separation
- Architect: Plans and specifies
- Builder: Executes with precision
- Tester: Validates against spec

### Quality Enforcement
- No ambiguous specifications allowed
- Builder stops when spec unclear
- Tester validates 100% of requirements

### Multi-Platform
- Works with Claude Code (`.claude/commands/`)
- Works with Gemini CLI (`.gemini/commands/`)

### Zero Dependencies
- Just markdown files
- Copy to install
- Edit to customize

## File Structure

```
shipit/
├── .claude/commands/          # Claude Code slash commands
│   ├── architect.md          # /architect command
│   ├── builder.md            # /builder command
│   └── tester.md             # /tester command
│
├── .gemini/commands/          # Gemini CLI slash commands
│   ├── architect.md          # /architect command
│   ├── builder.md            # /builder command
│   └── tester.md             # /tester command
│
├── personalities/             # Personality definitions
│   ├── architect.md          # Architect role, philosophy, checklists
│   ├── builder.md            # Builder role, discipline, standards
│   └── tester.md             # Tester role, validation, reporting
│
├── workflows/                 # Step-by-step workflow guides
│   ├── architect/
│   │   ├── brainstorm-and-document.md    # Problem → PRD
│   │   └── plan-and-specify.md           # PRD → Implementation spec
│   ├── builder/
│   │   └── implement-from-spec.md        # Spec → Code
│   └── tester/
│       └── validate-against-spec.md      # Code → Validated tests
│
├── README.md                  # Overview and features
├── INSTALL.md                 # Installation instructions
├── USAGE.md                   # Detailed usage guide
├── QUICKREF.md                # One-page quick reference
├── SUMMARY.md                 # This file
└── LICENSE                    # MIT license
```

## Specification Quality

### Good Specification Example
```markdown
Function: calculateDiscount
Input:
  - price: number (>0, max 999999.99, 2 decimals)
  - code: string (4-16 alphanumeric, case insensitive)
Output:
  - number: discounted price (2 decimals), OR
  - null: if code invalid
Edge Cases:
  - price = 0: return null
  - price < 0: return null
  - code = "": return null
Error Handling:
  - DB error: throw DatabaseError
  - Log all errors with context
Performance:
  - Execution: <100ms
Examples:
  - calculateDiscount(100, "SAVE20") → 80.00
  - calculateDiscount(0, "SAVE20") → null
```

### Bad Specification Example
```markdown
Function: calculateDiscount
- Takes price and code
- Returns discount
- Handle errors properly
- Make it fast
```

## Key Principles

### 1. Explicit Over Implicit
❌ "Handle errors appropriately"
✅ "Return 400 for invalid input, 404 for not found, 500 for server errors"

### 2. Concrete Over Abstract
❌ "Make it performant"
✅ "Response time <200ms at p95 for 1000 concurrent users"

### 3. Complete Over Partial
❌ "Validate input"
✅ "Validate: price >0, email matches regex, name length 1-100 chars"

### 4. Test Spec, Not Assumptions
❌ Testing what tester thinks should happen
✅ Testing what specification says should happen

## Success Metrics

Target metrics for spec-driven development:

| Metric | Target | Measures |
|--------|--------|----------|
| Spec Completeness | 100% | All requirements specified |
| Implementation Accuracy | 95%+ | First-pass spec compliance |
| Spec Coverage | 100% | All requirements tested |
| Code Coverage | 80%+ | Lines/branches covered |
| First-Pass Success | 80%+ | Tests pass without fixes |

## Use Cases

### 1. New Feature Development
Architect → Spec → Builder → Code → Tester → Validate → Ship

### 2. Bug Fixes
Architect → Spec fix → Builder → Implement → Tester → Regression tests → Ship

### 3. Refactoring
Tester → Coverage check → Architect → Spec refactor → Builder → Implement → Tester → Validate → Ship

### 4. Technical Debt
Architect → Spec improvements → Builder → Implement → Tester → Validate → Ship

## Benefits

### For Individuals
- **Higher quality code** through specification discipline
- **Fewer bugs** caught by explicit specs and testing
- **Faster development** with clear specifications (less rework)
- **Better architecture** through systematic planning

### For Teams
- **Shared understanding** through explicit specifications
- **Consistent approach** via personality-driven workflows
- **Better collaboration** with clear role separation
- **Knowledge transfer** through documented specs

### For AI-Assisted Development
- **95%+ accuracy** when AI has clear specs
- **Reduced iteration** with unambiguous requirements
- **Better prompts** from specification discipline
- **Predictable results** from structured workflows

## Comparison to Alternatives

### vs. BMAD-METHOD
- **BMAD**: 19+ agents, 50+ workflows, enterprise-focused
- **ShipIt**: 3 roles, 4 workflows, spec-driven focused

### vs. Traditional Development
- **Traditional**: Code-first, fix later
- **ShipIt**: Spec-first, build right

### vs. Ad-hoc AI Coding
- **Ad-hoc**: Vague prompts, inconsistent results
- **ShipIt**: Explicit specs, 95%+ accuracy

## Getting Started

### Quick Start (5 minutes)
```bash
# Copy commands to your project
cp -r shipit/.claude your-project/

# Try it
cd your-project
/architect
> "I want to add a simple calculator function"
```

### Learn More
1. Read [QUICKREF.md](QUICKREF.md) for quick reference
2. Read [USAGE.md](USAGE.md) for detailed guide
3. Explore [workflows/](workflows/) for step-by-step guides
4. Practice with a small feature

## Design Decisions

### Why 3 Roles?
Architect, Builder, and Tester represent the essential phases:
- Planning → Building → Validating

More roles add complexity without proportional value.

### Why Spec-Driven?
Specifications:
- Eliminate ambiguity that AI amplifies
- Enable 95%+ implementation accuracy
- Prevent bugs 10x more effectively than testing
- Create shared understanding for teams

### Why Terminal-Only?
- Works with any AI CLI tool
- No IDE dependencies
- Simple to version control
- Easy to customize
- Fast to install

### Why Markdown?
- Human-readable and editable
- No build process needed
- Version control friendly
- Platform independent
- AI-friendly format

## Future Enhancements

Potential additions:
- Additional workflow templates
- Language-specific customizations
- CI/CD integration guides
- Spec template library
- Metrics tracking tools

## Target Audience

ShipIt is ideal for:

1. **Individual Developers**
   - Want structured AI assistance
   - Value quality over speed
   - Prefer systematic approaches

2. **Small Teams**
   - Need shared conventions
   - Value explicit communication
   - Want predictable outcomes

3. **Quality-Focused Developers**
   - Demand high accuracy
   - Reject "vibe coding"
   - Value specification discipline

4. **AI-Assisted Development Practitioners**
   - Want to maximize AI effectiveness
   - Need consistent results
   - Value clear role separation

## License

MIT

## Acknowledgments

- Inspired by [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)
- Based on Architect-Builder pattern for AI development
- Informed by spec-driven development methodology

---

**Architect it. Build it. Test it. Ship it.** 🚀
