---
description: Prepare TypeScript library for npm publishing with proper declarations and dual package support
---

Prepare TypeScript library for npm publication:

1. **Validate Library Setup**

   Check if this is a publishable library:
   - Is there a package.json?
   - Is this intended for npm publication?
   - What type of library: React, Vue, utility, Node?
   - Target environments: Browser, Node, both?

2. **Configure package.json**

   **Essential Fields:**
   ```json
   {
     "name": "@scope/package-name",
     "version": "1.0.0",
     "description": "Library description",
     "author": "Name <email>",
     "license": "MIT",
     "repository": {
       "type": "git",
       "url": "https://github.com/user/repo.git"
     },
     "keywords": ["typescript", "library"],

     "type": "module",
     "main": "./dist/index.cjs",
     "module": "./dist/index.js",
     "types": "./dist/index.d.ts",

     "exports": {
       ".": {
         "types": "./dist/index.d.ts",
         "import": "./dist/index.js",
         "require": "./dist/index.cjs"
       }
     },

     "files": [
       "dist",
       "README.md",
       "LICENSE"
     ],

     "sideEffects": false,

     "engines": {
       "node": ">=18"
     }
   }
   ```

   Verify and fix any missing or incorrect fields.

3. **Set Up Build Configuration**

   **Recommended: tsup (Simple & Fast)**
   ```typescript
   // tsup.config.ts
   import { defineConfig } from 'tsup';

   export default defineConfig({
     entry: ['src/index.ts'],
     format: ['esm', 'cjs'],
     dts: true,
     splitting: false,
     sourcemap: true,
     clean: true,
     treeshake: true,
     external: [], // Add peer dependencies
   });
   ```

   Or configure **tsc** for dual package:
   ```json
   // tsconfig.build.json
   {
     "extends": "./tsconfig.json",
     "compilerOptions": {
       "declaration": true,
       "declarationMap": true,
       "sourceMap": true,
       "removeComments": false
     },
     "exclude": ["**/*.test.ts", "**/*.spec.ts"]
   }
   ```

4. **Generate Type Declarations**

   Ensure high-quality .d.ts files:
   - Enable `declaration: true`
   - Enable `declarationMap: true` for IDE navigation
   - Keep JSDoc comments (`removeComments: false`)
   - Export all public types explicitly
   - Bundle declarations if multiple files

5. **Configure Dual Package (ESM + CJS)**

   Support both module systems:
   ```json
   "exports": {
     ".": {
       "types": "./dist/index.d.ts",
       "import": "./dist/index.js",
       "require": "./dist/index.cjs"
     },
     "./utils": {
       "types": "./dist/utils.d.ts",
       "import": "./dist/utils.js",
       "require": "./dist/utils.cjs"
     }
   }
   ```

6. **Verify Public API**

   **Check src/index.ts exports:**
   - All public APIs exported
   - Types exported separately
   - No internal implementation leaked
   - Clear module boundaries

   ```typescript
   // Good exports
   export type { User, CreateUserInput } from './types';
   export { createUser, updateUser } from './api';
   export { default as UserService } from './UserService';
   ```

7. **Add JSDoc Documentation**

   Document public APIs:
   ```typescript
   /**
    * Creates a new user with the provided details.
    *
    * @param input - The user details
    * @returns A promise resolving to the created user
    * @throws {ValidationError} If input is invalid
    *
    * @example
    * ```typescript
    * const user = await createUser({
    *   name: 'Alice',
    *   email: 'alice@example.com'
    * });
    * ```
    */
   export async function createUser(
     input: CreateUserInput
   ): Promise<User>;
   ```

8. **Configure Files to Publish**

   **package.json files field:**
   ```json
   {
     "files": [
       "dist",
       "README.md",
       "LICENSE",
       "CHANGELOG.md"
     ]
   }
   ```

   Or create `.npmignore`:
   ```
   src/
   tests/
   *.test.ts
   *.spec.ts
   tsconfig.json
   .eslintrc
   ```

