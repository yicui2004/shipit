# Workflow: Review Coverage

## Tester Mode - Test Coverage Analysis Guide

This workflow helps you measure and improve test coverage effectively.

## Phase 1: Generate Coverage Report

### JavaScript/TypeScript (Jest)

```bash
npm test -- --coverage
```

### Python (pytest + coverage)

```bash
pytest --cov=src --cov-report=html --cov-report=term
```

### Java (JaCoCo)

```bash
mvn test jacoco:report
```

### Go

```bash
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

## Phase 2: Understand Coverage Metrics

### 1. Statement Coverage

```
Lines executed / Total lines

Example:
10 lines executed out of 15 total = 66.7% coverage
```

**Goal**: 80%+ on critical code paths

### 2. Branch Coverage

```
Branches executed / Total branches

Example:
if (x > 0) {        // Branch 1: x > 0
  doA();
} else {            // Branch 2: x <= 0
  doB();
}
Both paths tested = 100% branch coverage
Only one tested = 50% branch coverage
```

**Goal**: 75%+ on critical logic

### 3. Function Coverage

```
Functions called / Total functions

Example:
8 functions tested out of 10 = 80% function coverage
```

**Goal**: 90%+ (most functions should have at least one test)

### 4. Line Coverage

```
Executable lines hit / Total executable lines
```

**Goal**: 80%+ overall

## Phase 3: Interpret Coverage Report

### Reading Coverage Output

```
File                | % Stmts | % Branch | % Funcs | % Lines | Uncovered Lines
--------------------|---------|----------|---------|---------|----------------
src/
  auth.js           |   95.00 |    87.50 |  100.00 |   95.00 | 42-43
  users.js          |   60.00 |    50.00 |   66.67 |   60.00 | 15-20,35-40
  utils.js          |  100.00 |   100.00 |  100.00 |  100.00 |
--------------------|---------|----------|---------|---------|----------------
Total               |   78.33 |    75.00 |   83.33 |   78.33 |
```

### Analysis Questions

1. **Which files have low coverage?**
   - `users.js` at 60% needs attention
   - Focus on files with <80% coverage

2. **Which lines are uncovered?**
   - `users.js:15-20, 35-40` not tested
   - Investigate why these lines aren't covered

3. **Are critical paths covered?**
   - Authentication (auth.js) is well-covered at 95%
   - Good! Security-critical code should be >90%

## Phase 4: Identify Coverage Gaps

### Priority 1: Critical Code (Must be 90%+)

- [ ] Authentication & authorization
- [ ] Payment processing
- [ ] Data validation
- [ ] Security checks
- [ ] Error handling for critical paths

### Priority 2: Business Logic (Target 80%+)

- [ ] Core features
- [ ] Data transformations
- [ ] Calculations
- [ ] State management

### Priority 3: Supporting Code (Target 70%+)

- [ ] Utilities
- [ ] Helpers
- [ ] Configuration
- [ ] UI components

### Acceptable Low Coverage

- Trivial getters/setters
- Generated code
- Simple pass-through functions
- Framework boilerplate
- Main/entry point files

## Phase 5: Improve Coverage

### Strategy 1: Add Missing Tests

```javascript
// Uncovered line in users.js:15-20
function deleteUser(id) {
  if (!id) throw new Error('ID required');  // Line 15 - UNCOVERED
  return db.delete('users', id);            // Line 16 - covered
}

// Add test for uncovered branch
it('should throw error when deleting user without ID', () => {
  expect(() => deleteUser(null)).toThrow('ID required');
});
```

### Strategy 2: Test Edge Cases

```javascript
// Add tests for boundary conditions
describe('calculateDiscount', () => {
  it('should handle 0% discount', () => {
    expect(calculateDiscount(100, 0)).toBe(100);
  });

  it('should handle 100% discount', () => {
    expect(calculateDiscount(100, 100)).toBe(0);
  });

  it('should handle fractional amounts', () => {
    expect(calculateDiscount(99.99, 10)).toBe(89.99);
  });
});
```

### Strategy 3: Test Error Paths

```javascript
// Cover error handling branches
it('should handle network error', async () => {
  mockApi.mockRejectedValue(new NetworkError());
  await expect(fetchData()).rejects.toThrow(NetworkError);
});

