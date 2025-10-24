# TypeScript Pro Plugin

A comprehensive TypeScript development toolkit for Claude Code with specialized agents, commands, skills, and hooks covering the full development lifecycle.

## Overview

TypeScript Pro provides end-to-end TypeScript development support from project initialization through npm publishing, with intelligent framework detection and best practice enforcement.

## Features

### 🤖 8 Specialized Sub-Agents

Expert agents for every aspect of TypeScript development:

- **ts-architect** - Project setup, tsconfig design, monorepo configuration, and architectural decisions
- **ts-developer** - Core TypeScript development with best practices and modern patterns
- **ts-type-wizard** - Advanced type system programming, generics, and complex type utilities
- **ts-tester** - Testing across Jest, Vitest, Playwright, and Cypress with type-safe mocking
- **ts-reviewer** - Comprehensive code review with TypeScript-specific checks
- **ts-migrator** - JavaScript to TypeScript migration and strict mode adoption
- **ts-optimizer** - Performance tuning for type-checking and build optimization
- **ts-packager** - Library development and npm publishing with proper declarations

### ⚡ 10 Slash Commands

Framework-aware commands for common workflows:

- `/ts-init [project-type]` - Smart project initialization with framework detection
- `/ts-strict` - Incremental strict mode adoption helper
- `/ts-test [pattern]` - Run tests with auto-detected framework
- `/ts-types [source]` - Generate/refine types from code or runtime data
- `/ts-migrate [pattern]` - JavaScript to TypeScript migration wizard
- `/ts-review [pattern]` - Comprehensive code review
- `/ts-build [--watch]` - Build + type-check with error analysis
- `/ts-perf` - Type-checking performance analysis
- `/ts-package` - Prepare library for npm publishing
- `/ts-monorepo [command]` - Monorepo-specific operations

### 🎯 5 Autonomous Skills

AI-powered capabilities that activate automatically:

- **type-inference** - Generate types from runtime data, APIs, or code
- **generic-builder** - Build complex generic types and type-level functions
- **test-generator** - Framework-aware test scaffolding with proper typing
- **config-optimizer** - tsconfig.json optimization for performance and safety
- **error-explainer** - TypeScript error translation to plain English

### 🔗 Development Hooks

Event-driven automation for your workflow:

- **Pre-write/edit hooks** - Validate TypeScript file operations
- **Post-write/edit hooks** - Incremental type-checking on file changes
- **Prompt submit hooks** - Detect test files and TypeScript errors

## Installation

### Option 1: Copy Plugin to User Directory

```bash
cp -r typescript-pro ~/.claude/plugins/
```

### Option 2: Copy to Project Directory

```bash
cp -r typescript-pro /path/to/your/project/.claude/plugins/
```

### Option 3: Symlink for Development

```bash
ln -s /path/to/typescript-pro ~/.claude/plugins/typescript-pro
```

## Usage

### Using Sub-Agents

Sub-agents are automatically invoked by Claude Code based on context, or you can request them explicitly:

```
"Can you review this TypeScript code?" → Invokes ts-reviewer
"Help me set up a new TypeScript project" → Invokes ts-architect
"Optimize my tsconfig for performance" → Invokes ts-optimizer
```

### Using Slash Commands

Invoke commands directly in Claude Code:

```
/ts-init react         → Initialize React + TypeScript project
/ts-strict             → Enable strict mode incrementally
/ts-test user.test.ts  → Run specific test file
/ts-review src/        → Review all code in src/
/ts-build --watch      → Build in watch mode
```

### Using Skills

Skills activate automatically based on context:

- Paste JSON data → `type-inference` generates types
- Encounter TS error → `error-explainer` translates it
- Need complex generic → `generic-builder` helps construct it
- Write new code → `test-generator` suggests tests
- Slow type-checking → `config-optimizer` analyzes tsconfig

### Using Hooks

Hooks run automatically during development:

- Edit `.ts` file → Incremental type-check runs
- Mention test file → Suggests running `/ts-test`
- Mention TS error → Activates error-explainer

## Examples

### Initialize a New React Project

```
/ts-init react
```

