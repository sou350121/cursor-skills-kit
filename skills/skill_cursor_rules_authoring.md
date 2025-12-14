---
name: cursor-rules-authoring
description: 专门给 Cursor 的规则（.cursor/rules/*.mdc）编写模板：alwaysApply、globs、拆分与避免冲突
---

# Skill：Cursor Rules 编写（.cursor/rules/*.mdc）

## 适用场景
- 你想新增/修改 Cursor Project Rules（`.cursor/rules/*.mdc`）。
- 你想把“团队约定/工作流”变成可复用的规则。

## 我会怎么做（步骤）
- 先确认规则目的：要约束什么行为、覆盖哪些文件。
- 选择触发方式：
  - `alwaysApply: true`：所有任务都生效（适合安全基线/总路由）。
  - `alwaysApply: false + globs`：只对匹配文件生效（适合语言/目录规范）。
- 写最小规则：短、明确、可执行，避免写成“长文章”。
- 避免冲突：拆分成多个小 rule；不同 rule 关注不同主题。

## 你需要提供什么
- 你希望约束的内容（例如：命名规范、测试策略、提交规范）。
- 希望覆盖的目录/文件（例如：`programTrading_system0/**/*.py`）。

## 产出
- 新增/修改后的 `.cursor/rules/<name>.mdc` 内容。
- 触发范围说明（alwaysApply/globs 生效范围）。

## 可复制的最小模板（示例）

```md
---
description: Python 代码风格与测试约定
globs: ["programTrading_system0/**/*.py"]
alwaysApply: false
---

## 规则
- 新增/修改代码必须补对应测试（pytest）。
- 避免在核心逻辑里写死路径；统一从配置读取。
```
