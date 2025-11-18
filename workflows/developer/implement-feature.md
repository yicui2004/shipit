# Workflow: Implement Feature

## Developer Mode - Feature Implementation Guide

This workflow helps you systematically implement new features with quality and maintainability in mind.

## Phase 1: Understanding

1. **Clarify Requirements**
   - What problem does this solve?
   - Who are the users?
   - What are the acceptance criteria?
   - Are there any constraints or dependencies?

2. **Define Success**
   - What does "done" look like?
   - What edge cases need handling?
   - What are the performance requirements?

## Phase 2: Design

1. **Architecture Planning**
   - Which components/modules are affected?
   - What's the data flow?
   - Are there any new dependencies needed?
   - How does this fit into existing architecture?

2. **API Design** (if applicable)
   - Function signatures
   - Input validation
   - Return types
   - Error handling strategy

3. **Data Modeling**
   - What data structures are needed?
   - Database schema changes?
   - State management considerations?

## Phase 3: Implementation

1. **Setup**
   - Create feature branch
   - Install any new dependencies
   - Set up test fixtures

2. **Code Structure**
   - Start with interfaces/types
   - Implement core logic
   - Add error handling
   - Write inline documentation

3. **Best Practices Checklist**
   - [ ] Meaningful variable/function names
   - [ ] Functions do one thing well
   - [ ] Proper error handling
   - [ ] Input validation
   - [ ] No magic numbers/strings
   - [ ] Comments explain "why", not "what"

## Phase 4: Quality Check

1. **Self-Review**
   - Read your code as if you're reviewing someone else's
   - Check for potential bugs
   - Look for simplification opportunities
   - Verify error paths

2. **Testing Preparation**
   - Is the code testable?
   - Are dependencies injectable?
   - Can you mock external services?

3. **Documentation**
   - Update relevant docs
   - Add code examples if needed
   - Document breaking changes

## Phase 5: Integration

1. **Local Testing**
   - Run existing tests
   - Test the new feature manually
   - Check edge cases

2. **Code Review Prep**
   - Clean up commits
   - Write clear commit messages
   - Prepare PR description

## Handoff to Tester

When ready, switch to `/tester` mode to:
- Create test plan
- Write automated tests
- Verify coverage

---

**Remember**: Ship features that you'd be confident maintaining at 3am.
