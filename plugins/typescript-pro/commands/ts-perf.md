---
description: Analyze and optimize TypeScript type-checking performance and build speed
---

Analyze TypeScript performance and provide optimization recommendations:

1. **Performance Measurement**

   **Type-Checking Performance:**
   ```bash
   # Measure baseline
   time npx tsc --noEmit

   # Extended diagnostics
   npx tsc --extendedDiagnostics

   # Generate trace for analysis
   npx tsc --generateTrace trace-$(date +%s)
   ```

   Capture metrics:
   - Total type-checking time
   - Files processed count
   - Types instantiated count
   - I/O time vs computation time
   - Memory usage

2. **Analyze Trace File**

   - Generate trace: `npx tsc --generateTrace trace`
   - Parse trace/*.json files
   - Identify slowest operations:
     - Slow type checks (which types are expensive)
     - Slow files (which files take longest)
     - Type instantiations (which types are instantiated most)
     - Type checking hotspots

   Provide instructions:
   ```
   Upload trace to https://ui.perfetto.dev/ for visual analysis
   Look for:
   - Red bars (expensive operations)
   - Long chains (deep type recursion)
   - Repeated patterns (type caching opportunities)
   ```

3. **Configuration Analysis**

   **Review tsconfig.json for Performance:**

   Check and suggest optimizations:
   ```json
   {
     "compilerOptions": {
       // ✅ Enable for faster builds
       "skipLibCheck": true,          // Skip .d.ts files
       "incremental": true,           // Cache previous builds
       "composite": true,             // For project references

       // ⚠️ Disable if not needed
       "declaration": false,          // Only for libraries
       "declarationMap": false,       // Only if debugging types
       "sourceMap": false,            // Only for debugging

       // ✅ Optimize module resolution
       "moduleResolution": "bundler", // Faster than "node"

       // ✅ Exclude unnecessary files
       "exclude": [
         "node_modules",
         "dist",
         "**/*.test.ts"
       ]
     }
   }
   ```

4. **Identify Performance Bottlenecks**

   **Overly Complex Types:**
   ```typescript
   // 🔴 Slow: Deep recursion
   type DeepPartial<T> = {
     [P in keyof T]?: T[P] extends object
       ? DeepPartial<T[P]>
       : T[P];
   };

   // 🟢 Faster: Limit recursion depth
   type DeepPartial<T, Depth extends number = 3> = Depth extends 0
     ? T
     : {
         [P in keyof T]?: T[P] extends object
           ? DeepPartial<T[P], Prev<Depth>>
           : T[P];
       };
   ```

   **Expensive Template Literals:**
   ```typescript
   // 🔴 Slow: Generates huge unions
   type AllPaths = `${string}/${string}/${string}`;

   // 🟢 Faster: Specific patterns
   type SpecificPaths =
     | `/users/${number}`
     | `/posts/${number}/comments`;
   ```

   **Large Union Types:**
   ```typescript
   // 🔴 Slow: 1000+ member union
   type AllNumbers = 0 | 1 | 2 | ... | 999;

   // 🟢 Faster: Use branded type
   type NumberInRange = number & { __brand: 'InRange' };
   ```

5. **Build Tool Performance**

   **Compare Build Tools:**
   - Measure current build time
   - Compare with faster alternatives:
     - **tsc**: Baseline, slow but complete type checking
     - **esbuild**: 10-100x faster, no type checking
     - **swc**: 20-70x faster, limited type support
     - **Vite**: Fast dev server, esbuild-based

   **Recommendation Matrix:**
   ```
   Library project → tsup (esbuild + type gen)
   Web app → Vite (HMR + fast builds)
   Node service → esbuild + tsc --noEmit
   Monorepo → Project references + Turborepo
   ```

6. **Monorepo Optimization**

   **Enable Project References:**
   ```json
   // Root tsconfig.json
   {
     "files": [],
     "references": [
       { "path": "./packages/core" },
       { "path": "./packages/ui" }
     ]
   }

   // Package tsconfig.json
   {
     "compilerOptions": {
       "composite": true,
       "incremental": true
     }
   }
   ```

   **Benefits:**
   - Parallel type checking
   - Incremental builds
   - Better caching
   - Faster watch mode

7. **File-Level Analysis**

   Identify slow files:
   - Files with most type errors
   - Files with complex types
   - Large files (>1000 lines)
   - Files importing many dependencies

   For each slow file:
   - Show location and size
   - Estimate type-checking time
   - Suggest splitting or simplification
   - Identify specific problematic types

8. **Dependency Analysis**

   **Check Dependencies:**
   - Identify packages without types
   - Find large @types packages
   - Detect duplicate type definitions
   - Check for unnecessary dependencies

   ```bash
   # Check @types sizes
   du -sh node_modules/@types/*

   # Unnecessary @types (if package has built-in types)
   npm ls @types/package-name
   ```

9. **Caching Strategies**

   **Enable TypeScript Caching:**
   - `incremental: true` in tsconfig
   - `.tsbuildinfo` file for cache
   - Git-ignore `.tsbuildinfo`

   **Build Tool Caching:**
   - Turborepo remote caching
   - Nx computation caching
   - CI cache configuration

10. **Memory Usage**

    Monitor and optimize memory:
    ```bash
    # Check memory usage
    /usr/bin/time -v npx tsc --noEmit

    # Increase heap size if needed
    NODE_OPTIONS="--max-old-space-size=4096" npx tsc
    ```

11. **CI/CD Optimization**

    Suggestions for faster CI builds:
    - Cache `node_modules`
    - Cache `.tsbuildinfo`
    - Parallel jobs for monorepos
    - Skip type checking on non-TS changes
    - Use build matrix for different targets

12. **Generate Performance Report**

    Create comprehensive report:

    ```markdown
    ## TypeScript Performance Analysis

    ### Current Metrics
    - Type-check time: 12.4s
    - Build time: 8.2s
    - Files processed: 342
    - Total time: 20.6s

    ### Identified Bottlenecks
    1. 🔴 Complex recursive type in src/types/utils.ts (3.2s)
    2. 🟡 Large union type in src/constants.ts (1.8s)
    3. 🟡 Missing skipLibCheck (adds ~2s)

    ### Recommended Optimizations

    **Immediate (Est. 30% faster):**
    - Enable skipLibCheck in tsconfig
    - Limit type recursion depth
    - Enable incremental builds

    **Medium-term (Est. 50% faster):**
    - Split large types file
    - Use project references
    - Switch to esbuild for building

    **Long-term (Est. 80% faster):**
    - Migrate to Turborepo
    - Implement remote caching
    - Optimize type definitions

    ### Estimated Results
    Current: 20.6s → Optimized: 4.1s (80% reduction)
    ```

13. **Interactive Optimization**

    Offer to apply optimizations:
    - Update tsconfig.json with performance settings
    - Refactor slow type definitions
    - Set up project references
    - Configure caching tools
    - Update CI configuration

Examples:
- `/ts-perf` - Full performance analysis
- `/ts-perf --trace` - Generate and analyze trace
- `/ts-perf --fix` - Apply automated optimizations
- `/ts-perf --report` - Generate detailed report

The analysis identifies specific bottlenecks and provides actionable, prioritized optimization steps.
