# 智阅 ZhiYue — 给 Claude 的项目说明

## 这是什么
日语学习 **Chrome 扩展**（Manifest V3 / CRXJS，Vue3+TS+Vite）＋ 一个 **NestJS 服务端**
（`server/`，负责登录与 Gemini 配额）。单仓两套子项目，约束差别很大。

## 关键的坑（违反会出事）
- **两套测试/构建别跑错**：前端用 **vitest**（根目录），server 用 **jest**（`server/`）。在错误的位置跑会失败并白烧 context。
- **扩展是多上下文**：background(service worker) / content / side-panel 各自独立运行，靠 **webext-bridge** 通信——别假设它们共享内存或全局状态。
- **改 UI 先查复用**：轻态 Overlay 在 `src/content/ui/`，重态 SidePanel 在 `src/side-panel/components/`，两者复用 `src/components/`。改之前先确认是不是共用组件，别改崩另一套。
- **密钥与生产**：`server/.env` 密钥严禁读取/打印/提交；`server/` 的 `seed:prod` / `db:sync:prod` 等生产脚本不要随手跑。
- **样式两套**：改 content 样式后要重跑 `npm run build:content`（生成 `src/content/dist.css`）。

## 在哪干活（指针，不是细节）
- 改扩展（前端）→ 在根 / `src` 开工，细节见 `src/CLAUDE.md`
- 改服务端 → `cd server` 再开工，细节见 `server/CLAUDE.md`
- 目录速览 → `CODEBASE_MAP.md`　·　团队口味 → `.claude/project-taste.md`

## 怎么验证（全局；子目录有更细的命令）
- 前端：`npm run test:run`　·　构建：`npm run build`
- 服务端：`cd server && npm test`　·　`cd server && npm run lint`

## 约定
- 每次回复称呼我「老大」（沿用原 `agents.md`）。
- 不可变优先、语义命名、错误显式处理。
