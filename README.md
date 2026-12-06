# jzq-marketplace

[中文文档](README-zh.md)

Plugin marketplace for Claude Code and Codex by jizhiqiang.

## Usage

Claude Code:

```bash
# Add this marketplace
/plugin marketplace add Jzq/jzq-marketplace

# Install dev-flow plugin
/plugin install dev-flow@jzq-marketplace
```

Codex:

```bash
codex plugin marketplace add Jzq/jzq-marketplace
codex plugin add dev-flow@jzq-marketplace
```

## Plugins

| Plugin | Description |
|--------|-------------|
| [dev-flow](https://github.com/Jzq/opsx-workflow) | Config-driven five-phase development workflow for Claude Code and Codex, with phase detection, operation guards, and dangerous command interception |
