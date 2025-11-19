# Workflow: Brainstorm & Document

## Architect Mode - Problem Exploration & Requirements

This workflow guides you through understanding the problem and creating a Product Requirements Document (PRD).

## Phase 1: Understand the Problem

### Questions to Answer
1. **What problem are we solving?**
   - Who experiences this problem?
   - How painful is it?
   - What's the current workaround?

2. **Who are the users?**
   - Primary users
   - Secondary users
   - Stakeholders

3. **What are the constraints?**
   - Time constraints
   - Resource constraints
   - Technical constraints
   - Business constraints

4. **What similar solutions exist?**
   - Competitors
   - Open source alternatives
   - Internal precedents

## Phase 2: Explore the Solution Space

### Brainstorming Checklist
- [ ] List 3-5 different approaches
- [ ] Identify pros and cons of each
- [ ] Consider technical feasibility
- [ ] Estimate complexity
- [ ] Evaluate maintenance burden
- [ ] Consider scalability
- [ ] Think about edge cases

### Approach Comparison Template
```
Approach 1: [Name]
Pros:
-
-
Cons:
-
-
Complexity: Low/Medium/High
Maintenance: Low/Medium/High
Scalability: Low/Medium/High

Approach 2: [Name]
...
```

## Phase 3: Define Success

### Success Criteria
- **Functional Requirements**: What must it do?
- **Non-Functional Requirements**: Performance, security, usability
- **Acceptance Criteria**: How do we know it's done?
- **Success Metrics**: How do we measure success?

### Template
```
Feature: [Name]

Success Criteria:
- [ ] Criterion 1 (measurable)
- [ ] Criterion 2 (measurable)
- [ ] Criterion 3 (measurable)

Success Metrics:
- Metric 1: [target value]
- Metric 2: [target value]
```

## Phase 4: Document Requirements (PRD)

### PRD Structure

```markdown
# Product Requirements Document: [Feature Name]

## 1. Problem Statement
[Clear description of the problem]

### 1.1 User Pain Points
- Pain point 1
- Pain point 2

### 1.2 Current Situation
[How users currently handle this]

## 2. Proposed Solution
[High-level description of the solution]

### 2.1 User Stories
As a [user type], I want to [action] so that [benefit]

- Story 1
- Story 2
- Story 3

## 3. Functional Requirements

### 3.1 Must Have
- REQ-1: [Requirement]
- REQ-2: [Requirement]

### 3.2 Should Have
- REQ-3: [Requirement]

### 3.3 Nice to Have
- REQ-4: [Requirement]

## 4. Non-Functional Requirements
- Performance: [specific targets]
- Security: [requirements]
- Usability: [requirements]
- Accessibility: [requirements]

## 5. Acceptance Criteria
- [ ] AC-1: [Specific, testable criterion]
- [ ] AC-2: [Specific, testable criterion]
- [ ] AC-3: [Specific, testable criterion]

## 6. Out of Scope
[Explicitly state what's NOT included]
- Item 1
- Item 2

## 7. Assumptions
- Assumption 1
- Assumption 2

## 8. Dependencies
- Dependency 1
- Dependency 2

## 9. Risks
- Risk 1: [description] - Mitigation: [strategy]
- Risk 2: [description] - Mitigation: [strategy]

## 10. Success Metrics
- Metric 1: [target]
- Metric 2: [target]
```

## Phase 5: Validate & Review

### Review Checklist
- [ ] Problem is clearly stated
- [ ] User stories are complete
- [ ] Requirements are specific and measurable
- [ ] Acceptance criteria are testable
- [ ] Out of scope is explicit
- [ ] Assumptions are documented
- [ ] Dependencies are identified
- [ ] Risks are assessed
- [ ] Success metrics are defined
- [ ] No ambiguous language

### Common Pitfalls to Avoid
❌ "Handle errors appropriately"
✅ "Return 400 for invalid input, log error with request ID"

❌ "Make it fast"
✅ "Response time <200ms at p95 for 1000 concurrent requests"

❌ "User-friendly interface"
✅ "All actions completable in ≤3 clicks, keyboard shortcuts for power users"

## Handoff to Next Phase

When PRD is complete:
1. Get stakeholder review and approval
2. Move to **Plan & Specify** workflow
3. Begin technical design and architecture

---

**Remember**: Time invested in understanding the problem deeply saves 10x the time in implementation.
