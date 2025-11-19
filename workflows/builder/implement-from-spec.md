# Workflow: Implement from Spec

## Builder Mode - Precision Implementation

This workflow guides you through implementing features with 95%+ spec accuracy.

## Phase 1: Pre-Implementation Verification

### Specification Completeness Check

Before writing any code, verify:

- [ ] **Functional requirements** are explicitly defined
- [ ] **API contracts** have input/output types
- [ ] **Edge cases** are enumerated
- [ ] **Error handling** is specified
- [ ] **Performance requirements** are quantified
- [ ] **Test cases** are provided
- [ ] **Technical decisions** are documented
- [ ] **No ambiguous language** present

### If Specification is Incomplete

**STOP** - Do not proceed with implementation

Actions:
1. Document what's missing
2. List specific questions
3. Switch to `/architect` mode
4. Get specification updated

❌ Do NOT guess or assume
❌ Do NOT make architectural decisions
❌ Do NOT invent requirements

## Phase 2: Environment Setup

### 2.1 Dependencies
```bash
# Install exact versions specified in spec
npm install package@1.2.3

# Verify installation
npm list package
```

### 2.2 Development Environment
- [ ] IDE/editor configured
- [ ] Linting rules match spec
- [ ] Formatting rules match spec
- [ ] Test framework installed
- [ ] Required tools available

### 2.3 Test Harness
```javascript
// Set up test file structure per spec
describe('ComponentName', () => {
  // Test cases from specification
  test('spec_requirement_1', () => {
    // Arrange
    // Act
    // Assert
  });
});
```

## Phase 3: Implementation

### 3.1 Read Specification Carefully

For each function/component:
1. Read the spec section completely
2. Understand inputs and outputs
3. Note all edge cases
4. Review error handling requirements
5. Check performance requirements

### 3.2 AI-Assisted Implementation

#### Prompt Template
```
Implement the following according to specification:

Function: [name from spec]
Purpose: [from spec]

Inputs:
[exact copy from spec]

Outputs:
[exact copy from spec]

Edge Cases:
[exact copy from spec]

Error Handling:
[exact copy from spec]

Requirements:
- Use TypeScript strict mode
- Follow [coding standard from spec]
- Include inline comments for complex logic
- Validate all inputs per spec
- Handle all error cases per spec
```

#### Example Prompt
```
Implement calculateDiscount according to specification:

Function: calculateDiscount
Purpose: Calculate discounted price based on discount code

Inputs:
- price: number (must be > 0, max 999999.99, 2 decimal places)
- discountCode: string (format ALPHA10, 4-16 chars, case insensitive, trimmed)

Output:
- number: discounted price (2 decimal precision), or
- null: if discount code is invalid

Edge Cases:
- price = 0: return null
- price < 0: return null
- discountCode = "": return null
- discountCode = whitespace only: return null
- discountCode = undefined: return null
- Discount results in price <0: return 0.00

Error Handling:
- Database connection error: throw DatabaseError
- Invalid price format: return null
- All errors logged with context

Requirements:
- Use TypeScript
- Validate all inputs
- Include JSDoc comments
- Follow error handling spec exactly
```

### 3.3 Incremental Implementation

Build in small, testable chunks:

```
1. Function signature
2. Input validation
3. Happy path logic
4. Edge case handling
5. Error handling
6. Logging
7. Documentation
```

#### Implementation Checklist (per function)
- [ ] Function signature matches spec
- [ ] Input validation per spec
- [ ] All edge cases handled
- [ ] All error cases handled
- [ ] Output format matches spec
- [ ] Inline documentation added
- [ ] No magic numbers/strings
- [ ] Logging per spec
- [ ] Performance requirements met

### 3.4 Code Quality Standards

#### Naming Conventions
```javascript
// ✅ Descriptive, matches spec
function calculateDiscountedPrice(price: number, code: string): number | null

// ❌ Abbreviated, unclear
function calcDisc(p: number, c: string): number | null
```

#### Function Size
```javascript
// ✅ Single responsibility, ~30 lines
function validateDiscountCode(code: string): boolean {
  // Focused logic
}

// ❌ Too many responsibilities, 100+ lines
function processEverything() {
  // Validation
  // Calculation
  // Database access
  // Logging
  // Notification
}
```

