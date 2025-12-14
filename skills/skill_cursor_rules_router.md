---
name: cursor-rules-router
description: 维护 skills-router.mdc：为每类任务自动选择是否引用 @skills/*.md（关键词/规则/上限）
---

# Skill：Skills 路由维护（skills-router.mdc）

## 适用场景
- 你要扩展 `D:\\Project_dev\\.cursor\\rules\\skills-router.mdc` 的路由映射。
- 你发现“自动选错 skill / 不该启用却启用”。

## 我会怎么做（步骤）
- 把任务类型分组（例如：改代码/测试/Debug/Rules/MCP）。
- 为每组挑 5-15 个稳定关键词（避免太泛，比如只写“问题”）。
- 写进路由映射里，并保持“单任务最多启用 1 个 skill”。
- 加入两个控制口令：
  - 用户说“这次不要用 skills” → 不引用任何 `@skills/*.md`
  - 用户指定 `@skills/xxx.md` → 优先使用用户指定

## 你需要提供什么
- 你想新增的任务类型与关键词样例。
- 你希望的“默认策略”（保守/激进）。

## 产出
- 更新后的 `skills-router.mdc`（含关键词映射与禁用/强制约定）。

## 可复制的路由写法（示例）
- 目标：让“规则不生效/冲突”类问题稳定命中排错 skill

```md
- **Cursor Rules 不生效/乱生效（排错）** → `@skills/skill_cursor_rules_debug.md`
```
