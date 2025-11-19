# Workflow: Write Tests

## Tester Mode - Test Implementation Guide

This workflow helps you write effective, maintainable automated tests.

## Phase 1: Setup

1. **Environment Preparation**
   - [ ] Test framework installed (Jest, pytest, JUnit, etc.)
   - [ ] Test runner configured
   - [ ] Coverage tools set up
   - [ ] Mocking libraries available

2. **Test File Structure**
   ```
   tests/
   ├── unit/
   │   ├── components/
   │   ├── services/
   │   └── utils/
   ├── integration/
   │   ├── api/
   │   └── database/
   └── e2e/
       └── workflows/
   ```

3. **Naming Conventions**
   - `test_*.py` or `*.test.js` or `*Test.java`
   - Clear, descriptive names
   - Mirror source code structure

## Phase 2: Write Unit Tests

### Test Structure: Arrange-Act-Assert

```javascript
// Example in JavaScript/Jest
describe('UserService', () => {
  describe('createUser', () => {
    it('should create user with valid data', () => {
      // Arrange
      const userData = { name: 'John', email: 'john@example.com' };
      const mockDb = jest.fn().mockResolvedValue({ id: 1, ...userData });

      // Act
      const result = await createUser(userData, mockDb);

      // Assert
      expect(result).toEqual({ id: 1, name: 'John', email: 'john@example.com' });
      expect(mockDb).toHaveBeenCalledWith(userData);
    });

    it('should throw error with invalid email', () => {
      // Arrange
      const userData = { name: 'John', email: 'invalid' };

      // Act & Assert
      expect(() => createUser(userData)).toThrow('Invalid email');
    });
  });
});
```

### Test Naming Pattern

```
it('should [expected behavior] when [condition]')

Examples:
- should return user when valid ID provided
- should throw error when user not found
- should update balance when deposit succeeds
```

## Phase 3: Test Coverage Areas

### 1. Happy Path Tests

```javascript
it('should successfully process payment with valid card', async () => {
  const payment = { amount: 100, card: validCard };
  const result = await processPayment(payment);
  expect(result.status).toBe('success');
});
```

### 2. Edge Case Tests

```javascript
it('should handle empty array', () => {
  expect(calculateAverage([])).toBe(0);
});

it('should handle maximum value', () => {
  expect(validateAge(120)).toBe(true);
});

it('should handle minimum value', () => {
  expect(validateAge(0)).toBe(true);
});
```

### 3. Error Case Tests

```javascript
it('should throw error when amount is negative', () => {
  expect(() => processPayment({ amount: -10 }))
    .toThrow('Amount must be positive');
});

it('should handle network timeout', async () => {
  mockApi.mockRejectedValue(new TimeoutError());
  await expect(fetchData()).rejects.toThrow(TimeoutError);
});
```

### 4. Boundary Tests

```javascript
it('should reject age 17 (just below minimum)', () => {
  expect(isAdult(17)).toBe(false);
});

it('should accept age 18 (exactly minimum)', () => {
  expect(isAdult(18)).toBe(true);
});
```

## Phase 4: Mocking & Stubbing

### When to Mock

- External APIs
- Database calls
- File system operations
- Time-dependent code
- Random number generation
- Third-party services

### Mock Example

```javascript
// Mock external API
jest.mock('./api', () => ({
  fetchUser: jest.fn()
}));

it('should handle API response', async () => {
  fetchUser.mockResolvedValue({ id: 1, name: 'Alice' });
  const user = await getUser(1);
  expect(user.name).toBe('Alice');
});
```

### Stub Example

```python
# Python with unittest.mock
from unittest.mock import patch

@patch('module.datetime')
def test_is_weekend(mock_datetime):
    # Mock Saturday
    mock_datetime.now.return_value.weekday.return_value = 5
    assert is_weekend() == True
```

## Phase 5: Integration Tests

### API Integration Test

