---
description: Incrementally adopt TypeScript strict mode with guided migration
---

Enable TypeScript strict mode incrementally with automated fixes and guidance:

1. **Analyze Current State**
   - Check current tsconfig.json strict settings
   - Run type checker to count existing errors
   - Identify which strict flags are disabled
   - Estimate migration effort for each flag

2. **Propose Migration Plan**
   - Present current strict mode status
   - Recommend order of strict flag adoption:
     1. noImplicitAny
     2. strictNullChecks
     3. strictFunctionTypes
     4. strictBindCallApply
     5. strictPropertyInitialization
     6. noImplicitThis
     7. alwaysStrict (usually no impact)
   - Show estimated file count affected by each flag

3. **Enable Next Strict Flag**
   - Enable the next recommended strict flag in tsconfig.json
   - Run type checker to identify errors
   - Group errors by file and error type
   - Show summary of errors to fix

4. **Provide Automated Fixes**
   - Offer to fix common patterns automatically:
     - Add explicit types for implicit any
     - Add null checks with optional chaining
     - Initialize class properties
     - Add type guards for narrowing
   - Show diffs before applying fixes

5. **Guide Manual Fixes**
   - For errors requiring human judgment:
     - Explain the error in plain English
     - Show the problematic code with context
     - Suggest multiple fix approaches
     - Provide code examples

6. **Iterate Until Strict**
   - After fixing current flag's errors, verify with tsc
   - Move to next strict flag
   - Track progress toward full strict mode
   - Celebrate when strict: true is achieved!

7. **Create Migration PR**
   - Commit changes with clear message
   - Generate PR description with migration summary
   - List all strict flags now enabled
   - Document any remaining TODOs

Use this command repeatedly to incrementally adopt strict mode without overwhelming the codebase with errors.
