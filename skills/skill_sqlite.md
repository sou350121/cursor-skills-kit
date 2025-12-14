---
name: sqlite
description: 本地 SQLite 建库/查表/写 SQL/排查慢查询（默认安全、先只读）
---

# Skill：本地 SQLite（从 0 到能查）

## 适用场景
- 本地需要一个轻量数据库；要查表结构、写查询、导入导出、排查慢查询。

## 我会怎么做（步骤）
- 明确数据库文件路径与目标（建表/导入/查询/修数据）。
- 优先只读查询；需要写入时先给出将执行的 SQL。
- 大批量更新/删除前先备份一份 `.db`。

## 你需要提供什么
- 数据库文件路径（例如 `D:\\Project_dev\\data\\dev.db`）。
- 你要做什么：建表/导入/查询/修数据（以及期望输出）。

## 产出
- 可直接执行的 SQL（schema/query）与解释。
- （如需要）初始化脚本：schema + seed。
- （如需要）慢查询建议：索引/EXPLAIN QUERY PLAN。

## 常用 SQLite 命令（你自己也能跑）
- 打开数据库：`sqlite3 D:\\Project_dev\\data\\dev.db`
- 看表：`.tables`
- 看建表：`.schema 表名`
- 退出：`.quit`

