# ShipIt Quick Reference

One-page reference for ShipIt commands and workflows.

## Commands

```bash
/coder    # Activate developer personality
/tester   # Activate tester personality
```

## Developer Workflows

### Implement Feature
```
/coder → "Implement [feature name]"
```
Phases: Understanding → Design → Implementation → Quality Check → Integration

### Refactor Code
```
/coder → "Refactor [component/module]"
```
Phases: Preparation → Plan → Execute → Validate → Complete

### Debug Issue
```
/coder → "Debug [issue description]"
```
Phases: Reproduce → Isolate → Hypothesize → Test → Fix → Document

## Tester Workflows

### Create Test Plan
```
/tester → "Create test plan for [feature]"
```
Phases: Understand → Identify Scenarios → Design Strategy → Document → Review

### Write Tests
```
/tester → "Write tests for [component]"
```
Types: Unit (70%) → Integration (20%) → E2E (10%)

### Review Coverage
```
/tester → "Analyze coverage for [component]"
```
Metrics: Statement → Branch → Function → Line coverage

## Complete Cycle

```bash
# 1. Plan & implement
/coder
> "Implement user authentication"

# 2. Plan tests
/tester
> "Create test plan for authentication"

# 3. Write tests
/tester
> "Write tests for authentication"

# 4. Check coverage
/tester
> "Analyze coverage"

# 5. Refactor
/coder
> "Refactor based on test insights"
```

## Developer Principles

- **SOLID**: Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion
- **DRY**: Don't Repeat Yourself
- **KISS**: Keep It Simple, Stupid
- **YAGNI**: You Aren't Gonna Need It

## Tester Principles

- **F.I.R.S.T**: Fast, Independent, Repeatable, Self-validating, Timely
- **Test Pyramid**: 70% Unit, 20% Integration, 10% E2E
- **AAA**: Arrange, Act, Assert
- **Coverage Goals**: 80%+ code, 75%+ branch

## Common Patterns

### Feature Development
```
/coder (implement) → /tester (plan) → /tester (write) → /coder (refine)
```

### Bug Fix
```
/coder (debug) → /coder (fix) → /tester (regression tests)
```

### Refactoring
```
/tester (check coverage) → /coder (refactor) → /tester (verify tests pass)
```

## Coverage Thresholds

| Area | Minimum | Target |
|------|---------|--------|
| Critical code | 90% | 95%+ |
| Business logic | 80% | 85%+ |
| Supporting code | 70% | 75%+ |

## Test Types

**Unit Tests**
- Test single functions/methods
- Mock dependencies
- Fast (<10ms)

**Integration Tests**
- Test component interactions
- Real dependencies
- Medium speed (10-100ms)

**E2E Tests**
- Test user workflows
- Full stack
- Slower (1-10s)

## File Locations

```
Personalities: personalities/
Developer workflows: workflows/developer/
Tester workflows: workflows/tester/
Claude commands: .claude/commands/
Gemini commands: .gemini/commands/
```

## Quick Tips

1. **Switch often**: Don't stay in one mode too long
2. **Use workflows**: Reference workflow guides
3. **Test first**: Ensure coverage before refactoring
4. **Small steps**: Incremental changes, frequent commits
5. **Document why**: Code shows what, comments explain why

## Customization

```bash
# Copy to project
cp -r shipit/personalities ./
cp -r shipit/workflows ./

# Edit personalities
nano personalities/developer.md
nano personalities/tester.md

# Add workflows
nano workflows/developer/my-workflow.md
```

---

**Build it. Test it. Ship it.** 🚀
