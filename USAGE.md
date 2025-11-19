# ShipIt Usage Guide

Learn how to use ShipIt's spec-driven development approach effectively.

## Overview

ShipIt implements the **Architect-Builder-Tester** pattern with the **50-20-30 rule**:

- **50% Planning & Thinking** (`/architect`) - Create specifications
- **20% Building with AI** (`/builder`) - Execute with precision
- **30% Testing & Validation** (`/tester`) - Validate against specs

## Core Concept

**"AI is an incredible executor, but a terrible architect."**

ShipIt enforces role separation:
1. **Architect** writes explicit specifications
2. **Builder** implements exactly to spec
3. **Tester** validates implementation against spec

This prevents "vibe coding" and achieves 95%+ implementation accuracy.

## The Three Personalities

### Architect (`/architect`)

**When to use:**
- Starting a new feature
- Designing system architecture
- Making technical decisions
- Creating implementation specifications

**What it does:**
- Explores problem space
- Creates Product Requirements Documents (PRDs)
- Makes technical decisions with justifications
- Writes explicit implementation specs
- Defines edge cases and error handling
- Creates test cases

**Workflow phases:**
1. **Brainstorm**: Explore approaches, identify constraints
2. **Document**: Write PRD with requirements and success criteria
3. **Plan**: Make technical decisions, design architecture
4. **Specify**: Create unambiguous implementation specs
5. **Review**: Validate completeness and clarity

**Example session:**
```bash
/architect

> "I need to add user authentication to the app"

[Architect asks clarifying questions...]
- What authentication methods? (password, OAuth, MFA?)
- What are the security requirements?
- What's the session management strategy?

[Then creates PRD...]
- Problem statement
- User stories
- Functional requirements
- Non-functional requirements
- Acceptance criteria

[Then creates specification...]
- API endpoints with contracts
- Data models and schemas
- Error handling strategy
- Security requirements
- Edge case definitions
- Test cases
```

### Builder (`/builder`)

**When to use:**
- Implementing features from specs
- Fixing bugs per specification
- Refactoring code per spec

**What it does:**
- Reads specifications carefully
- Implements exactly to spec (95%+ accuracy)
- Uses AI for code generation with precise prompts
- Validates continuously against acceptance criteria
- Stops and asks when spec is ambiguous

**Pre-build checklist:**
Before writing any code, verify:
- [ ] Specification is complete
- [ ] Acceptance criteria are clear
- [ ] Technical decisions documented
- [ ] Edge cases specified
- [ ] Error handling defined

**If checklist fails → Switch to `/architect` to complete spec!**

**Example session:**
```bash
/builder

> "Implement the authentication system per spec"

[Builder checks pre-build checklist...]
✅ Spec is complete
✅ API contracts defined
✅ Edge cases specified
✅ Error handling defined

[Proceeds with implementation...]
- Sets up environment
- Implements function by function
- Validates against acceptance criteria
- Tests edge cases
- Handles errors per spec

[If ambiguity found...]
❌ "Spec doesn't define behavior for expired tokens"
→ Switches to /architect for clarification
```

### Tester (`/tester`)

**When to use:**
- Validating implementation against spec
- Creating test plans
- Writing automated tests
- Analyzing coverage

**What it does:**
- Reads specification completely
- Maps tests 1:1 to requirements
- Tests all edge cases per spec
- Tests all error conditions per spec
- Reports deviations with precision
- Measures spec coverage

**Testing workflow:**
1. **Understand Spec**: Extract requirements, edge cases, error conditions
2. **Create Test Plan**: Map tests to spec requirements (1:1)
3. **Write Tests**: Unit, integration, E2E tests
4. **Execute**: Run tests, measure coverage
5. **Report**: Document results with evidence

**Example session:**
```bash
/tester

> "Validate the authentication implementation"

[Tester reads spec and creates test matrix...]
Requirement Matrix:
- REQ-1: Validate email format → test_validates_email_format
- REQ-2: Hash passwords → test_hashes_passwords
- REQ-3: Return 401 for invalid creds → test_returns_401_invalid

[Writes and runs tests...]
✅ 15 tests passed
❌ 2 tests failed

[Reports violations...]
❌ Spec Violation:
   Section: 3.2.1
   Requirement: "Return 401 for invalid credentials"
   Expected: 401
   Actual: 400
   Test: test_returns_401_for_invalid_credentials

→ Switches to /builder for fix
```

