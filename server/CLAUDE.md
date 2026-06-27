# server/ — NestJS 服务端（登录 + Gemini 配额）

> 通用约定见根 `../CLAUDE.md`，这里只写服务端特有的增量。

## 怎么测 / lint（只在 server/ 跑，别用前端的 vitest）
- 先 `cd server`
- 测试：`npm test`（jest）　·　e2e：`npm run test:e2e`　·　覆盖率：`npm run test:cov`
- lint：`npm run lint`　·　构建：`npm run build`（nest build）　·　本地起服务：`npm run start:dev`

## 模块与入口
- 入口 `src/main.ts` → `src/app.module.ts`
- 业务模块：`auth`(JWT / Passport / bcrypt) · `users` · `usage`(配额) · `ai`(Gemini 代理) · `config`
- 脚本：`npm run seed`(seed-users) · `user:add` / `user:list` / `user:manage` · `db:sync`
- 部署：`Dockerfile` / `docker-compose.yml`

## 坑（高优先级）
- **生产数据库严禁直接操作**：`seed:prod` / `db:sync:prod` 不要跑；`db:sync` 会动真实 schema，谨慎。
- 密钥在 `server/.env`（见 `.env.example`），严禁读取/打印/提交。
- 配额 / 计费相关逻辑改动要格外小心，宁可多写一次也不要在业务边界处复用。
