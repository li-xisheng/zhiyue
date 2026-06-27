# 代码库地图

> 单仓双子项目。Claude 动手探索前先读这张图，比瞎翻省 context。

## 顶层目录
| 目录 | 一句话说明 |
|---|---|
| `src/` | Chrome 扩展前端（Vue3 + TS + CRXJS）。改扩展在这里 |
| `server/` | NestJS 服务端：用户登录 + Gemini 配额。改后端先 `cd server` |
| `public/` | 扩展静态资源，不含逻辑 |
| `_bmad/`、`_bmad-output/` | BMAD 方法的规划产物，**不是运行代码** |
| 根 `vite.config.ts` / `tailwind*.config.js` / `tsconfig.*` | 前端构建与类型配置 |

## 前端 src/ 的两套界面（复用 components/）
- **轻态 Overlay**（极速、用完即走）：`src/content/` + `src/content/ui/`
- **重态 SidePanel**（持久化、深度：Anki / History / Settings）：`src/side-panel/` + `src/side-panel/components/`
- **共享组件**：`src/components/`（Analysis / Settings / ui）——改前先查这两套是否都在用

## 关键流程的起点
- 唤起分析（快捷键 Alt+U）→ `src/content/` → `src/logic/ai`（Gemini）→ 流式可视化渲染
- 跨上下文通信 → `src/logic/messaging`（webext-bridge）
- 登录 / 配额 → 扩展 `src/logic/auth` ↔ 服务端 `server/src/auth` + `server/src/usage`
- 分析 prompt → `src/logic/prompts/`

## 不要动
- `server/` 的生产 DB / `db:sync` / seed 脚本；`dist/`、`node_modules/`（生成物）