## Complete Development Cycles

### Cycle 1: New Feature

```bash
# Phase 1: Architect (50% of time)
/architect
> "Add shopping cart feature to e-commerce app"

[Explores problem space...]
- User stories
- Requirements
- Technical decisions

[Creates specification...]
- API contracts
- Data models
- Edge cases
- Test cases

# Phase 2: Builder (20% of time)
/builder
> "Implement shopping cart per spec"

[Implements with precision...]
- Follows spec exactly
- Validates continuously
- 95%+ accuracy

# Phase 3: Tester (30% of time)
/tester
> "Validate shopping cart implementation"

[Tests against spec...]
- All requirements tested
- All edge cases tested
- 2 violations found

# Phase 4: Fix (part of 20%)
/builder
> "Fix shopping cart violations"

[Fixes issues...]

# Phase 5: Re-validate (part of 30%)
/tester
> "Re-validate shopping cart"

[Re-tests...]
✅ All tests pass
✅ Ready to ship!
```

### Cycle 2: Bug Fix

```bash
# Phase 1: Spec the fix
/architect
> "Users getting 500 errors when cart has >10 items"

[Analyzes issue...]
[Updates specification...]
- Root cause identified
- Fix requirements defined
- Edge cases updated
- New test cases added

# Phase 2: Implement fix
/builder
> "Fix cart overflow bug per spec"

[Implements fix exactly to spec...]

# Phase 3: Validate + Regression tests
/tester
> "Validate fix and add regression tests"

[Validates fix works...]
[Adds regression tests...]
✅ Fix validated
✅ Regression tests added
✅ Ready to ship!
```

### Cycle 3: Refactoring

```bash
# Phase 1: Ensure test coverage
/tester
> "Check test coverage for payment module"

[Analyzes coverage...]
⚠️ Coverage: 65% (below 80% target)
→ Need more tests first

# Phase 2: Spec the refactoring
/architect
> "Refactor payment module for better testability"

[Creates refactoring spec...]
- Goals: Improve testability, reduce complexity
- Constraints: No behavior changes
- Technical decisions justified
- Success criteria defined

# Phase 3: Implement refactoring
/builder
> "Refactor payment module per spec"

[Refactors incrementally...]
- One change at a time
- Tests pass after each change

# Phase 4: Verify
/tester
> "Validate refactored payment module"

[Validates...]
✅ All tests still pass
✅ Coverage increased to 85%
✅ Complexity reduced
✅ Ready to ship!
```

## Decision Trees

### When Tester Finds Issues

```
Issue Type?
├─ Spec Violation (implementation ≠ spec)
│  └─ Switch to /builder → Fix implementation
├─ Spec Gap (behavior not specified)
│  └─ Switch to /architect → Update spec
├─ Spec Ambiguity (spec unclear)
│  └─ Switch to /architect → Clarify spec
└─ Regression (previously working, now broken)
   └─ Switch to /builder → Investigate and fix
```

### When Builder Gets Stuck

```
Problem Type?
├─ Spec is ambiguous
│  └─ Switch to /architect → Clarify spec
├─ Edge case not defined
│  └─ Switch to /architect → Define edge case
├─ Technical decision needed
│  └─ Switch to /architect → Make decision
└─ Implementation complete
   └─ Switch to /tester → Validate
```

## Best Practices

### 1. Always Start with Architect

❌ Bad:
```bash
/builder
> "Add search functionality"
[Builder asks: "What kind of search? What fields? How to rank results?"]
→ Wastes time, leads to rework
```

✅ Good:
```bash
/architect
> "Add search functionality"
[Architect asks clarifying questions, creates spec]

/builder
> "Implement search per spec"
[Builder executes with clarity]
```

### 2. Invest in Specification Quality

**Time spent on specs prevents 10x the time in rework.**

❌ Vague Spec:
```
- Handle errors appropriately
- Make it fast
- User-friendly interface
```

