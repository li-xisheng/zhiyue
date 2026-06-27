# HARNESS 清单 — 智阅 ZhiYue

> 本仓库的 Claude Code harness 由 `harness-builder` 技能搭建。这份清单是下次「纠偏」(模式 C) 的入口。

## 搭建于
2026-06-27（首次搭建，build 模式）

## 项目画像
单仓双子项目：Chrome 扩展前端（`src/`，Vue3 + TS + CRXJS，测试用 **vitest**）+ NestJS 服务端
（`server/`，测试用 **jest**）。约 15k 行源码。

## 已搭层级
| 层 | 文件 | 说明 |
|---|---|---|
| 1 CLAUDE.md | `CLAUDE.md` · `src/CLAUDE.md` · `server/CLAUDE.md` | 分层：根放指针+坑，子目录放命令+细节，各 ≤200 行 |
| 2 权限边界 | `.claude/settings.json` | deny 密钥 / `:prod` 脚本 / `rm -rf` / force-push |
| 3 代码库地图 | `CODEBASE_MAP.md` | 顶层目录 + 轻态/重态复用关系 + 流程起点 |
| 判断层 | `.claude/project-taste.md` | 轻态极速 / 重态深度 / 复用优先 |

## 暂未搭（按需再上，不要一次堆满）
- **Hooks**：可挂 PostToolUse 自动 prettier（`server/` 已有 `.prettierrc`），让格式问题不进 CI。
- **Skills**：当某个高频操作（如「新增 side-panel 组件」「新增 server 模块」）一天做不止一次时，再沉淀成 skill。
- **LSP**（TS 重仓，建议装）：`npm i -g typescript-language-server typescript`，再在 Claude Code 的 `/plugin` 装 `typescript-lsp`。装完按符号搜代码，比 grep 精确得多。
- **MCP**：最后才上，目前不需要。

## 下次纠偏看什么
- 三份 CLAUDE.md 是否仍 ≤200 行、命令是否还对得上（`package.json` scripts 改了要同步）。
- 跑机械体检：`python ~/.claude/skills/harness-builder/scripts/audit_harness.py .`
- 复审周期：每 3–6 个月，或目录结构 / scripts 大改后立即。