it('should handle invalid response', async () => {
  mockApi.mockResolvedValue(null);
  await expect(processResponse()).rejects.toThrow('Invalid response');
});
```

## Phase 6: Coverage Report Analysis

### Green Flags ✅

- **80%+ overall coverage**: Good baseline
- **High branch coverage**: Logic paths tested
- **Critical paths at 90%+**: Security and core features well-tested
- **Consistent coverage**: No files significantly below average

### Yellow Flags ⚠️

- **60-80% coverage**: Acceptable but room for improvement
- **Low branch coverage**: Conditional logic not fully tested
- **Coverage gaps in important files**: Need attention
- **Many uncovered error paths**: Exception handling not tested

### Red Flags 🚩

- **<60% coverage**: Insufficient testing
- **Critical code <80%**: High-risk areas under-tested
- **0% coverage on any file**: File completely untested
- **Decreasing coverage trend**: Tests not keeping up with code

## Phase 7: Quality vs Quantity

### Coverage Doesn't Guarantee Quality

```javascript
// 100% coverage, but BAD test
it('should work', () => {
  const result = complexFunction(input);
  // No assertion! 💀
});

// Better test with meaningful assertions
it('should calculate total price with tax', () => {
  const result = calculatePrice(100, 0.1);
  expect(result.subtotal).toBe(100);
  expect(result.tax).toBe(10);
  expect(result.total).toBe(110);
});
```

### Focus on Meaningful Tests

- ✅ Test behavior, not implementation
- ✅ Test edge cases and error paths
- ✅ Use descriptive assertions
- ✅ Test business requirements
- ❌ Don't chase 100% coverage blindly

## Phase 8: Continuous Monitoring

### Set Coverage Thresholds

```json
// package.json (Jest)
{
  "jest": {
    "coverageThreshold": {
      "global": {
        "statements": 80,
        "branches": 75,
        "functions": 80,
        "lines": 80
      },
      "src/auth/": {
        "statements": 90,
        "branches": 85,
        "functions": 90,
        "lines": 90
      }
    }
  }
}
```

### CI/CD Integration

```yaml
# .github/workflows/test.yml
- name: Run tests with coverage
  run: npm test -- --coverage

- name: Check coverage thresholds
  run: |
    if [ $(cat coverage/coverage-summary.json | jq '.total.statements.pct') -lt 80 ]; then
      echo "Coverage below threshold"
      exit 1
    fi
```

## Coverage Improvement Plan Template

```markdown
## Coverage Analysis: [Date]

### Current Status
- Overall: 78%
- Target: 85%
- Gap: 7%

### Files Needing Attention
1. users.js (60%) - 25 lines uncovered
2. payments.js (70%) - 15 lines uncovered

### Action Items
- [ ] Add tests for users.js:15-20 (error handling)
- [ ] Add tests for users.js:35-40 (edge cases)
- [ ] Add tests for payments.js:45-60 (refund flow)
- [ ] Increase branch coverage in validation.js

### Timeline
- Week 1: Bring users.js to 80%
- Week 2: Bring payments.js to 85%
- Week 3: Address edge cases across the board
```

## Best Practices

1. **Track trends**: Coverage should not decrease over time
2. **Review before merge**: Check coverage on every PR
3. **Balance coverage**: Don't sacrifice test quality for numbers
4. **Focus on critical code**: 90%+ on security, auth, payments
5. **Use coverage to find gaps**: Not as a goal itself
6. **Test behavior**: Not just to increase coverage

## Tools Reference

- **Jest**: JavaScript/TypeScript
- **pytest-cov**: Python
- **JaCoCo**: Java
- **SimpleCov**: Ruby
- **go test -cover**: Go
- **Coveralls/Codecov**: CI integration

---

**Remember**: Coverage is a tool, not a goal. High coverage with bad tests is worse than lower coverage with good tests.