✅ Explicit Spec:
```
- Return 400 for validation errors, 500 for server errors
- Response time <200ms at p95 for 1000 concurrent users
- All actions completable in ≤3 clicks
```

### 3. Builder Never Assumes

❌ Bad:
```javascript
// Spec doesn't say what to do with negative quantities
// Builder assumes: treat as zero
if (quantity < 0) quantity = 0;  // ❌ Assumption!
```

✅ Good:
```
// Spec doesn't say what to do with negative quantities
// → Stop and ask Architect
```

### 4. Test the Spec, Not Assumptions

❌ Bad:
```javascript
test('validates email', () => {
  // Testing what tester thinks should happen
  expect(validate('invalid')).toBe(false);
});
```

✅ Good:
```javascript
/**
 * Validates Spec Requirement 2.3.1:
 * "Email must match regex: ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
 */
test('rejects_email_without_at_symbol_per_spec_2_3_1', () => {
  expect(validate('invalid')).toBe(false);
});
```

### 5. Measure Success

Track these metrics:
- **Spec Completeness**: Are all requirements specified?
- **Implementation Accuracy**: How many spec violations found?
- **Spec Coverage**: Are all requirements tested?
- **First-Pass Success**: Tests pass without Builder fixes?

Target metrics:
- Spec Completeness: 100%
- Implementation Accuracy: 95%+
- Spec Coverage: 100%
- First-Pass Success: 80%+

## Advanced Usage

### Team Customization

Create team-specific personalities:

```bash
# personalities/architect.md
## Your Tech Stack
- Language: TypeScript
- Framework: Next.js 14
- Database: PostgreSQL
- API: tRPC

## Your Standards
- Use Zod for validation
- Prefer server actions over API routes
- Use Prisma for database access
```

### Custom Workflows

Add team-specific workflows:

```bash
# workflows/architect/api-design.md
## Team API Design Workflow

1. Follow RESTful conventions
2. Use tRPC for type safety
3. Implement rate limiting
4. Document with OpenAPI
...
```

### Integration with Tools

```bash
# Use with git
/architect → Create feature-spec.md
/builder → Implement on feature branch
/tester → Validate before PR

# Use with CI/CD
- Architect outputs: specs/*.md
- Builder outputs: src/**/*.ts
- Tester outputs: tests/**/*.test.ts
- CI validates: All tests pass, coverage >80%
```

## Troubleshooting

### "I keep switching between roles"

This is normal! The cycle is:
```
Architect → Builder → Tester → Builder (fixes) → Tester → Ship
                 ↑              ↓
                 └─ Architect (clarify) ─┘
```

### "Specs take too long to write"

Remember the 50-20-30 rule:
- **50% spec time is an investment** that prevents rework
- Time spent on specs < Time saved on rework + debugging
- Aim for spec completeness, not speed

### "Builder keeps finding spec gaps"

This is good! It means:
- Builder is following discipline (not assuming)
- Spec needs improvement
- Better to find gaps early than late

Fix: Improve Architect phase over time.

### "Tests are failing"

Check issue type:
1. **Spec violation** → Builder fixes implementation
2. **Spec gap** → Architect updates spec
3. **Spec ambiguity** → Architect clarifies
4. **Wrong test** → Tester fixes test to match spec

## FAQ

**Q: Do I always need 50-20-30?**
A: It's a guideline. Small bugs might be 20-40-40. Large features might be 60-20-20. Adjust as needed.

**Q: Can I skip Architect for small changes?**
A: For trivial changes (typo fixes, etc.), yes. For anything with logic, no.

**Q: What if Builder and Tester disagree?**
A: Spec is the source of truth. If spec is ambiguous, Architect clarifies.

**Q: How detailed should specs be?**
A: Detailed enough that Builder can implement with 95%+ accuracy without asking questions.

**Q: Can one person use all three roles?**
A: Yes! The roles represent mindsets/phases, not different people.

---

**Next Steps:**
- Read [QUICKREF.md](QUICKREF.md) for quick reference
- Explore [workflows/](workflows/) for detailed guides
- Start with a small feature to learn the pattern

**Remember: Architect it. Build it. Test it. Ship it.** 🚀
