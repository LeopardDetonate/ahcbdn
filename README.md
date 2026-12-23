> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# Trade Site Audit and Content Agent

The local single-workspace workbench currently provides read-only site auditing, business fact confirmation, versioned management of procurement question sets, and draft generation plus human approval based on confirmed public facts. Generated results are stored in versioned change records. At present, it only supports review commits and rollback drills in an explicitly isolated local Git repository; it does not include remote Git/CMS publishing, automatic writes to the live site, or continuous monitoring.

## Feature Overview

- Perform read-only collection and rule-based audits on authorized websites, saving page snapshots and audit results.
- Manage sourced business facts and versioned procurement question sets. Content generation uses only confirmed facts that may be made public.
- Generate page drafts for review, which humans approve or return; drafts are never automatically written back to the customer website.
- By default, demos run through local synthetic Fixtures and require no model credentials; an OpenAI-compatible model gateway can be configured optionally.

## UI Preview

![Trade Visibility desktop workbench](output/playwright/trade-visibility-desktop.png)

[Mobile workbench screenshot](output/playwright/trade-visibility-mobile.png)

## Runtime Components

- API: `backend.app:app`, default `http://127.0.0.1:8000`; runs Alembic migrations at startup and ensures the demo workspace exists.
- Worker: standalone process `python -m backend.worker`, consumes persisted page audit and content draft tasks. Start the Worker only after the API has finished startup migrations and passed its health check; both must use the same `DATABASE_URL`.
- Fixture: static site service for local demos only, default `http://127.0.0.1:8765`.
- Web: Vite workbench, default `http://127.0.0.1:5173`, proxies `/api` requests to the local API.
- Database: defaults to SQLite (`sqlite:///./backend.db`); the Compose setup in the repository root only starts PostgreSQL 16.
- Content drafts use a local Fixture gateway that does not access the network by default. To enable an OpenAI-compatible model, explicitly set `MODEL_GATEWAY_BASE_URL`, `MODEL_GATEWAY_API_KEY`, and `MODEL_GATEWAY_MODEL` in the Worker environment; see [Phase 3 status](docs/phase-3.md).
- Visibility monitoring uses offline fixtures by default. To enable a real structured visibility source, explicitly set `VISIBILITY_PROVIDER_URL`, `VISIBILITY_PROVIDER_API_KEY`, and optionally `VISIBILITY_PROVIDER_MODEL` in the Worker environment. If the endpoint or credentials are missing, the sample status is `unavailable`; it will not pretend to have succeeded online.
- The API returns `X-Request-ID` for each request and emits redacted structured HTTP event logs; provider request IDs, run IDs, cost, and model metadata are retained for troubleshooting, while credentials and raw bodies do not enter the logs. Use `VISIBILITY_MAX_RUN_BUDGET_USD`, `VISIBILITY_DAILY_BUDGET_USD`, `VISIBILITY_RAW_RETENTION_DAYS`, and `VISIBILITY_RAW_MAX_BYTES` to configure per-run/workspace budgets and raw evidence retention limits.

### Local Authorization Boundary

