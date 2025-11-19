# Workflow: Create Test Plan

## Tester Mode - Test Planning Guide

This workflow helps you design comprehensive test strategies for features.

## Phase 1: Understand the Feature

1. **Requirements Analysis**
   - What is the feature supposed to do?
   - Who are the users?
   - What are the acceptance criteria?
   - What are the business rules?

2. **Technical Understanding**
   - What components are involved?
   - What's the data flow?
   - What external dependencies exist?
   - What can go wrong?

## Phase 2: Identify Test Scenarios

1. **Happy Path**
   - Normal, expected usage
   - Valid inputs
   - Successful outcomes
   - Common user workflows

2. **Edge Cases**
   - Boundary values (min, max, just inside, just outside)
   - Empty inputs (null, undefined, "", [], {})
   - Large inputs (huge arrays, long strings, big numbers)
   - Special characters and encoding
   - Timing edge cases (race conditions, timeouts)

3. **Error Cases**
   - Invalid inputs
   - Missing required data
   - Unauthorized access
   - Network failures
   - Dependency failures
   - Resource exhaustion

4. **Integration Points**
   - API calls
   - Database operations
   - File system operations
   - Third-party services
   - Message queues

## Phase 3: Design Test Strategy

1. **Test Pyramid Distribution**
   ```
   E2E Tests (10%)     ▲ Slow, brittle, comprehensive
   Integration (20%)   █ Medium speed, test interactions
   Unit Tests (70%)    ███ Fast, focused, isolated
   ```

2. **Unit Tests**
   - Test individual functions/methods
   - Mock external dependencies
   - Fast execution (<1ms each)
   - Focus: business logic, edge cases, error handling

3. **Integration Tests**
   - Test component interactions
   - Use real dependencies when possible
   - Moderate speed (10-100ms each)
   - Focus: data flow, API contracts, DB queries

4. **E2E Tests**
   - Test complete user workflows
   - Full stack, real environment
   - Slower execution (1-10s each)
   - Focus: critical user journeys only

## Phase 4: Write Test Plan Document

### Test Plan Template

```markdown
# Test Plan: [Feature Name]

## Overview
- Feature description
- Testing scope
- Testing approach

## Test Scenarios

### 1. Happy Path Tests
| Scenario | Input | Expected Output | Priority |
|----------|-------|-----------------|----------|
| ...      | ...   | ...             | High     |

### 2. Edge Case Tests
| Scenario | Input | Expected Output | Priority |
|----------|-------|-----------------|----------|
| ...      | ...   | ...             | Medium   |

### 3. Error Case Tests
| Scenario | Input | Expected Output | Priority |
|----------|-------|-----------------|----------|
| ...      | ...   | ...             | High     |

## Test Types

- [ ] Unit Tests: [Number of tests planned]
- [ ] Integration Tests: [Number]
- [ ] E2E Tests: [Number]
- [ ] Performance Tests: [If applicable]
- [ ] Security Tests: [If applicable]

## Coverage Goals

- Code coverage: 80%+
- Branch coverage: 75%+
- Critical paths: 100%

## Testing Environment

- Dependencies needed
- Test data requirements
- Mock/stub strategy

## Risks & Mitigations

- Potential testing challenges
- Mitigation strategies

## Timeline

- Test writing: [Estimate]
- Test execution: [Estimate]
```

## Phase 5: Prioritize Tests

1. **High Priority** (Must have)
   - Core functionality
   - Security-critical paths
   - Data integrity
   - Common user workflows

2. **Medium Priority** (Should have)
   - Edge cases
   - Error handling
   - Less common scenarios

3. **Low Priority** (Nice to have)
   - Rare edge cases
   - Non-critical features
   - UI cosmetics

## Phase 6: Review Test Plan

1. **Completeness Check**
   - [ ] All requirements covered?
   - [ ] All edge cases identified?
   - [ ] All error paths considered?
   - [ ] Integration points tested?

2. **Feasibility Check**
   - [ ] Tests are automatable?
   - [ ] Test data available?
   - [ ] Mocking strategy clear?
   - [ ] Execution time reasonable?

3. **Stakeholder Review**
   - Share with developers
   - Validate assumptions
   - Adjust based on feedback

## Test Design Principles

1. **F.I.R.S.T. Principles**
   - **Fast**: Tests run quickly
   - **Independent**: No dependencies between tests
   - **Repeatable**: Consistent results
   - **Self-validating**: Clear pass/fail
   - **Timely**: Written early, not after

2. **Coverage Types**
   - **Statement coverage**: Each line executed
   - **Branch coverage**: Each condition tested
   - **Path coverage**: All execution paths
   - **Function coverage**: All functions called

## Common Test Scenarios Template

### Authentication/Authorization
- [ ] Valid credentials
- [ ] Invalid credentials
- [ ] Expired token
- [ ] Missing token
- [ ] Insufficient permissions
- [ ] SQL injection attempts

### CRUD Operations
- [ ] Create with valid data
- [ ] Create with invalid data
- [ ] Create duplicate
- [ ] Read existing
- [ ] Read non-existent
- [ ] Update valid
- [ ] Update non-existent
- [ ] Delete existing
- [ ] Delete non-existent

### Input Validation
- [ ] Required fields missing
- [ ] Invalid format
- [ ] Out of range values
- [ ] Special characters
- [ ] SQL/XSS injection attempts
- [ ] Unicode handling

### API Testing
- [ ] Valid request
- [ ] Invalid request format
- [ ] Missing required params
- [ ] Rate limiting
- [ ] Timeout handling
- [ ] Large payloads

---

**Next Step**: Once plan is approved, switch to `/tester write` to implement tests!

**Remember**: A good test plan catches bugs before they're written.
