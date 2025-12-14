# Cursor Skills Kit（即插即用）

把一套 `skills/` + `.cursor/rules/` 放进任何项目，让 Cursor 自动决定是否启用对应 skill（也支持你手动 `@skills/xxx.md` 强制启用）。

## 安装（最简单）
把本仓库的两个目录复制到你的项目根目录：
- `./skills/`
- `./.cursor/rules/`

然后 **重启 Cursor**（或 Reload Window）。

## 用法（3 句就够）
- 默认：直接说需求 → 自动决定是否启用某个 skill。
- 强制：先写 `@skills/xxx.md` 再说需求。
- 禁用：说「这次不要用 skills」。

## 验证是否生效
随便问一个问题，例如：
- 「为什么 rules 不生效」
- 「帮我加一条 .cursor/rules 的规则」

如果你看到它引用了 `@skills/...`，就说明已生效。