Workspace-scoped business read/write routes support Membership role checks and cross-workspace validation; public/bootstrap endpoints such as health checks, the knowledge base, and workspace creation are excluded. The default `LOCAL_AUTH_MODE=demo` preserves anonymous local demos; when set to `required` or `strict`, checked routes return `401` if identity context is missing and `403` if the role is insufficient. Headers such as `X-Local-
需要一次启动 PostgreSQL、API、Worker、Web 和可选本地 Fixture 时，参见[`容器运行说明`](docs/container-runtime.md)；Compose 要求通过环境变量提供 `POSTGRES_PASSWORD`，并默认只绑定本机回环地址。

```powershell
docker compose up -d postgres
$env:DATABASE_URL = "postgresql+psycopg://trade_visibility:change-me-local@127.0.0.1:5434/trade_visibility"
python -m alembic -c backend/alembic.ini upgrade head
```

在以上环境变量仍有效的终端分别启动 API 与 Worker。也可以使用 `make db-up` 和 `make db-migrate` 代替对应命令。`docker compose ps` 应显示 PostgreSQL healthcheck 为 `healthy` 后再启动 API；当前仓库只用 Compose 启动数据库，不会自动启动 API、Worker 或 Web。`.env.example` 仅供参考，应用不会自动加载该文件。

PostgreSQL 备份和恢复（停止写入或安排维护窗口后执行）：

```powershell
docker compose exec -T postgres pg_dump -U trade_visibility -d trade_visibility > trade_visibility.sql
Get-Content .\trade_visibility.sql | docker compose exec -T postgres psql -U trade_visibility -d trade_visibility
```

默认 SQLite 演示可在 API 和 Worker 停止后复制 `backend.db` 作为备份；恢复时替换该文件并重新启动 API。备份文件可能包含站点内容和审计证据，不要提交到仓库。

## 本地 Fixture 演示

Fixture 仅绑定 loopback，用于无 key 的确定性演示。需在本地演示用的 API 与 Worker 进程中显式启用 `ALLOW_LOOPBACK`；不要把它当作生产服务。

### 企业事实批量导入

站点工作台的“企业事实”区域提供 CSV 模板下载和批量导入。模板字段为 `subject,predicate,value,unit,source_id,source_locator,visibility,valid_from,valid_until`；单批最多 200 行、文件不超过 1 MB。导入会先完整校验，成功后所有行仍是 `proposed`，不会自动确认或公开；任一行无效时整批回滚。内部资料可在 `source_locator` 中记录文件名和段落/表格定位，只有 HTTP(S) 定位会显示可点击链接。

外部 SEO、来源治理、阀门采购资料和目标市场边界见 [`docs/knowledge-base.md`](docs/knowledge-base.md)。当前 29 条只读 external guidance 可按市场/声明类型查询；Worker 会按采购问题、改稿要求和目标市场选择最多 8 条作为独立的政策/资料边界上下文传给模型，不把它们当企业 Fact。执行器、测试记录、图纸和维护清单属于内部资料完整性启发式，不是外部标准或工程结论；企业规格、证书、价格、交期和市场授权仍须由当前已确认且可公开的工作区事实支持，动态政策及贸易查询入口使用前要重新核验。

终端 A：

```powershell
.venv\Scripts\Activate.ps1
python -m backend.fixture_server --port 8765
```

Fixture 服务自身不读取 `ALLOW_LOOPBACK`。在演示用的 API 与 Worker 进程中分别设置 `$env:ALLOW_LOOPBACK = "true"`。

终端 B（Fixture 模式 API）：

```powershell
.venv\Scripts\Activate.ps1
$env:ALLOW_LOOPBACK = "true"
uvicorn backend.app:app --reload --port 8000
```

终端 C（Worker 使用同一数据库）：

```powershell
.venv\Scripts\Activate.ps1
$env:ALLOW_LOOPBACK = "true"
python -m backend.worker
```

终端 D：运行 Web，步骤同上。Fixture 首页故意缺少 `<title>`，审计预期产生 `TITLE_MISSING`。可在工作台登记 `http://127.0.0.1:8765`，或通过 API 操作：

```powershell
$site = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/api/sites -ContentType 'application/json' -Body (@{ workspace_id = 'demo-workspace'; name = 'local fixture'; origin = 'http://127.0.0.1:8765'; allowed_paths = @('/'); is_synthetic = $true } | ConvertTo-Json)
$run = Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8000/api/sites/$($site.id)/audit-runs?workspace_id=demo-workspace" -ContentType 'application/json' -Body '{}'
do { Start-Sleep -Seconds 1; $run = Invoke-RestMethod "http://127.0.0.1:8000/api/audit-runs/$($run.id)?workspace_id=demo-workspace" } while ($run.status -in @('queued', 'running'))
Invoke-RestMethod "http://127.0.0.1:8000/api/sites/$($site.id)/pages?workspace_id=demo-workspace"
```

第 1 阶段的页面采集流程和历史验证记录见[第 1 阶段状态](docs/phase-1.md)；其中的测试计数和迁移版本不是当前验收结果，应以最近一次命令输出与当前代码为准。
企业事实、采购问题冻结、内容生成和人工审核的操作边界见[第 3 阶段状态](docs/phase-3.md)。

版本化变更、审批 outbox 与发布限制见[第 4 阶段状态](docs/phase-4.md)。审核通过后可排入 outbox；在显式配置隔离本地 Git 仓库时，Worker 会生成可审查的本地分支和 commit。该适配器不 push、不创建远程 PR、不写 CMS，也不代表线上部署成功。