#### Error Handling
```javascript
// ✅ Per specification
if (price <= 0) {
  logger.debug('Invalid price', { price });
  return null;
}

// ❌ Not in spec, assumed behavior
if (price <= 0) {
  throw new Error('Price must be positive');
}
```

## Phase 4: Validation Loop

### 4.1 Self-Review

For each implemented component:

1. **Read spec section again**
2. **Compare implementation to spec**
   - Does signature match?
   - Are all inputs validated?
   - Are all edge cases handled?
   - Is error handling correct?
3. **Check against acceptance criteria**
4. **Verify performance requirements**

### 4.2 Test Against Spec

```javascript
// Run tests defined in specification
npm test

// Example test from spec
test('returns null for invalid discount code', () => {
  const result = calculateDiscount(100, 'INVALID');
  expect(result).toBe(null);
});
```

### 4.3 Gap Analysis

| Spec Requirement | Implementation Status | Evidence |
|------------------|----------------------|----------|
| Return null for invalid code | ✅ Implemented | Test passes |
| Validate price > 0 | ✅ Implemented | Test passes |
| Log errors | ❌ Missing | No logging |
| Cache results | ⚠️ Partial | Missing TTL |

### 4.4 Fix Gaps

For each gap:
1. Re-read spec requirement
2. Implement exactly per spec
3. Test
4. Verify against acceptance criteria

## Phase 5: Documentation

### 5.1 Inline Documentation

```typescript
/**
 * Calculates discounted price based on discount code.
 * Implements Spec Section 3.2: Discount Calculation
 *
 * @param price - Original price (must be > 0)
 * @param discountCode - Discount code (4-16 alphanumeric chars)
 * @returns Discounted price or null if code invalid
 *
 * @example
 * calculateDiscount(100, 'SAVE20') // returns 80.00
 * calculateDiscount(100, 'INVALID') // returns null
 * calculateDiscount(0, 'SAVE20') // returns null
 */
function calculateDiscount(
  price: number,
  discountCode: string
): number | null {
  // Validate price (Spec 3.2.1)
  if (price <= 0) {
    logger.debug('Invalid price', { price });
    return null;
  }

  // Validate code format (Spec 3.2.2)
  if (!isValidCodeFormat(discountCode)) {
    logger.debug('Invalid code format', { discountCode });
    return null;
  }

  // Implementation continues...
}
```

### 5.2 Implementation Notes

Document any spec clarifications or decisions:
```markdown
## Implementation Notes

### Section 3.2 - Discount Calculation
- Implemented price validation before code lookup (performance optimization)
- Used bcrypt for code hashing (security requirement from spec 4.1)
- Cache TTL set to 300 seconds (5 minutes per spec 5.2)
```

## Phase 6: Pre-Handoff Checklist

Before switching to `/tester` mode:

- [ ] All spec requirements implemented
- [ ] All acceptance criteria met
- [ ] All edge cases handled per spec
- [ ] All error handling per spec
- [ ] All tests pass
- [ ] Code is clean and readable
- [ ] Inline documentation complete
- [ ] No hardcoded values
- [ ] No architectural decisions made without spec
- [ ] Performance requirements met
- [ ] Security requirements met

## Common Mistakes to Avoid

### ❌ Making Assumptions
```javascript
// Spec doesn't say what to do with negative discounts
// DON'T assume - ask Architect
if (discount < 0) {
  return price; // ❌ Not in spec!
}
```

### ❌ Over-Engineering
```javascript
// Spec says return null for invalid codes
// DON'T add error codes not in spec
return {
  success: false,
  errorCode: 'INVALID_CODE',
  details: {...}
}; // ❌ Spec says return null!
```

### ❌ Skipping Edge Cases
```javascript
// Spec lists empty string as edge case
// DON'T skip it
function process(input: string) {
  // ❌ No empty string check
  return input.toUpperCase();
}
```

### ✅ Follow Spec Exactly
```javascript
// Spec says: "return null for invalid codes"
if (!isValidCode(code)) {
  return null; // ✅ Exactly per spec
}
```

## Handoff to Tester

When implementation is complete:
1. All checklist items complete
2. Self-review passed
3. Local tests pass
4. Documentation complete

**Switch to `/tester` mode for validation**

Provide Tester with:
- Specification document
- Implementation code
- Test results
- Any clarifications or decisions made

---

**Remember**: Your job is precision execution. Aim for 95%+ spec accuracy. When in doubt, ask the Architect.
