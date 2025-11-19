# ShipIt Quick Reference

One-page guide to spec-driven development with ShipIt.

## The 50-20-30 Rule

```
50% Planning & Thinking  → /architect
20% Building with AI     → /builder
30% Testing & Validation → /tester
```

## Three Commands

```bash
/architect  # Plan, design, specify
/builder    # Implement to spec with precision
/tester     # Validate against spec
```

## Core Philosophy

**"AI is an incredible executor, but a terrible architect."**

- Architect: Define WHAT and HOW (specs)
- Builder: Execute the BUILD (95%+ accuracy)
- Tester: Validate the CONTRACT (spec vs implementation)

## Workflow Cycle

```
/architect → Create spec
    ↓
/builder → Implement spec
    ↓
/tester → Validate implementation
    ↓
✅ Pass → Ship
❌ Fail → /builder (fix violations)
⚠️ Ambiguous → /architect (clarify spec)
🔍 Gaps → /architect (update spec)
```

## Architect Quick Guide

### When to Use
- Starting new feature
- Designing system
- Making technical decisions
- Creating specifications

### Outputs
- Product Requirements Document (PRD)
- Architecture design
- API contracts
- Implementation specs
- Edge case definitions
- Test cases

### Key Principles
- **No Vibe Coding**: Reject ambiguity
- **Explicit > Implicit**: "Return 400 for invalid input" not "handle errors"
- **Concrete > Abstract**: "<200ms at p95" not "make it fast"
- **Complete > Partial**: Define all edge cases

### Checklist
- [ ] Clear problem statement
- [ ] Explicit requirements
- [ ] Technical decisions justified
- [ ] Data models defined
- [ ] API contracts specified
- [ ] Edge cases enumerated
- [ ] Error handling defined
- [ ] Test cases provided

## Builder Quick Guide

### When to Use
- Implementing from spec
- Fixing bugs per spec
- Refactoring code

### Pre-Build Check
- [ ] Spec is complete
- [ ] Acceptance criteria clear
- [ ] Technical decisions documented
- [ ] Edge cases specified
- [ ] Error handling defined

**If spec incomplete → /architect first!**

### Key Principles
- **Spec First**: Never code without clear spec
- **95%+ Accuracy**: Implement exactly to spec
- **Question Ambiguity**: Stop and ask when unclear
- **No Assumptions**: Defer decisions to Architect

### Implementation Rules
- ✅ Build exactly to spec
- ❌ Don't make architectural decisions
- ❌ Don't invent requirements
- ❌ Don't guess edge case behavior

### When to Stop
- Spec ambiguous → /architect
- Edge case undefined → /architect
- Technical decision needed → /architect
- Implementation complete → /tester

## Tester Quick Guide

### When to Use
- Validating implementation
- Creating test plan
- Writing tests
- Checking coverage

### Test Strategy
1. Read spec completely
2. Extract all requirements
3. Map tests 1:1 to requirements
4. Test all edge cases
5. Test all error conditions

### Coverage Goals
- Spec Requirements: 100%
- Edge Cases: 100%
- Error Conditions: 100%
- Code Coverage: 80%+

### Key Principles
- **Test Spec, Not Assumptions**
- **1:1 Mapping**: Every requirement has a test
- **Precise Reporting**: Reference spec sections
- **Evidence-Based**: Provide reproduction steps

### Issue Types
- **Spec Violation** → /builder to fix
- **Spec Gap** → /architect to update
- **Spec Ambiguity** → /architect to clarify
- **Regression** → /builder to investigate

## Specification Quality

### Good Spec Example
```
Function: calculateDiscount
Input:
  - price: number (>0, max 999999.99, 2 decimals)
  - code: string (4-16 alphanumeric, case insensitive)
Output:
  - number: discounted price (2 decimals)
  - null: if code invalid
Edge Cases:
  - price = 0: return null
  - price < 0: return null
  - code = "": return null
  - code = undefined: return null
Error Handling:
  - DB error: throw DatabaseError
  - Log all errors with context
Performance:
  - Execution: <100ms
Examples:
  - calculateDiscount(100, "SAVE20") → 80.00
  - calculateDiscount(0, "SAVE20") → null
```

### Bad Spec Example
```
Function: calculateDiscount
- Takes price and code
- Returns discount
- Handle errors properly
- Make it fast
```

## Test Quality

### Good Test Example
```typescript
/**
 * Validates Spec Requirement 3.2.1:
 * "Return null for price <= 0"
 */
test('returns_null_for_zero_price_per_spec_3_2_1', () => {
  const result = calculateDiscount(0, 'SAVE20');
  expect(result).toBe(null);
});
```

### Bad Test Example
```typescript
test('discount works', () => {
  const result = calculateDiscount(0, 'SAVE20');
  expect(result).toBeTruthy();
});
```

## Common Patterns

### Pattern: New Feature
```
/architect → Brainstorm & Document
/architect → Plan & Specify
/builder → Implement from Spec
/tester → Validate against Spec
✅ Ship
```

### Pattern: Bug Fix
```
/architect → Specify bug fix requirements
/builder → Implement fix per spec
/tester → Add regression tests
✅ Ship
```

### Pattern: Refactoring
```
/tester → Ensure test coverage exists
/architect → Spec refactoring goals
/builder → Refactor per spec
/tester → Verify tests still pass
✅ Ship
```

### Pattern: Spec Violation Found
```
/tester → Finds implementation doesn't match spec
/builder → Fix implementation to match spec
/tester → Re-validate
✅ Ship
```

### Pattern: Spec Gap Found
```
/tester → Finds behavior not in spec
/architect → Update spec with missing requirements
/builder → Implement per updated spec
/tester → Validate
✅ Ship
```

## Anti-Patterns to Avoid

### ❌ Vibe Coding
```
"Just make it work"
"Handle errors appropriately"
"Make it fast"
"User-friendly design"
```

### ❌ Skipping Architect Phase
```
/builder → Start coding immediately
→ Leads to ambiguity, rework, bugs
```

### ❌ Builder Making Decisions
```
Spec doesn't say what to do with negative values
Builder assumes: return price unchanged
→ Should ask Architect instead
```

### ❌ Testing Assumptions
```
test('validates email', () => {
  // Testing what tester thinks should happen
  // Not what spec says should happen
});
```

### ✅ Correct Flow
```
/architect → Clear, explicit spec
/builder → Implement exactly to spec
/tester → Validate spec requirements
```

## File Structure

```
your-project/
  .claude/commands/      # Copy from shipit
    architect.md
    builder.md
    tester.md
  personalities/         # Optional, referenced by commands
    architect.md
    builder.md
    tester.md
  workflows/             # Optional, helpful guides
    architect/
    builder/
    tester/
```

## Installation (One-Time)

```bash
# Claude Code
cp -r shipit/.claude your-project/

# Gemini CLI
cp -r shipit/.gemini your-project/

# Optional but recommended
cp -r shipit/personalities your-project/
cp -r shipit/workflows your-project/
```

## Quick Tips

1. **Always start with /architect** for new work
2. **Builder stops when spec is unclear** → /architect
3. **Tester validates spec, not assumptions**
4. **50-20-30 is a guideline**, adjust as needed
5. **Explicit specs prevent 10x the bugs** testing catches
6. **95%+ accuracy** is the target for Builder
7. **100% spec coverage** is the target for Tester
8. **Documentation is cheap**, rework is expensive

---

**Remember**: Architect it. Build it. Test it. Ship it. 🚀
