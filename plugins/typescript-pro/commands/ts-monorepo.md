---
description: Monorepo-specific TypeScript operations: setup, project references, build orchestration, and workspace management
argument-hint: [command]
---

Manage TypeScript monorepo operations:

1. **Detect Monorepo Setup**

   Check for monorepo configuration:
   - **pnpm**: pnpm-workspace.yaml
   - **npm**: package.json workspaces
   - **Yarn**: yarn workspaces in package.json
   - **Nx**: nx.json
   - **Turborepo**: turbo.json
   - **Lerna**: lerna.json

2. **Command Router**

   Based on $ARGUMENTS:
   - `init` - Initialize TypeScript monorepo
   - `references` - Set up project references
   - `build` - Build all packages in dependency order
   - `test` - Run tests across workspace
   - `clean` - Clean all build artifacts
   - `deps` - Analyze dependencies between packages
   - `add` - Add new package to monorepo
   - (no args) - Show monorepo status

## Command: init

Initialize TypeScript monorepo from scratch:

**1. Choose Package Manager**
- Recommend pnpm for best TypeScript support
- Support npm workspaces, Yarn, or pnpm

**2. Create Workspace Structure**
```
monorepo/
├── packages/
│   ├── core/           # Shared utilities
│   ├── ui/             # UI components
│   └── app/            # Main application
├── package.json        # Root package
├── pnpm-workspace.yaml # Workspace config
├── turbo.json          # Build orchestration
└── tsconfig.base.json  # Shared TS config
```

**3. Configure Root Package**
```json
{
  "name": "monorepo-root",
  "private": true,
  "workspaces": ["packages/*"],
  "scripts": {
    "build": "turbo run build",
    "test": "turbo run test",
    "type-check": "turbo run type-check",
    "clean": "turbo run clean"
  },
  "devDependencies": {
    "typescript": "^5.5.0",
    "turbo": "^2.0.0"
  }
}
```

**4. Create Workspace Config**
```yaml
# pnpm-workspace.yaml
packages:
  - 'packages/*'
```

**5. Set Up Base TypeScript Config**
```json
// tsconfig.base.json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020"],
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "composite": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "incremental": true
  }
}
```

**6. Configure Turborepo**
```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**"]
    },
    "test": {
      "dependsOn": ["build"]
    },
    "type-check": {
      "dependsOn": ["^build"]
    },
    "clean": {
      "cache": false
    }
  }
}
```

## Command: references

Set up TypeScript project references:

**1. Analyze Package Dependencies**
- Parse package.json in each workspace
- Build dependency graph
- Determine build order

**2. Create Package tsconfig.json**
```json
// packages/core/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src",
    "composite": true
  },
  "include": ["src/**/*"],
  "exclude": ["dist", "node_modules", "**/*.test.ts"]
}
```

**3. Set Up Project References**
```json
// packages/app/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "references": [
    { "path": "../core" },
    { "path": "../ui" }
  ],
  "include": ["src/**/*"]
}
```

**4. Create Root Solution Config**
```json
// tsconfig.json (root)
{
  "files": [],
  "references": [
    { "path": "./packages/core" },
    { "path": "./packages/ui" },
    { "path": "./packages/app" }
  ]
}
```

**5. Verify References**
```bash
# Build solution
npx tsc --build

# Clean solution
npx tsc --build --clean

# Watch mode
npx tsc --build --watch
```

## Command: build

Build entire monorepo:

**1. Validate Setup**
- Check for project references
- Verify dependencies are installed
- Check for circular dependencies

**2. Build in Dependency Order**
```bash
# With Turborepo (parallel builds)
npx turbo run build

# With TypeScript project references
npx tsc --build

# Individual packages
pnpm --filter @repo/core build
```

**3. Show Build Progress**
- Track which packages are building
- Show parallel build count
- Display build times per package
- Report total build time

