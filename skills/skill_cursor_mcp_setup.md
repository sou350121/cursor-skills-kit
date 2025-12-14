---
name: cursor-mcp-setup
description: 专门为 Cursor 的 MCP 配置：mcp.json 规划、白名单目录、DB/Playwright 安全建议
---

# Skill：MCP 配置（mcp.json）

## 适用场景
- 你想在 Cursor 里接入：文件系统、数据库、浏览器自动化、HTTP 等 MCP。

## 我会怎么做（步骤）
- 先选“最小可用”组合：filesystem（白名单项目目录）+ fetch + playwright（可选 DB）。
- 只开放必要路径（例如 `D:\\Project_dev`），避免整盘开放。
- 凭证不写死：token/密码用环境变量。
- 给你一份可直接复制的 `mcp.json`（按 Windows 路径写法）。

## 你需要提供什么
- 你想接哪些能力：filesystem / sqlite / postgres / playwright / github / fetch
- 允许访问的目录白名单（默认只给项目根目录）

## 产出
- 一份可直接用的 `mcp.json`（含安全默认值）
- 需要重启 Cursor 的提示与最小验证步骤
