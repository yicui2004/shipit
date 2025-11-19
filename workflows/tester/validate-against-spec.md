# Workflow: Validate Against Spec

## Tester Mode - Specification Validation

This workflow guides you through validating implementation against specification with 100% spec coverage.

## Phase 1: Specification Analysis

### 1.1 Extract Requirements

Read the specification and create a requirements matrix:

| Req ID | Requirement | Acceptance Criteria | Test Priority |
|--------|-------------|---------------------|---------------|
| REQ-1 | Return null for invalid code | AC-1.1, AC-1.2 | P0 |
| REQ-2 | Validate price > 0 | AC-2.1 | P0 |
| REQ-3 | Apply discount percentage | AC-3.1, AC-3.2 | P0 |

### 1.2 Extract Edge Cases

| Edge Case | Spec Section | Expected Behavior | Test Name |
|-----------|--------------|-------------------|-----------|
| price = 0 | 3.2.1 | Return null | test_price_zero |
| price < 0 | 3.2.1 | Return null | test_price_negative |
| code = "" | 3.2.2 | Return null | test_code_empty |

### 1.3 Extract Error Conditions

| Error Condition | Spec Section | Expected Behavior | Test Name |
|----------------|--------------|-------------------|-----------|
| DB connection fails | 3.2.3 | Throw DatabaseError | test_db_error |
| Invalid format | 3.2.4 | Return null | test_invalid_format |

## Phase 2: Test Plan Creation

### 2.1 Map Tests to Spec (1:1 Mapping)

```markdown
## Test Plan: calculateDiscount Function

### Spec Section 3.2.1: Price Validation
- test_price_valid → Verify price > 0 accepted
- test_price_zero → Verify price = 0 returns null
- test_price_negative → Verify price < 0 returns null
- test_price_max → Verify price = 999999.99 accepted
- test_price_too_large → Verify price > 999999.99 returns null

### Spec Section 3.2.2: Discount Code Validation
- test_code_valid → Verify valid code format accepted
- test_code_empty → Verify empty string returns null
- test_code_whitespace → Verify whitespace-only returns null
- test_code_too_short → Verify <4 chars returns null
- test_code_too_long → Verify >16 chars returns null
- test_code_special_chars → Verify special chars returns null
- test_code_case_insensitive → Verify case doesn't matter

### Spec Section 3.2.3: Discount Application
- test_discount_calculation → Verify correct percentage applied
- test_discount_rounding → Verify 2 decimal precision
- test_discount_100_percent → Verify 100% discount returns 0.00
- test_discount_exceeds_price → Verify discount > price returns 0.00
```

### 2.2 Coverage Estimation

```
Total Spec Requirements: 15
Tests Planned: 20
Spec Coverage: 100% (all requirements have tests)

Edge Cases in Spec: 8
Edge Case Tests: 8
Edge Case Coverage: 100%

Error Conditions in Spec: 3
Error Condition Tests: 3
Error Coverage: 100%
```

## Phase 3: Test Implementation

### 3.1 Test Structure

```typescript
/**
 * Validates Spec Requirement REQ-1 (Section 3.2.2):
 * "Function must return null for invalid discount codes"
 *
 * Acceptance Criteria:
 * - AC-1.1: Invalid code "INVALID" returns null
 * - AC-1.2: Empty code "" returns null
 * - AC-1.3: Undefined code returns null
 */
describe('calculateDiscount - Spec Section 3.2.2: Invalid Codes', () => {
  test('returns null for non-existent code per REQ-1/AC-1.1', () => {
    // Arrange
    const price = 100.00;
    const code = 'INVALID';

    // Act
    const result = calculateDiscount(price, code);

    // Assert
    expect(result).toBe(null);
  });

  test('returns null for empty string per REQ-1/AC-1.2', () => {
    // Arrange
    const price = 100.00;
    const code = '';

    // Act
    const result = calculateDiscount(price, code);

    // Assert
    expect(result).toBe(null);
  });
});
```

### 3.2 Effective Test Names

Format: `test_<function>_<behavior>_per_<spec_section>`

✅ Good:
```typescript
test_calculateDiscount_returns_null_for_zero_price_per_spec_3_2_1()
test_calculateDiscount_applies_20_percent_discount_per_spec_3_2_3()
test_calculateDiscount_rounds_to_2_decimals_per_spec_3_2_4()
```

