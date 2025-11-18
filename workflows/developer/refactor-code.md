# Workflow: Refactor Code

## Developer Mode - Code Refactoring Guide

This workflow helps you improve code quality while maintaining functionality.

## Phase 1: Preparation

1. **Ensure Test Coverage**
   - [ ] Existing tests pass
   - [ ] Coverage is adequate (>70% for refactored area)
   - [ ] Tests are reliable (not flaky)

   **If coverage is low**: Switch to `/tester` mode first to add tests!

2. **Identify the Problem**
   - What smells bad? (duplicated code, long functions, unclear names, etc.)
   - What's the impact? (maintenance burden, bugs, performance)
   - What's the goal? (readability, performance, extensibility)

## Phase 2: Plan

1. **Scope Definition**
   - What exactly needs refactoring?
   - What's the minimum viable change?
   - Can this be done incrementally?

2. **Strategy**
   - Which refactoring patterns apply?
     - Extract function/class
     - Rename for clarity
     - Remove duplication
     - Simplify conditionals
     - Introduce design pattern
   - What's the step-by-step approach?

## Phase 3: Execute

1. **Small Steps**
   - Make one change at a time
   - Run tests after each change
   - Commit working states

2. **Common Refactorings**

   **Extract Function**
   ```
   Before: Long function doing multiple things
   After: Small, focused functions with clear names
   ```

   **Remove Duplication**
   ```
   Before: Same logic in multiple places
   After: Shared, reusable function
   ```

   **Rename**
   ```
   Before: `getData()`, `tmp`, `x`
   After: `fetchUserProfile()`, `userEmail`, `currentIndex`
   ```

   **Simplify Conditionals**
   ```
   Before: Nested if/else chains
   After: Early returns, guard clauses, or strategy pattern
   ```

3. **Maintain Behavior**
   - [ ] All tests still pass
   - [ ] No new functionality added
   - [ ] Same inputs produce same outputs

## Phase 4: Validate

1. **Review Changes**
   - Is it more readable?
   - Is it simpler?
   - Is it more maintainable?
   - Did performance improve (or at least not degrade)?

2. **Test Coverage**
   - All existing tests pass
   - No regressions
   - Consider adding tests for newly exposed functions

3. **Documentation**
   - Update comments if structure changed
   - Update docs if API changed
   - Add migration notes if needed

## Phase 5: Complete

1. **Final Check**
   - [ ] Code is cleaner than before
   - [ ] Tests all pass
   - [ ] No functionality changed
   - [ ] Performance is acceptable
   - [ ] Documentation updated

2. **Commit & Review**
   - Clear commit message explaining the refactoring
   - Request code review
   - Be prepared to explain the changes

## Red Flags - Stop Refactoring If:

- Tests start failing unexpectedly
- Behavior is changing
- Scope is growing uncontrollably
- You're adding features, not refactoring

## Refactoring Patterns Reference

- **Extract Method**: Pull code into new function
- **Inline Method**: Replace function call with body
- **Move Method**: Relocate to better class
- **Extract Class**: Split responsibilities
- **Introduce Parameter Object**: Group related params
- **Replace Conditional with Polymorphism**: Use OOP for variants
- **Replace Magic Number with Constant**: Named constants

---

**Remember**: Leave the code better than you found it. Small, safe improvements add up.
