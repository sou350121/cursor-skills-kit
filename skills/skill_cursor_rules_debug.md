---
name: cursor-rules-debug
description: 排查 Cursor Rules 不生效/乱生效：目录、front matter、冲突规则、重启、触发范围
---

# Skill：Cursor Rules 排错（不生效/乱生效）

## 适用场景
- 你觉得 `.cursor/rules/*.mdc` 没生效。
- 规则生效了但行为怪、启用了不该启用的内容。

## 我会怎么做（步骤）
- 确认文件位置：必须在项目内 `.cursor/rules/`。
- 确认 front matter：YAML 三横线包住，字段名拼写正确（例如 `alwaysApply`、`globs`）。
- 检查触发条件：
  - `alwaysApply: true` 是否真的需要。
  - `globs` 是否匹配你实际引用/编辑的文件。
- 排查冲突：多个规则是否对同一类文件给出相反指令。
- 强制刷新：保存文件后重启 Cursor / Reload Window。

## 你需要提供什么
- 你期望的行为 vs 实际行为。
- 相关规则文件路径（例如 `@.cursor/rules/skills-router.mdc`）。

## 产出
- 根因定位（触发范围/冲突/格式问题）。
- 修改建议与最小修复方案。

## 快速排错清单（最常见 6 件事）
1) 文件是否在项目内：`.cursor/rules/`（而不是用户目录）。
2) YAML 三横线是否成对：`---` 开始/结束。
3) 字段名是否正确：`alwaysApply`、`globs`。
4) `globs` 是否真的匹配你在对话里引用/编辑的文件路径。
5) 是否有另一个 rule 给了相反指令（规则冲突）。
6) 保存后是否 Reload/重启 Cursor（让规则刷新）。
