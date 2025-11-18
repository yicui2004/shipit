# ShipIt Usage Guide

Learn how to use ShipIt's developer and tester personalities effectively.

## Basic Usage

### Activating Personalities

#### Developer Mode
```bash
/coder
```

Activates developer personality with focus on:
- Writing clean, maintainable code
- Implementing features
- Refactoring code
- Debugging issues

#### Tester Mode
```bash
/tester
```

Activates tester personality with focus on:
- Creating test plans
- Writing automated tests
- Analyzing coverage
- Ensuring quality

### Switching Between Modes

You can switch between personalities at any time:

```bash
# Start in developer mode
/coder
# ... work on implementation ...

# Switch to tester mode
/tester
# ... write tests for the implementation ...

# Switch back to developer mode
/coder
# ... refactor based on test insights ...
```

## Workflows

Each personality comes with guided workflows for common tasks.

### Developer Workflows

#### 1. Implement Feature

Use this when building new functionality:

```bash
/coder
# Then: "I need to implement user authentication"
```

The workflow guides you through:
1. Understanding requirements
2. Designing architecture
3. Implementing code
4. Quality checks
5. Integration

**Reference**: `workflows/developer/implement-feature.md`

#### 2. Refactor Code

Use this when improving existing code:

```bash
/coder
# Then: "I want to refactor the payment processing module"
```

The workflow guides you through:
1. Ensuring test coverage exists
2. Identifying code smells
3. Planning refactoring approach
4. Making incremental changes
5. Validating improvements

**Reference**: `workflows/developer/refactor-code.md`

#### 3. Debug Issue

Use this when fixing bugs:

```bash
/coder
# Then: "Users are getting 500 errors on checkout"
```

The workflow guides you through:
1. Reproducing the issue
2. Isolating the problem
3. Forming hypotheses
4. Testing solutions
5. Preventing regression

**Reference**: `workflows/developer/debug-issue.md`

### Tester Workflows

#### 1. Create Test Plan

Use this when designing test strategy:

```bash
/tester
# Then: "I need a test plan for the new search feature"
```

The workflow guides you through:
1. Understanding the feature
2. Identifying test scenarios
3. Designing test strategy
4. Documenting test plan
5. Prioritizing tests

**Reference**: `workflows/tester/create-test-plan.md`

#### 2. Write Tests

Use this when implementing automated tests:

```bash
/tester
# Then: "I need to write tests for the user service"
```

The workflow guides you through:
1. Setting up test environment
2. Writing unit tests
3. Writing integration tests
4. Using mocks effectively
5. Ensuring test quality

**Reference**: `workflows/tester/write-tests.md`

#### 3. Review Coverage

Use this when analyzing test coverage:

```bash
/tester
# Then: "Analyze our current test coverage"
```

The workflow guides you through:
1. Generating coverage reports
2. Understanding metrics
3. Identifying gaps
4. Improving coverage
5. Monitoring trends

**Reference**: `workflows/tester/review-coverage.md`

## Complete Development Cycle

Here's how to use ShipIt for a complete feature development cycle:

### Step 1: Plan (Developer Mode)

```bash
/coder
```

"I need to implement a password reset feature"

The developer personality will help you:
- Clarify requirements
- Design the solution
- Plan the implementation

### Step 2: Implement (Developer Mode)

Continue in developer mode to:
- Write the code
- Follow best practices
- Handle edge cases
- Document the code

### Step 3: Test Planning (Tester Mode)

```bash
/tester
```

"Create a test plan for the password reset feature"

The tester personality will help you:
- Design test scenarios
- Identify edge cases
- Plan test coverage

### Step 4: Write Tests (Tester Mode)

Continue in tester mode to:
- Write unit tests
- Write integration tests
- Test error cases
- Verify edge cases

### Step 5: Verify Coverage (Tester Mode)

```bash
/tester
```

"Analyze test coverage for password reset"

The tester personality will:
- Check coverage metrics
- Identify gaps
- Suggest improvements

### Step 6: Refine (Developer Mode)

```bash
/coder
```

"Refactor password reset based on test insights"

Back in developer mode:
- Improve code based on test findings
- Fix any issues discovered
- Optimize implementation

## Best Practices

### 1. Use the Right Personality for the Task

- **Building features?** → `/coder`
- **Writing tests?** → `/tester`
- **Fixing bugs?** → `/coder`
- **Analyzing coverage?** → `/tester`

### 2. Switch Personalities Often

Don't stay in one mode too long:

