# Workflow: Debug Issue

## Developer Mode - Debugging Guide

This workflow helps you systematically track down and fix bugs.

## Phase 1: Reproduce

1. **Understand the Issue**
   - What is the expected behavior?
   - What is the actual behavior?
   - When did this start happening?
   - Can you reproduce it consistently?

2. **Gather Information**
   - Error messages and stack traces
   - Log output
   - Environment details (OS, versions, etc.)
   - Steps to reproduce
   - Related code changes (git log, PRs)

3. **Create Minimal Reproduction**
   - Simplify to smallest case that shows the bug
   - Eliminate unnecessary variables
   - Document the exact steps

## Phase 2: Isolate

1. **Binary Search Approach**
   - Is the bug in the frontend or backend?
   - Which module is responsible?
   - Which function is failing?
   - Which line causes the issue?

2. **Add Logging**
   ```
   - Log inputs at function entry
   - Log intermediate state
   - Log outputs before return
   - Log error conditions
   ```

3. **Check Assumptions**
   - Are inputs what you expect?
   - Is state initialized correctly?
   - Are dependencies loaded?
   - Are environment variables set?

## Phase 3: Hypothesize

1. **Form Theories**
   - What could cause this behavior?
   - List 3-5 possible root causes
   - Rank by likelihood

2. **Common Bug Categories**
   - **Logic errors**: Wrong algorithm, off-by-one, incorrect condition
   - **State issues**: Race condition, stale data, uninitialized
   - **Type errors**: Wrong type, null/undefined, type coercion
   - **Integration issues**: API changed, dependency version, config
   - **Environment issues**: Missing env var, permissions, network

## Phase 4: Test Hypotheses

1. **Experiment**
   - Test one hypothesis at a time
   - Make small, controlled changes
   - Observe the results
   - Document what you tried

2. **Debugging Techniques**
   - **Print debugging**: Add console.log/print statements
   - **Debugger**: Set breakpoints, step through code
   - **Rubber duck**: Explain code line-by-line
   - **Git bisect**: Find which commit introduced the bug
   - **Comparison**: Compare working vs broken states

3. **Common Pitfalls**
   - Null/undefined values
   - Off-by-one errors
   - Async timing issues
   - Type coercion surprises
   - Mutation of shared state
   - Incorrect scope/closure

## Phase 5: Fix

1. **Implement Fix**
   - Make minimal change to fix the root cause
   - Don't fix symptoms, fix the disease
   - Consider edge cases

2. **Validate Fix**
   - [ ] Original issue is resolved
   - [ ] No new issues introduced
   - [ ] All tests pass
   - [ ] Manual testing confirms fix

3. **Prevent Regression**
   - Add test case for this bug
   - Consider related scenarios
   - Update validation logic if needed

## Phase 6: Document

1. **Code Comments**
   - If the fix is non-obvious, explain why
   - Document any workarounds
   - Note related issues

2. **Commit Message**
   ```
   Fix: [Brief description]

   - What was broken
   - Why it was broken
   - How the fix works
   - Issue reference if applicable
   ```

3. **Post-Mortem** (for serious bugs)
   - What happened?
   - Why did it happen?
   - How was it fixed?
   - How can we prevent similar issues?

## Debugging Checklist

- [ ] Can you reproduce the bug consistently?
- [ ] Do you understand the expected behavior?
- [ ] Have you isolated the failing component?
- [ ] Have you formed and tested hypotheses?
- [ ] Does the fix address the root cause?
- [ ] Have you added tests to prevent regression?
- [ ] Have you checked for similar issues elsewhere?

## When You're Stuck

1. **Take a break** - Fresh eyes help
2. **Ask for help** - Explain the problem to someone
3. **Simplify** - Remove complexity until it works
4. **Search** - Others may have hit this issue
5. **Read docs** - Verify your assumptions
6. **Check recent changes** - Use git blame, git bisect

## Tools Reference

- **Console/Print**: Quick state inspection
- **Debugger**: Step-through execution
- **Git bisect**: Find breaking commit
- **Profiler**: Performance issues
- **Network inspector**: API/network problems
- **Memory profiler**: Memory leaks

---

**Remember**: Every bug is an opportunity to improve the code and add better tests. Fix it right, not fast.