**4. Handle Build Failures**
- Identify which package failed
- Show type errors in context
- Suggest fixes
- Offer to rebuild specific package

## Command: test

Run tests across workspace:

**1. Detect Test Configuration**
- Find test framework in each package
- Support different frameworks per package

**2. Run Tests**
```bash
# All packages
npx turbo run test

# Specific package
pnpm --filter @repo/core test

# Affected packages only
npx turbo run test --filter=...[origin/main]
```

**3. Aggregate Results**
- Total tests passed/failed across all packages
- Show failures grouped by package
- Generate combined coverage report

## Command: clean

Clean build artifacts:

```bash
# Clean all packages
npx turbo run clean

# Or remove all dist folders
find packages -name "dist" -type d -exec rm -rf {} +
find packages -name ".tsbuildinfo" -exec rm {} +
```

## Command: deps

Analyze package dependencies:

**1. Build Dependency Graph**
- Parse package.json dependencies
- Map internal package references
- Detect external dependencies

**2. Visualize Dependencies**
```
@repo/app
├── @repo/ui
│   └── @repo/core
└── @repo/core

External Dependencies:
- react (app, ui)
- typescript (all)
- vitest (core, ui)
```

**3. Detect Issues**
- Circular dependencies
- Version mismatches
- Unused dependencies
- Missing peer dependencies

**4. Suggest Optimizations**
- Hoist common dependencies
- Deduplicate packages
- Update outdated packages

## Command: add

Add new package to monorepo:

**1. Create Package Structure**
```bash
# Create directory
mkdir -p packages/new-package/src

# Initialize package.json
cat > packages/new-package/package.json <<EOF
{
  "name": "@repo/new-package",
  "version": "1.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "test": "vitest"
  }
}
EOF
```

**2. Create tsconfig.json**
```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src",
    "composite": true
  },
  "include": ["src/**/*"]
}
```

**3. Create Entry Point**
```typescript
// packages/new-package/src/index.ts
export function hello() {
  return 'Hello from new-package';
}
```

**4. Update Root References**
- Add to root tsconfig.json references
- Update Turborepo pipeline if needed

**5. Install Dependencies**
```bash
pnpm install
```

## Default: Status

Show monorepo status:

**1. Workspace Overview**
```
Monorepo: my-app
Package Manager: pnpm
Build Tool: Turborepo

Packages (5):
├── @repo/core (library)
├── @repo/ui (library)
├── @repo/api (service)
├── @repo/web (app)
└── @repo/mobile (app)
```

**2. TypeScript Configuration**
- Project references: Enabled ✓
- Incremental builds: Enabled ✓
- Shared config: tsconfig.base.json

**3. Build Health**
- Last build: Success (32.4s)
- Type errors: 0
- Test coverage: 87%

**4. Dependencies**
- Total dependencies: 234
- Duplicates: 3
- Outdated: 12

## Best Practices

**1. Package Naming**
- Use scoped names: `@repo/package-name`
- Consistent naming convention
- Descriptive names

**2. Dependency Management**
- Use workspace protocol: `"@repo/core": "workspace:*"`
- Pin external versions in root
- Regular dependency updates

**3. Build Configuration**
- Enable composite for all packages
- Use project references for type safety
- Configure Turborepo for caching

**4. Testing Strategy**
- Unit tests in each package
- Integration tests in app packages
- E2E tests at root level

**5. Version Management**
- Independent versioning for libraries
- Changesets for release management
- Semantic versioning

Examples:
- `/ts-monorepo` - Show monorepo status
- `/ts-monorepo init` - Initialize monorepo
- `/ts-monorepo references` - Set up project references
- `/ts-monorepo build` - Build all packages
- `/ts-monorepo test --filter=core` - Test specific package
- `/ts-monorepo add new-pkg` - Add new package
- `/ts-monorepo deps` - Analyze dependencies

The command provides comprehensive monorepo management with TypeScript-specific optimizations.