```bash
# ✅ Good: Switch between modes
/coder (implement feature)
/tester (write tests)
/coder (refactor based on tests)

# ❌ Bad: Stay in one mode
/coder (implement everything without testing)
```

### 3. Reference Workflows

Each personality has detailed workflow guides. Use them!

```bash
/coder
# Say: "Show me the feature implementation workflow"

/tester
# Say: "Show me the test writing workflow"
```

### 4. Customize to Your Needs

Edit personality files to match your:
- Coding standards
- Testing approach
- Team conventions
- Tech stack

## Advanced Usage

### Custom Workflows

Create custom workflows for your team:

```bash
# Add custom developer workflow
nano workflows/developer/deploy-feature.md

# Add custom tester workflow
nano workflows/tester/security-testing.md
```

Reference them in your sessions:
```bash
/coder
# "Follow the deploy-feature workflow"
```

### Personality Customization

Tailor personalities to your stack:

```markdown
# In personalities/developer.md

## Your Tech Stack
- Language: TypeScript
- Framework: React + Next.js
- Database: PostgreSQL
- API: GraphQL

## Your Conventions
- Use functional components
- Prefer hooks over classes
- Write tests with Jest and React Testing Library
```

### Team Integration

Set up ShipIt for your team:

1. **Create shared configuration:**
   ```bash
   # In your team repo
   .claude/
     commands/
       coder.md
       tester.md
   personalities/
     developer.md
     tester.md
   workflows/
     developer/
     tester/
   ```

2. **Document team conventions:**
   - Add team-specific coding standards
   - Include testing requirements
   - Reference internal tools

3. **Share workflows:**
   - Create workflows for common team tasks
   - Document deployment procedures
   - Add troubleshooting guides

## Tips & Tricks

### Tip 1: Use Workflows as Checklists

Workflows include checklists - use them!

```markdown
## Best Practices Checklist
- [ ] Meaningful variable/function names
- [ ] Functions do one thing well
- [ ] Proper error handling
- [ ] Input validation
```

### Tip 2: Combine with Git

```bash
# Feature branch workflow
/coder
"Create feature branch and implement user profile"

# Testing workflow
/tester
"Write tests for user profile feature"

# Review workflow
/coder
"Review code and prepare for PR"
```

### Tip 3: Ask for Specific Help

Be specific about what you need:

```bash
/coder
"Debug the authentication issue - users can't log in"

/tester
"Write unit tests for the calculateDiscount function"
```

### Tip 4: Reference Previous Work

Both personalities maintain context:

```bash
/coder
"Implement the shopping cart"
# ... implementation happens ...

/tester
"Write tests for the shopping cart we just built"
# Tester has context from developer work
```

## Examples

### Example 1: New Feature

```
User: /coder
User: I need to add a "favorites" feature to save items

Developer: Let me help you implement the favorites feature...
[Guides through implementation]

User: /tester
User: Create tests for the favorites feature

Tester: I'll create a comprehensive test plan...
[Guides through test creation]
```

### Example 2: Bug Fix

```
User: /coder
User: Users report that search is broken for special characters

Developer: Let me help debug this systematically...
[Guides through debugging workflow]

User: /tester
User: Add tests to prevent this bug from happening again

Tester: Let me create regression tests...
[Guides through test implementation]
```

### Example 3: Refactoring

```
User: /tester
User: Check coverage on the payment module

Tester: Analyzing coverage...
[Identifies low coverage areas]

User: /coder
User: Refactor payment module to improve testability

Developer: Let me guide you through refactoring...
[Guides through refactoring]

User: /tester
User: Now write comprehensive tests for the refactored code

Tester: Let's ensure full coverage...
[Guides through test writing]
```

## FAQ

**Q: Can I use both personalities at once?**
A: No, activate one at a time. Switch between them as needed.

**Q: Do I need both .claude and .gemini directories?**
A: Only if you use both tools. Install only what you need.

**Q: Can I modify the personalities?**
A: Yes! Edit `personalities/*.md` to customize behavior.

**Q: How do I add new workflows?**
A: Create markdown files in `workflows/developer/` or `workflows/tester/`

**Q: Will this work with other AI assistants?**
A: Currently designed for Claude Code and Gemini CLI. May work with others that support similar command structures.

## Next Steps

- Explore workflow guides in `workflows/`
- Customize personalities in `personalities/`
- Try a complete feature cycle
- Share with your team

---

**Build it. Test it. Ship it.** 🚀