```javascript
describe('User API', () => {
  beforeAll(async () => {
    await setupTestDatabase();
  });

  afterAll(async () => {
    await cleanupTestDatabase();
  });

  it('should create and retrieve user', async () => {
    // Create user via API
    const createResponse = await request(app)
      .post('/api/users')
      .send({ name: 'Alice', email: 'alice@test.com' })
      .expect(201);

    // Retrieve user via API
    const getResponse = await request(app)
      .get(`/api/users/${createResponse.body.id}`)
      .expect(200);

    expect(getResponse.body.name).toBe('Alice');
  });
});
```

### Database Integration Test

```python
def test_user_repository_integration():
    # Arrange
    db = get_test_database()
    repo = UserRepository(db)
    user_data = {"name": "Bob", "email": "bob@test.com"}

    # Act
    created_user = repo.create(user_data)
    retrieved_user = repo.find_by_id(created_user.id)

    # Assert
    assert retrieved_user.name == "Bob"
    assert retrieved_user.email == "bob@test.com"
```

## Phase 6: E2E Tests

### User Workflow Test

```javascript
describe('Purchase Flow', () => {
  it('should complete purchase from browse to confirmation', async () => {
    // Login
    await loginPage.login('user@test.com', 'password');

    // Browse products
    await homePage.navigateToProducts();

    // Add to cart
    await productPage.addToCart('Product A');

    // Checkout
    await cartPage.proceedToCheckout();
    await checkoutPage.fillShippingInfo(shippingData);
    await checkoutPage.fillPaymentInfo(paymentData);

    // Confirm
    await checkoutPage.placeOrder();

    // Verify
    expect(await confirmationPage.getOrderNumber()).toMatch(/ORD-\d+/);
  });
});
```

## Phase 7: Test Quality Checklist

- [ ] **Clear test names**: Describes what's being tested
- [ ] **One assertion per test**: Tests one thing
- [ ] **Independent tests**: No dependencies on other tests
- [ ] **Fast execution**: Unit tests <10ms, integration <100ms
- [ ] **Deterministic**: Same input = same result, always
- [ ] **Good coverage**: >80% code coverage
- [ ] **Edge cases covered**: Boundaries, nulls, errors
- [ ] **Mocks used properly**: External dependencies isolated
- [ ] **Readable**: Easy to understand what's being tested
- [ ] **Maintainable**: Easy to update when code changes

## Phase 8: Test Data Management

### Test Fixtures

```javascript
// fixtures/users.js
export const validUser = {
  name: 'Test User',
  email: 'test@example.com',
  age: 25
};

export const invalidUsers = [
  { name: '', email: 'test@example.com' },
  { name: 'Test', email: 'invalid-email' },
  { name: 'Test', email: 'test@example.com', age: -1 }
];
```

### Factory Pattern

```python
class UserFactory:
    @staticmethod
    def create(**kwargs):
        defaults = {
            'name': 'Test User',
            'email': 'test@example.com',
            'age': 25
        }
        return User(**{**defaults, **kwargs})

# Usage
user = UserFactory.create(name='Alice')
```

## Common Testing Patterns

### Parameterized Tests

```python
@pytest.mark.parametrize("age,expected", [
    (0, False),
    (17, False),
    (18, True),
    (65, True),
    (120, True)
])
def test_is_adult(age, expected):
    assert is_adult(age) == expected
```

### Setup and Teardown

```javascript
describe('Database Tests', () => {
  beforeEach(() => {
    // Run before each test
    database.clear();
  });

  afterEach(() => {
    // Run after each test
    database.close();
  });
});
```

## Anti-Patterns to Avoid

- ❌ Testing implementation details
- ❌ Brittle tests that break with minor changes
- ❌ Tests that depend on execution order
- ❌ Tests that share state
- ❌ Slow tests in the unit test suite
- ❌ Too many mocks (testing mocks, not code)
- ❌ No assertions (tests that don't verify anything)

---

**Next Step**: Run tests and check coverage with `/tester coverage`!

**Remember**: Good tests are your safety net. Write them well, and you can refactor with confidence.
