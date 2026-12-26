# 贡献指南

感谢关注 GoWind Kanban（风行看板）！提交 PR 前请花两分钟读完本页。

## 行为准则

参与本项目即代表你同意遵守[行为准则](./.github/CODE_OF_CONDUCT.md)。请在讨论、Issue 与 PR 中保持友善与专业。

## 开发环境

环境要求与部署模式（依赖模式 / 完整模式）见 [README「快速开始」](./README.md#快速开始)（Go 版本以 `backend/go.mod` 为准）。日常开发最常用的命令：

```bash
./backend/scripts/docker/libs_only.sh                     # 只启动中间件（推荐开发用）；Windows 用 .ps1，环境脚本选型见 README
cd backend/app/admin/service && make run                  # 起单个服务，其余服务同理
cd frontend/admin && pnpm install && pnpm dev:antd        # 管理后台 :5666（单仓多包，只能用 pnpm）
cd frontend/app/flutter_app && flutter pub get && flutter run   # 客户端（移动端 / 桌面 / Web）
```

## 提交前自检

1. **先读仓内的开发指南**，它们是评审依据：后端见 [backend/AGENTS.md](./backend/AGENTS.md)（三服务架构、分层规约、错误处理、「新增业务模块 Checklist」），管理后台见 [frontend/admin/AGENTS.md](./frontend/admin/AGENTS.md)（Vben 框架核心机制、「新建业务模块 Checklist」），客户端见 [frontend/app/flutter_app/AGENTS.md](./frontend/app/flutter_app/AGENTS.md)。
2. **不要手改生成产物**。改了 `.proto` 或 ent schema 后重新生成，并连同产物一并提交：

   ```bash
   cd backend
   make api        # proto → Go
   make openapi    # OpenAPI 文档
   make ts         # OpenAPI → 前端 TypeScript 客户端
   make ent        # ent schema → ORM
   ```

3. **本地验证**。本仓目前没有 CI，合并前以你的本地结果为准：

   ```bash
   cd backend && go vet ./... && make test && make lint              # 后端（lint 需已安装 golangci-lint）
   cd frontend/admin && pnpm check:type && pnpm lint                 # 管理后台
   ```

4. **多租户与实时协作**：业务数据的读写必须带租户过滤；看板列 / 卡片 / 标签的实时同步走 SSE 与 WebSocket 的一次性 ticket 握手，改这条链路时保持 ticket 只能使用一次；不引入硬编码的密钥 / 凭据，catch 到的错误不要静默吞掉。
5. **文档**：README 是三语（`README.md` / `README.en-US.md` / `README.ja-JP.md`），改了功能或命令请三份同步；对使用者可见的变更在 [CHANGELOG.md](./CHANGELOG.md) 的 Unreleased 下加一条。

## 提交规范

采用 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/)：`<type>(<scope>): <subject>`，常用 type 有 `feat` / `fix` / `docs` / `refactor` / `perf` / `test` / `build` / `ci` / `chore`；`scope` 可选，对应受影响的模块或服务（如 `feat(admin): ...`）。标题中英文均可，结尾不加句号。

## 提交 Pull Request

1. 基于最新的 `main` 创建特性分支（如 `feat/your-feature`），不要直接在 `main` 上开发
2. 标题遵循提交规范；描述里写清动机、改动内容与自测方式
3. 涉及数据库迁移、配置项或接口契约变更的，在描述里单独列出
4. 一个 PR 只解决一个问题，便于评审与回退

## 报告问题

提 Issue 请附：版本（tag 或 commit hash）、环境（操作系统、Go / Node / pnpm 版本）、最小复现步骤、期望与实际行为。**安全漏洞请按 [SECURITY.md](./SECURITY.md) 私下上报，勿开公开 Issue。**
