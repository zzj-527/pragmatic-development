**# Pragmatic Development

面向 AI 编程助手的务实开发 Skill，以实际业务需求为核心，交付正确、简洁、可运行、易维护的代码。

避免过度设计、无关修改、不必要的抽象和低价值测试，让开发回归解决实际问题。

## 核心原则

- **KISS（Keep It Simple, Stupid）**：保持实现简单，避免不必要的复杂度。
- **YAGNI（You Aren't Gonna Need It）**：只实现当前真正需要的功能。
- **DRY（Don't Repeat Yourself）**：减少重复，但不为消除重复而过度抽象。

## 开发准则

| 准则 | 说明 |
| --- | --- |
| 先思考，再编码 | 理解需求与相关代码，选择合理的简单方案。 |
| 简洁优先 | 避免过度设计、封装和预留扩展。 |
| 精准修改 | 控制改动范围，遵循项目现有约定。 |
| 业务实现优先 | 优先打通真实业务流程，默认不采用 TDD。 |
| 最小必要测试 | 验证实际行为，按风险决定是否新增持久化测试。 |
| 目标驱动执行 | 明确完成条件，用实际验证确认结果。 |
| 干净交付 | 清理临时产物，避免无关改动，满足需求后停止。 |

## 安装

使用 [Skills CLI](https://github.com/vercel-labs/skills) 安装：

```bash
npx skills add zzj-527/pragmatic-development
```

根据提示选择需要安装的 AI 编程助手，例如 Claude Code、Codex 或 Cursor。

也可以手动将 [SKILL.md](./SKILL.md) 放入对应工具的 Skills 目录下的 `pragmatic-development/` 子目录中。

## 使用

安装后，可以在提出开发任务时显式要求使用 `pragmatic-development`，例如：

> 使用 pragmatic-development 实现订单查询功能，沿用现有项目结构，并验证实际业务流程。

适用于：

- 新功能开发
- 缺陷修复
- 代码重构
- 性能优化

具体执行规则见 [SKILL.md](./SKILL.md)。

## 设计理念

简洁不等于牺牲正确性，最小必要测试也不等于不测试。

根据实际需求与风险决定实现和验证的复杂度。每行代码、每个文件、每层抽象和每项测试都应有明确用途。**
