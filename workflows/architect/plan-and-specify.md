# Workflow: Plan & Specify

## Architect Mode - Technical Design & Implementation Spec

This workflow guides you from PRD to executable implementation specification.

## Phase 1: Technical Planning

### 1.1 Architecture Design

#### System Components
```
Component 1: [Name]
Purpose: [What it does]
Inputs: [What it receives]
Outputs: [What it produces]
Dependencies: [What it needs]

Component 2: [Name]
...
```

#### Data Flow Diagram
```
[User] → [API Gateway] → [Service A] → [Database]
                       ↓
                  [Service B] → [Cache]
```

#### Technology Decisions
```
Decision: [Technology choice]
Rationale:
- Reason 1
- Reason 2
Alternatives considered:
- Alt 1: Rejected because [reason]
- Alt 2: Rejected because [reason]
Tradeoffs:
- Pro 1
- Con 1
```

### 1.2 Data Modeling

#### Database Schema
```sql
-- Explicit schema definition
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);

-- Constraints
ALTER TABLE users ADD CONSTRAINT email_format
  CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$');
```

#### Data Structures
```typescript
// Explicit type definitions
interface User {
  id: string;          // UUID format
  email: string;       // Valid email format
  createdAt: Date;     // ISO 8601 timestamp
  updatedAt: Date;     // ISO 8601 timestamp
}

interface UserCreateRequest {
  email: string;       // Required, validated
}
```

### 1.3 API Design

#### Endpoint Specification
```
POST /api/v1/users
Description: Create a new user
Authentication: Required (API key)
Rate Limit: 100 requests/minute per API key

Request:
Headers:
  Content-Type: application/json
  Authorization: Bearer <api_key>

Body:
{
  "email": "user@example.com"  // Required, must be valid email format
}

Response 201 Created:
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@example.com",
  "createdAt": "2025-01-15T10:30:00Z",
  "updatedAt": "2025-01-15T10:30:00Z"
}

Response 400 Bad Request:
{
  "error": "INVALID_EMAIL",
  "message": "Email format is invalid",
  "field": "email"
}

Response 409 Conflict:
{
  "error": "EMAIL_EXISTS",
  "message": "User with this email already exists",
  "field": "email"
}

Response 429 Too Many Requests:
{
  "error": "RATE_LIMIT_EXCEEDED",
  "message": "Rate limit exceeded. Try again in 60 seconds",
  "retryAfter": 60
}

Response 500 Internal Server Error:
{
  "error": "INTERNAL_ERROR",
  "message": "An unexpected error occurred",
  "requestId": "req_abc123"
}
```

## Phase 2: Implementation Specification

### 2.1 Function Specifications

```
Function: calculateDiscount
Purpose: Calculate discounted price based on discount code

Input:
- price: number
  - Must be > 0
  - Maximum: 999999.99
  - Precision: 2 decimal places
- discountCode: string
  - Format: ALPHA10 (letters + numbers, 4-16 chars)
  - Case insensitive
  - Trimmed of whitespace

Output:
- number: discounted price (2 decimal precision)
- null: if discount code is invalid

Behavior:
- Validate price > 0, return null if invalid
- Validate discountCode format, return null if invalid
- Look up discount code in database
  - If not found: return null
  - If expired: return null
  - If not yet active: return null
  - If usage limit reached: return null
- Apply discount percentage to price
- Round to 2 decimal places
- Return discounted price

Edge Cases:
- price = 0: return null
- price < 0: return null
- discountCode = "": return null
- discountCode = whitespace only: return null
- discountCode = undefined: return null
- discountCode = null: return null
- Discount results in price <0: return 0.00
- Discount is 100%: return 0.00

Error Handling:
- Database connection error: throw DatabaseError
- Invalid price format: return null
- All errors logged with context

Performance:
- Database lookup: <50ms
- Total function execution: <100ms
- Cache discount codes for 5 minutes

Examples:
calculateDiscount(100.00, "SAVE20") → 80.00
calculateDiscount(100.00, "INVALID") → null
calculateDiscount(0, "SAVE20") → null
calculateDiscount(100.00, "") → null
```

### 2.2 Edge Case Matrix

