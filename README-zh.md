# jzq-marketplace

[English](README.md)

jizhiqiang 的插件市场，同时支持 Claude Code 和 Codex。

## 使用方法

Claude Code：

```bash
# 添加此市场（一次性）
/plugin marketplace add Jzq/jzq-marketplace

# 安装 dev-flow 插件
/plugin install dev-flow@jzq-marketplace
```

Codex：

```bash
codex plugin marketplace add Jzq/jzq-marketplace
codex plugin add dev-flow@jzq-marketplace
```

## 插件列表

| 插件 | 说明 |
|------|------|
| [dev-flow](https://github.com/Jzq/opsx-workflow) | 配置驱动的五阶段开发流程，支持 Claude Code 和 Codex，含阶段检测、操作守卫和危险命令拦截 |