❌ Bad:
```typescript
test_discount()
test_edge_case_1()
test_it_works()
```

### 3.3 Precise Failure Messages

```typescript
// ✅ Good - References spec explicitly
test('validates price per spec 3.2.1', () => {
  const result = calculateDiscount(0, 'SAVE20');

  expect(result).toBe(
    null,
    `Spec 3.2.1 requires: "Return null for price <= 0". ` +
    `Got: ${result} for price=0`
  );
});

// ❌ Bad - Generic message
test('validates price', () => {
  const result = calculateDiscount(0, 'SAVE20');
  expect(result).toBe(null); // No context
});
```

### 3.4 Edge Case Tests

```typescript
describe('Edge Cases per Spec Section 3.2.5', () => {
  // Test each edge case from specification
  const edgeCases = [
    { price: 0, code: 'SAVE20', expected: null, spec: '3.2.5.1' },
    { price: -10, code: 'SAVE20', expected: null, spec: '3.2.5.2' },
    { price: 100, code: '', expected: null, spec: '3.2.5.3' },
    { price: 100, code: '   ', expected: null, spec: '3.2.5.4' },
    { price: 10, code: '100OFF', expected: 0.00, spec: '3.2.5.5' },
  ];

  edgeCases.forEach(({ price, code, expected, spec }) => {
    test(`price=${price}, code="${code}" per spec ${spec}`, () => {
      const result = calculateDiscount(price, code);
      expect(result).toBe(expected);
    });
  });
});
```

### 3.5 Error Condition Tests

```typescript
describe('Error Handling per Spec Section 3.2.6', () => {
  test('throws DatabaseError on connection failure per spec 3.2.6.1', async () => {
    // Arrange - Mock database failure
    mockDatabase.mockRejectedValue(new Error('Connection failed'));

    // Act & Assert
    await expect(
      calculateDiscount(100, 'SAVE20')
    ).rejects.toThrow(DatabaseError);
  });

  test('logs error with context per spec 3.2.6.2', async () => {
    // Arrange
    const mockLogger = jest.spyOn(logger, 'error');
    mockDatabase.mockRejectedValue(new Error('Connection failed'));

    // Act
    try {
      await calculateDiscount(100, 'SAVE20');
    } catch (e) {
      // Expected
    }

    // Assert
    expect(mockLogger).toHaveBeenCalledWith(
      expect.stringContaining('Database error'),
      expect.objectContaining({
        price: 100,
        code: 'SAVE20'
      })
    );
  });
});
```

## Phase 4: Test Execution & Validation

### 4.1 Run Tests

```bash
# Run all tests
npm test

# Run with coverage
npm test -- --coverage

# Run specific spec section
npm test -- calculateDiscount
```

### 4.2 Analyze Results

```
Test Results:
✅ 18 passed
❌ 2 failed
⏭️ 0 skipped

Spec Coverage:
✅ Requirements: 15/15 (100%)
✅ Edge Cases: 8/8 (100%)
❌ Error Conditions: 2/3 (67%) ← Gap!

Code Coverage:
✅ Lines: 92%
✅ Branches: 87%
✅ Functions: 100%
```

### 4.3 Identify Spec Deviations

| Test | Spec Section | Expected | Actual | Status |
|------|--------------|----------|--------|--------|
| test_price_zero | 3.2.1 | null | undefined | ❌ FAIL |
| test_db_error | 3.2.6.1 | DatabaseError | Error | ❌ FAIL |

## Phase 5: Report Results

### 5.1 Spec Violation Report