## 内容改稿演示

下面的流程使用仓库内的合成站点。API 与 Worker 必须使用同一数据库；合成站点只供本地演示，不要把合成事实用于真实产品页面。

1. 按前文启动 Fixture、API、Worker 和 Web，并在 API 与 Worker 启动环境中设置 `$env:ALLOW_LOOPBACK = "true"`。
2. 在“站点与审计”登记 `http://127.0.0.1:8765`，将站点标记为合成站点，运行一次采集，并等待任务完成。
3. 在“站点与审计”的企业事实区导入演示用事实，明确标识其为合成数据，设置为可公开并确认。真实业务使用时，应从当前供应商资料导入并核对来源，不能用演示值替代。
4. 在“采购问题”创建或编辑问题集，为问题映射已采集的页面并冻结当前版本。内容任务只能使用当前冻结版本和仍然最新的页面快照。
5. 打开侧栏“内容改稿”，选择站点与冻结版本；将问题和映射页面加入任务，填写改稿要求，选择至少一条当前有效、已确认且可公开的事实，然后创建任务。每个任务最多 5 个问题与页面组合。
6. Worker 会在后台处理任务。刷新任务状态后，检查改稿字段差异、页面快照和事实来源；提交人工审核后，由审核人标识作出通过或退回决定。

无模型凭据时此演示由本地 Fixture gateway 生成确定性草稿，不发起模型网络请求。人工通过只记录审核决定，不会修改 Fixture 或真实网站。

## 验证命令

```powershell
backend/.venv/Scripts/python.exe -m pytest -p no:cacheprovider backend/tests -q
npm --prefix apps/web run build
```

Phase 3 内容任务的专项测试文件及其覆盖边界见[第 3 阶段状态](docs/phase-3.md)。不要用历史测试计数代替当前命令输出。

健康检查由 `/health` 与 `/api/health` 提供；`fixture_available` 会实际探测 `127.0.0.1:FIXTURE_PORT`，不会在 Fixture 未启动时误报可用。页面列表摘要 `/api/sites/{site_id}/pages` 返回规则总数、失败、待复核和未知结果数量。

## 公开站点只读检测

在已获授权的前提下，可登记一个公开 HTTP(S) 站点并运行只读审计；审计只抓取 HTML、robots.txt、sitemap 和有界站内链接，不执行发布或写入。仓库保留了一次 `https://example.com` 的历史检测记录；这不代表该站点当前状态。真实客户站点应先确认授权、采集范围和访问频率，再替换示例域名。

历史授权演示记录（2026-09-28）：job 状态为 `succeeded`，页面 HTTP 状态为 `200`，内容 hash 为 `ff67a9d764d6a2367a187734e697f6a53217db9a21c101d410a113ca871a299d`，共执行 12 条规则，其中 1 条为 `needs_review`。这只是一次只读采样证据，不代表当前线上状态、搜索引擎收录、排名、AI 引用或业务增长。

GitHub 参考项目、许可证核对和选择性借鉴边界见[参考项目选择记录](docs/reference-selection.md)。

## Phase 5/6 交付入口

- [Phase 5 可见性监测状态](docs/phase-5.md)：Provider 能力、原始回答/引用保存、预算和 fixture 边界。
- [Phase 6 评测与交付说明](docs/phase-6.md)：工程门禁、离线评测、ADR、演示脚本和已知限制。
- [Phase 6 实测报告](docs/phase-6-report.md)：本轮测试、两个公开站点的只读采样和未完成验收项。
- [生产验收闸门](docs/production-acceptance.md)：真实 Provider、站点授权、人工评测、备份恢复、镜像、身份、回滚、CRM 和远程发布证据的只读检查。
- [本地 readiness 与备份恢复说明](docs/local-readiness.md)：隔离 Git 发布/回滚、Compose 边界和临时 PostgreSQL 恢复演练。
- [评测结果](evals/artifacts/phase6-evaluation.json) 与 [人工标注格式](evals/annotations/README.md)：合成 fixture 与待人工复核数据明确分开。
- [架构图](docs/architecture.md)、[架构决策记录](docs/adr/) 与 [五分钟演示脚本](docs/demo-script.md)。
- [依赖与许可证边界](docs/licenses.md)、[许可证清单](docs/license-inventory.md) 与 [据实项目条目](docs/resume-entry.md)。


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