This will:
1. Detect or create package.json
2. Install TypeScript and React types
3. Create optimized tsconfig.json
4. Set up ESLint + Prettier
5. Configure Vite or detect existing bundler
6. Create src/ structure
7. Set up Vitest for testing

### Migrate JavaScript to TypeScript

```
/ts-migrate src/utils/
```

This will:
1. Analyze files and dependencies
2. Create migration plan
3. Rename .js → .ts files
4. Add type annotations
5. Convert PropTypes to interfaces
6. Handle type errors
7. Track progress

### Enable Strict Mode Gradually

```
/ts-strict
```

This will:
1. Check current strict settings
2. Enable next strict flag
3. Show errors to fix
4. Offer automated fixes
5. Guide manual fixes
6. Repeat until strict: true

### Generate Types from API

```
/ts-types https://api.example.com/users/1
```

This will:
1. Fetch the API response
2. Analyze the structure
3. Generate interfaces
4. Add discriminated unions
5. Create type guards
6. Suggest runtime validation

### Optimize Performance

```
/ts-perf
```

This will:
1. Measure type-check time
2. Generate trace analysis
3. Identify bottlenecks
4. Suggest optimizations
5. Show expected improvements
6. Offer to apply fixes

## Project Structure

```
typescript-pro/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest
├── agents/                      # Sub-agents
│   ├── ts-architect.md
│   ├── ts-developer.md
│   ├── ts-type-wizard.md
│   ├── ts-tester.md
│   ├── ts-reviewer.md
│   ├── ts-migrator.md
│   ├── ts-optimizer.md
│   └── ts-packager.md
├── commands/                    # Slash commands
│   ├── ts-init.md
│   ├── ts-strict.md
│   ├── ts-test.md
│   ├── ts-types.md
│   ├── ts-migrate.md
│   ├── ts-review.md
│   ├── ts-build.md
│   ├── ts-perf.md
│   ├── ts-package.md
│   └── ts-monorepo.md
├── skills/                      # Autonomous skills
│   ├── type-inference/
│   ├── generic-builder/
│   ├── test-generator/
│   ├── config-optimizer/
│   └── error-explainer/
├── hooks/
│   └── hooks.json               # Event hooks
└── README.md                    # This file
```

## Requirements

- Claude Code (latest version)
- Node.js 18+ (for TypeScript projects)
- Git (recommended)

## Supported Frameworks

- **Build Tools**: Vite, webpack, esbuild, tsup, Rollup
- **Testing**: Vitest, Jest, Playwright, Cypress, Testing Library
- **Frontend**: React, Vue, Svelte, Angular
- **Backend**: Node.js, Express, NestJS, Fastify
- **Mobile**: React Native
- **Desktop**: Electron
- **Monorepos**: Turborepo, Nx, pnpm workspaces, Lerna

## Configuration

### Enable/Disable Hooks

Edit `hooks/hooks.json` to customize hook behavior or disable specific hooks.

### Customize Sub-Agents

Edit agent `.md` files to adjust:
- Available tools
- Model selection (sonnet, opus, haiku)
- System prompts and behavior

### Modify Commands

Edit command `.md` files to change:
- Command descriptions
- Argument hints
- Command behavior

## Troubleshooting

### Plugin Not Loading

Check that the plugin is in the correct location:
```bash
ls ~/.claude/plugins/typescript-pro/.claude-plugin/plugin.json
```

### Commands Not Available

Verify Claude Code recognizes the plugin:
```
/help
```

Look for TypeScript Pro commands in the list.

### Hooks Not Running

Ensure hooks are enabled in Claude Code settings and that the scripts are executable.

## Contributing

Contributions welcome! To contribute:

1. Fork the plugin
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

MIT License - feel free to use and modify as needed.

## Support

For issues, questions, or feedback:
- Create an issue in the plugin repository
- Check Claude Code documentation: https://docs.claude.com/claude-code

## Changelog

### Version 1.0.0 (2025-01-24)

- Initial release
- 8 specialized sub-agents
- 10 slash commands
- 5 autonomous skills
- Development hooks
- Full TypeScript project lifecycle support
