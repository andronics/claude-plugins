---
description: Run tests with auto-detected framework (Jest, Vitest, Playwright, Cypress)
argument-hint: [test-pattern]
---

Run TypeScript tests with automatic framework detection and intelligent filtering:

1. **Detect Test Framework**
   - Check package.json for test dependencies
   - Look for config files: vitest.config.ts, jest.config.ts, playwright.config.ts
   - Identify: Vitest, Jest, Playwright, Cypress, or multiple frameworks
   - Determine if this is unit, integration, or E2E test request

2. **Determine Test Scope**
   - If $ARGUMENTS provided, use as test pattern/filter
   - If no arguments, detect from context:
     - Recent file changes (git status)
     - Files mentioned in conversation
     - All tests (default)
   - Determine test type: unit, integration, or e2e

3. **Run Appropriate Tests**
   - **Vitest**: `npx vitest run $ARGUMENTS`
   - **Jest**: `npx jest $ARGUMENTS`
   - **Playwright**: `npx playwright test $ARGUMENTS`
   - **Cypress**: `npx cypress run --spec $ARGUMENTS`
   - Use watch mode if explicitly requested
   - Generate coverage if --coverage flag detected

4. **Analyze Results**
   - Parse test output for failures
   - Count: passed, failed, skipped tests
   - Show code coverage summary if available
   - Identify flaky tests (if using Playwright)

5. **Handle Failures**
   - For each failing test:
     - Show test name and error message
     - Display code snippet where failure occurred
     - Show expected vs actual values
     - Suggest potential fixes based on error type

6. **Type-Related Test Failures**
   - Identify test failures caused by type issues
   - Suggest fixing type definitions vs test assertions
   - Check for type assertion issues in test code

7. **Performance Analysis**
   - Show slowest tests if runtime > 1s
   - Suggest optimizations for slow tests
   - Recommend parallelization if appropriate

8. **Next Steps**
   - If all tests pass: celebrate and show coverage
   - If tests fail: offer to fix failing tests
   - Suggest adding tests for untested code
   - Recommend running type-check separately if not done

Examples:
- `/ts-test` - Run all tests
- `/ts-test user` - Run tests matching "user"
- `/ts-test --watch` - Run in watch mode
- `/ts-test --coverage` - Generate coverage report
