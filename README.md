# Andronics Claude Plugins

A Claude Code plugin marketplace. Each plugin lives in its own directory under `plugins/`; the marketplace
file is [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json).

## Plugins

| Plugin | Directory | What it is |
|---|---|---|
| `adr` | [plugins/adr](plugins/adr) | Architectural Decision Records using Michael Nygard's template |
| `css-pro` | [plugins/css-pro](plugins/css-pro) | Modern CSS development toolkit |
| `typescript-pro` | [plugins/typescript-pro](plugins/typescript-pro) | End-to-end TypeScript toolkit: agents, commands, skills and hooks |

## Install

You need [Claude Code](https://claude.com/claude-code). Add the marketplace once, then install any plugin from it:

```bash
claude plugin marketplace add andronics/claude-plugins
claude plugin install adr@andronics
claude plugin install css-pro@andronics
claude plugin install typescript-pro@andronics
```

## History

These plugins used to live in separate repositories (`claude-plugin-adr`, `claude-plugin-css-pro` and
`claude-plugin-typescript-pro`). Their commit history was imported into the matching directory here.

## Adding a plugin

Create `plugins/<name>/` with a `.claude-plugin/plugin.json` whose `name` equals `<name>`, then add an entry with
`"source": "./plugins/<name>"` to `marketplace.json`. Check it with `claude plugin validate .`.
