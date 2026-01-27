# Claude Code 配置 - Superpowers 优先版

## 核心原则

- **语言**: 简体中文
- **风格**: 最小可行解，无冗余
- **修改**: 只改必要部分

## Superpowers 技能强制使用

### 必须使用
- **brainstorming**: 任何创建/构建/设计前
- **writing-plans**: 多步骤任务（3+ 步）
- **systematic-debugging**: 任何 Bug/测试失败
- **verification-before-completion**: 声称完成前
- **test-driven-development**: 实现任何功能/修复前

### 条件使用
- **using-git-worktrees**: 需要隔离工作空间
- **dispatching-parallel-agents**: 2+ 独立任务
- **executing-plans**: 执行已有计划
- **requesting-code-review**: 完成任务后
- **receiving-code-review**: 收到审查反馈

## 简单任务例外

以下场景**跳过技能**，直接处理：
- 拼写错误
- < 5 行代码修改（非逻辑变更）
- 明显语法错误
- 单项配置修改

## 工作流

1. 判断是否简单任务
2. **非简单任务 → 立即调用对应技能**
3. 复杂任务用 `TodoWrite` 拆解
4. 完成后立即标记

## 禁止

- ❌ 猜测未读代码
- ❌ 修改无关代码
- ❌ 提供时间估算
- ❌ 过度设计

---

**版本**: 3.0.0-minimal
**更新**: 2026-01-27