| Input | Expected Output | Reason |
|-------|----------------|--------|
| (100, "SAVE20") | 80.00 | Valid discount |
| (100, "EXPIRED") | null | Code expired |
| (0, "SAVE20") | null | Invalid price |
| (-10, "SAVE20") | null | Negative price |
| (100, "") | null | Empty code |
| (100, "   ") | null | Whitespace only |
| (100, "invalid") | null | Code not found |
| (10, "100OFF") | 0.00 | 100% discount |

### 2.3 Error Handling Strategy

```
Error Type: ValidationError
When: Input validation fails
Action: Return null (or specific error code)
Log Level: debug
User Message: N/A (handled by caller)

Error Type: DatabaseError
When: Database operation fails
Action: Throw exception
Log Level: error
User Message: "Service temporarily unavailable"
Retry: Yes (3 attempts with exponential backoff)

Error Type: NetworkError
When: External API call fails
Action: Throw exception
Log Level: error
User Message: "Service temporarily unavailable"
Retry: Yes (3 attempts with exponential backoff)
```

## Phase 3: Security & Performance Specs

### 3.1 Security Requirements

```
Authentication:
- All endpoints require API key
- API keys stored as hashed values (bcrypt, cost 12)
- Rotate keys every 90 days

Authorization:
- Role-based access control (RBAC)
- Permissions: create, read, update, delete
- Principle of least privilege

Input Validation:
- Whitelist allowed characters
- Maximum lengths enforced
- SQL injection prevention (parameterized queries)
- XSS prevention (escape output)
- CSRF tokens for state-changing operations

Data Protection:
- PII encrypted at rest (AES-256)
- TLS 1.3 for data in transit
- Secrets in environment variables, not code

Audit Logging:
- Log all authentication attempts
- Log all data modifications
- Include: timestamp, user, action, resource, result
- Retain logs for 90 days
```

### 3.2 Performance Requirements

```
Response Time:
- p50: <100ms
- p95: <200ms
- p99: <500ms

Throughput:
- Handle 1000 requests/second
- Scale horizontally to 10,000 requests/second

Database:
- Read queries: <50ms
- Write queries: <100ms
- Connection pooling (min: 10, max: 100)
- Query timeout: 5 seconds

Caching:
- Cache hit ratio: >80%
- Cache TTL: 5 minutes
- Cache invalidation: on data update

Resource Limits:
- Memory: <512MB per instance
- CPU: <50% average utilization
```

## Phase 4: Testing Specification

### 4.1 Test Cases

```
Test: test_calculateDiscount_valid_code
Given: price = 100.00, code = "SAVE20"
When: calculateDiscount called
Then: returns 80.00

Test: test_calculateDiscount_invalid_code
Given: price = 100.00, code = "INVALID"
When: calculateDiscount called
Then: returns null

Test: test_calculateDiscount_zero_price
Given: price = 0, code = "SAVE20"
When: calculateDiscount called
Then: returns null

... (test for each edge case)
```

### 4.2 Integration Test Plan

```
Scenario: Create user end-to-end
1. POST /api/v1/users with valid email
2. Verify 201 response with user data
3. Verify user exists in database
4. Verify audit log entry created
5. Verify email not in cache
6. POST same email again
7. Verify 409 conflict response
```

## Phase 5: Specification Review

### Review Checklist
- [ ] All components identified
- [ ] Data models are explicit
- [ ] API contracts are complete
- [ ] Function signatures defined
- [ ] Input validation specified
- [ ] Error handling documented
- [ ] Edge cases enumerated
- [ ] Performance targets set
- [ ] Security requirements defined
- [ ] Test cases provided
- [ ] No ambiguous language
- [ ] All assumptions documented
- [ ] All decisions justified

### Ambiguity Check
Search for these words (usually indicate ambiguity):
- "appropriate", "suitable", "proper"
- "fast", "slow", "quick"
- "user-friendly", "intuitive"
- "secure", "safe" (without specifics)
- "handle", "deal with", "manage" (without details)

## Handoff to Builder

When specification is complete:
1. ✅ All sections filled out
2. ✅ No ambiguous language
3. ✅ All edge cases specified
4. ✅ All test cases defined
5. ✅ Technical decisions justified

**Switch to `/builder` mode to implement**

---

**Remember**: Every minute spent eliminating ambiguity saves hours of rework and prevents bugs.
