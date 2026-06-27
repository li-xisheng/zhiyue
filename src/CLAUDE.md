# src/ — 智阅 Chrome 扩展（前端）

> 通用约定见根 `../CLAUDE.md`，这里只写扩展端特有的增量。

## 怎么测 / lint（只测前端，别用 server 的 jest）
- 测试：`npm run test:run`（vitest）　·　监视：`npm run test:watch`　·　UI：`npm run test:ui`
- 类型检查：`vue-tsc -b`　·　构建：`npm run build`
- 改 content 样式后必须重跑：`npm run build:content`（生成 `src/content/dist.css`）

## 多上下文（Manifest V3）
- `background/` service worker · `content/` + `content/ui/` 轻态注入 · `side-panel/` + `side-panel/components/` 重态
- 三个上下文各自独立运行，**跨上下文一律走 `logic/messaging`（webext-bridge），别直接 import 另一个上下文的运行时状态**。

## 目录
- `components/`（Analysis / Settings / ui）共享组件 · `composables/` · `stores/` Pinia（`stores/__tests__/` 有测试）· `db/` Dexie(IndexedDB) · `lib/` · `types/`
- `logic/`：`ai`(Gemini 调用) · `api` · `auth` · `messaging`(webext-bridge) · `prompts`(分析 prompt) · `storage`

## 坑
- 改组件前先确认轻态(`content/ui`)与重态(`side-panel/components`)是否复用同一个 `components/` 组件，别改崩另一套。
- AI prompt 改动集中在 `logic/prompts/`；Gemini 走 `@google/genai`（Gemini 3 Flash/Pro）。