```markdown
## Spec Validation Report

### Implementation: calculateDiscount
### Spec Version: 1.0
### Test Date: 2025-01-15
### Tester: [Name]

### Summary
- Total Spec Requirements: 15
- Requirements Passed: 13 (87%)
- Requirements Failed: 2 (13%)
- Spec Coverage: 100%

### ❌ Spec Violations

#### Violation 1: Invalid Return Type for Zero Price
**Spec Section**: 3.2.1
**Requirement**: "Return null for price <= 0"
**Expected**: null
**Actual**: undefined
**Test**: test_calculateDiscount_returns_null_for_zero_price
**Evidence**:
```
calculateDiscount(0, 'SAVE20') returned undefined
Expected: null
```
**Severity**: High
**Action Required**: Builder must fix implementation

#### Violation 2: Wrong Error Type
**Spec Section**: 3.2.6.1
**Requirement**: "Throw DatabaseError on connection failure"
**Expected**: DatabaseError
**Actual**: Generic Error
**Test**: test_calculateDiscount_throws_database_error
**Evidence**:
```
Expected: DatabaseError
Received: Error: Connection failed
```
**Severity**: Medium
**Action Required**: Builder must fix error handling

### ✅ Passing Requirements
- REQ-1: Invalid code validation (3/3 tests)
- REQ-2: Code format validation (5/5 tests)
- REQ-3: Discount calculation (3/3 tests)
...

### ⚠️ Spec Ambiguities Found
None

### 📊 Coverage Metrics
- Spec Requirements: 100%
- Edge Cases: 100%
- Error Conditions: 100%
- Code Coverage: 92%
```

### 5.2 Decision Tree

Based on test results, choose next action:

```
All tests pass?
  ├─ YES → Document results, ready to ship ✅
  └─ NO → Tests failed
      ├─ Implementation doesn't match spec?
      │   └─ Report violations to Builder → /builder ❌
      ├─ Spec is ambiguous?
      │   └─ Document ambiguities → /architect ⚠️
      └─ Spec has gaps?
          └─ Document missing cases → /architect 🔍
```

## Phase 6: Continuous Validation

### 6.1 Regression Testing

```typescript
describe('Regression Tests', () => {
  test('bug-fix-123: discount codes case insensitive', () => {
    // Regression test for bug #123
    // Spec 3.2.2 requires case insensitivity
    expect(calculateDiscount(100, 'SAVE20')).toBe(80);
    expect(calculateDiscount(100, 'save20')).toBe(80);
    expect(calculateDiscount(100, 'SaVe20')).toBe(80);
  });
});
```

### 6.2 Performance Validation

```typescript
describe('Performance per Spec Section 3.2.7', () => {
  test('execution time <100ms per spec 3.2.7.1', async () => {
    const start = performance.now();

    await calculateDiscount(100, 'SAVE20');

    const duration = performance.now() - start;
    expect(duration).toBeLessThan(100);
  });

  test('handles 1000 requests/sec per spec 3.2.7.2', async () => {
    const requests = Array(1000).fill(null).map(() =>
      calculateDiscount(100, 'SAVE20')
    );

    const start = performance.now();
    await Promise.all(requests);
    const duration = performance.now() - start;

    expect(duration).toBeLessThan(1000); // <1 second for 1000 requests
  });
});
```

## Common Testing Mistakes to Avoid

### ❌ Testing Implementation, Not Spec
```typescript
// ❌ Bad - Testing internal implementation detail
test('uses bcrypt for hashing', () => {
  expect(mockBcrypt).toHaveBeenCalled();
});

// ✅ Good - Testing spec requirement
test('validates code format per spec 3.2.2', () => {
  expect(calculateDiscount(100, 'INVALID')).toBe(null);
});
```

### ❌ Vague Assertions
```typescript
// ❌ Bad
test('works correctly', () => {
  const result = calculateDiscount(100, 'SAVE20');
  expect(result).toBeTruthy();
});

// ✅ Good
test('applies 20% discount per spec 3.2.3', () => {
  const result = calculateDiscount(100, 'SAVE20');
  expect(result).toBe(80.00);
});
```

### ❌ Missing Edge Cases
```typescript
// ❌ Bad - Only happy path
test('calculates discount', () => {
  expect(calculateDiscount(100, 'SAVE20')).toBe(80);
});

// ✅ Good - All edge cases from spec
describe('Edge cases per spec 3.2.5', () => {
  test('price = 0');
  test('price < 0');
  test('code empty');
  test('code whitespace');
  // ... all edge cases
});
```

## Handoff Decision

### Switch to `/builder` if:
- Implementation doesn't match spec
- Provide detailed violation report

### Switch to `/architect` if:
- Spec is ambiguous or contradictory
- Spec has gaps (undefined behavior)
- Provide examples of issues

### Ready to Ship if:
- All tests pass
- 100% spec coverage
- No regressions

---

**Remember**: You validate the contract between Architect and Builder. Test the spec, report precisely, ship with confidence.
