# 2026-12-14 同步 Wei-Shaw 0.2.29（GPT-6.3 Astra）

## 范围

- 上游基线：`Wei-Shaw/sub2api` `b0d971761`（0.2.29），本次合并前本地落后 451 个提交。
- 本发行版本：`0.2.30`，Docker 标签 `20261214_092109`。
- 合并方式：在隔离 worktree 做普通 merge，再对 `main` 快进；未 reset、未改写历史。回滚分支 `backup/pre-sync-20261214`。

## 冲突处理原则

Kiro 平台、账号、网关、缓存模拟与会话亲和全部保留；上游新增的 Ollama Cloud 平台与 GPT-6.3 逻辑全部采用上游。

- 平台列表（后端常量、平台目录、前端类型/颜色/分组归类/用量配额等）：`kiro` 与 `ollama_cloud` 并存。
- `gateway_handler.go`：采用上游的 billing channel mapping，保留 Kiro 用量会话指纹。
- `gateway_usage_billing.go`：采用上游 `usagePricingContext` 与 Claude 响应模型计费条件，保留本地 `opts`（Kiro 保守计费兜底）。
- `openai_gateway_forward.go` / `openai_gateway_passthrough.go`：采用上游无状态字段校验与 Ollama Cloud 定价预检，保留 harmony `<|channel|>` 中和。
- 采用上游 GPT-6.3 请求归一化，移除本地 GPT-6.2 专用的 `isGPT62` 分支；对应旧测试 `TestGPT62NativeResponsesRejectsDisabledReasoning` 被上游统一校验取代，已删除。
- Antigravity 流式：Gemini SSE 转 Claude 的辅助函数被上游拆出后，补传 `settingService` 以保持 stale-stream watchdog 接线。
- 调度桶数量测试 30 → 32（新增 Kiro）。

## 验证

- `go build ./...`、`go vet -tags=unit ./...`、`go test -tags=unit ./...`（Go 1.27.5）。
- 前端 `vue-tsc --noEmit`、全量 Vitest（399 个文件，3394 项）。
- 本地 `localhost:10002`：健康检查 `{"status":"ok"}`，版本 0.2.30，前端产物含 `kiro` 与 `ollama_cloud`，数据库保留 `kiro_cache_emulation_*` 字段与 7 条 Kiro 迁移记录。
- 未使用真实 Kiro / GPT-6.3 账号发起收费上游调用，账号可用性仍需实际调用验收。

## 构建与网络说明

- 本机访问 Docker Hub、GitHub、Alpine、Go 模块代理均需企业代理 `hkproxy.mindray.com:8080`；`nexus.mindray.com`、内网 Quay 与 Registry 直连。
- 用 Docker 默认 builder 导出时，BuildKit 需要从 Docker Hub 补取 Alpine 层，而该层不在内网 Nexus 镜像里，直连会超时。改用 `sub2api-publish-proxy` builder，并为 builder 与构建参数同时传入代理（`HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY`，前端阶段另需 `NODE_USE_ENV_PROXY=1` 让 corepack 走代理），使用默认源，不使用第三方镜像源。