9. **Set Up Pre-Publish Scripts**

   ```json
   {
     "scripts": {
       "build": "tsup",
       "type-check": "tsc --noEmit",
       "test": "vitest run",
       "prepublishOnly": "npm run build && npm test"
     }
   }
   ```

   The `prepublishOnly` script runs automatically before `npm publish`.

10. **Test Package Locally**

    **Method 1: npm pack**
    ```bash
    npm pack
    # Creates package-name-1.0.0.tgz

    # Test in another project
    cd ../test-project
    npm install ../your-library/package-name-1.0.0.tgz
    ```

    **Method 2: npm link**
    ```bash
    # In library directory
    npm link

    # In test project
    npm link package-name
    ```

    **Test both ESM and CJS:**
    - Create ESM test project (`"type": "module"`)
    - Create CJS test project (`"type": "commonjs"`)
    - Verify types work in both
    - Check tree-shaking works

11. **Validate Package Structure**

    Run checks:
    ```bash
    # Check what will be published
    npm publish --dry-run

    # Validate package.json
    npm pkg validate

    # Check for missing peer deps
    npm ls

    # Analyze bundle size
    npm install -g bundlephobia
    npx bundlephobia ./dist
    ```

12. **Quality Checklist**

    Before publishing:
    - [ ] Tests passing
    - [ ] Type checking passing
    - [ ] README with usage examples
    - [ ] LICENSE file included
    - [ ] CHANGELOG.md updated
    - [ ] Version bumped appropriately
    - [ ] Build artifacts generated
    - [ ] Types validated in both ESM and CJS
    - [ ] No sensitive files in package
    - [ ] Dependencies vs devDependencies correct
    - [ ] Peer dependencies documented

13. **Create Release Documentation**

    **README.md sections:**
    - Installation instructions
    - Quick start example
    - API documentation
    - TypeScript usage examples
    - Troubleshooting
    - Contributing guidelines

    **CHANGELOG.md entry:**
    ```markdown
    ## [1.0.0] - 2025-01-15

    ### Added
    - Initial release
    - Full TypeScript support
    - ESM and CJS builds

    ### Fixed
    - Type issues with generics
    ```

14. **Publish to npm**

    **First-time setup:**
    ```bash
    npm login
    ```

    **Publish:**
    ```bash
    # Dry run first
    npm publish --dry-run

    # Publish (scoped packages need --access public)
    npm publish --access public

    # Tag specific version
    npm publish --tag beta
    ```

    **Version management:**
    ```bash
    # Bump version
    npm version patch  # 1.0.0 → 1.0.1
    npm version minor  # 1.0.0 → 1.1.0
    npm version major  # 1.0.0 → 2.0.0

    # Publish and push tags
    npm publish && git push --follow-tags
    ```

15. **Post-Publish Verification**

    - Check npm package page
    - Verify types on [TypeScript Playground](https://www.typescriptlang.org/play)
    - Test installation: `npx your-package`
    - Check bundle size on [Bundlephobia](https://bundlephobia.com/)
    - Monitor for issues

16. **Generate Publishing Report**

    Provide summary:
    ```markdown
    ## Package Ready for Publishing

    📦 Package: @scope/package-name
    📌 Version: 1.0.0
    📝 Description: A well-typed TypeScript library

    ✅ Checklist Complete:
    - Dual package (ESM + CJS) configured
    - Type declarations generated
    - Tests passing (45/45)
    - Documentation complete
    - Local testing successful

    📊 Package Stats:
    - Size: 12.4 KB (minified)
    - Size: 3.8 KB (gzipped)
    - Exports: 8 functions, 12 types

    🚀 Ready to publish!

    Next steps:
    1. npm publish --dry-run
    2. npm publish --access public
    3. git push --follow-tags
    ```

Examples:
- `/ts-package` - Full package preparation
- `/ts-package --check` - Validate without building
- `/ts-package --test-local` - Test with npm pack
- `/ts-package --publish` - Build and guide through publishing

The command ensures your library is production-ready with excellent TypeScript support and follows npm best practices.
