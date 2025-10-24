---
description: Initialize a new TypeScript project with intelligent framework detection and best practices setup
argument-hint: [project-type]
---

Initialize a new TypeScript project with optimal configuration. Detect the project type and framework, then set up:

1. **Detect Project Context**
   - Check for existing package.json and framework indicators
   - Identify: React, Vue, Svelte, Node, Express, NestJS, or generic TS project
   - Detect build tool: Vite, webpack, esbuild, or none

2. **Initialize TypeScript**
   - Install TypeScript and @types packages appropriate for the framework
   - Create tsconfig.json optimized for the detected project type
   - Set up strict mode with appropriate compiler options
   - Configure module resolution and path mapping

3. **Set Up Tooling**
   - Install and configure ESLint with typescript-eslint
   - Set up Prettier with TypeScript support
   - Create .editorconfig for consistency
   - Add pre-commit hooks with husky + lint-staged

4. **Create Project Structure**
   - Set up src/ directory with index.ts
   - Create appropriate test setup (Vitest, Jest, or Playwright)
   - Add .gitignore for TypeScript artifacts
   - Create basic README with setup instructions

5. **Configure Scripts**
   - Add npm scripts for build, dev, test, type-check, lint
   - Set up watch mode for development
   - Configure CI-ready scripts

6. **Framework-Specific Setup**
   - **React**: tsconfig with JSX, React types, testing-library
   - **Vue**: vue-tsc, Volar configuration
   - **Node/Express**: Node types, nodemon, ES modules config
   - **Library**: Declaration files, dual package setup

Argument: $ARGUMENTS (optional: "react", "vue", "node", "library", or auto-detect)

After setup, provide a summary of what was configured and next steps.
