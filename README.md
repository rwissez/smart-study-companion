# 湛知（smart-study-companion）

面向教师与学生的本地智慧学伴：把课程要求、教材题库与真实作答，变成可追溯的学情分析与个性化学习方案，并让学生真的在线完成学习任务形成反馈闭环。

三项赛题任务分别对应：

1. **理解学科**：课程要求 → 主题/指标 → 知识点、关系、题目与评分点关联（A）。
2. **理解学生**：原始作答 → 清洗与评分 → 个人/班级统计、诊断、进展、比较（B）。
3. **理解教学**：学情依据 → 六类策略 → 任务组与材料 → 审核发布 → 学习事件回流（C）。

教师与学生各自有独立界面，Agent 通过受控工具读取同一套正式成果，不另建事实来源。

> 从零部署、导入独立评测数据的完整步骤见 [部署与数据准备](docs/交付/部署与数据准备.md)。本文只保留上手所需的最短路径。

## 快速开始

```powershell
# 1. 安装（仓库根目录）
uv sync --locked
cd frontend
npm install
cd ..

# 2. 配置
Copy-Item .env.example .env    # 然后填写模型三要素；不填模型也能先跑规则路径

# 3. 建库
uv run alembic upgrade head

# 4. 启动后端
uv run uvicorn study_companion.main:app --host 127.0.0.1 --port 8000
```

Linux 下把 `Copy-Item .env.example .env` 换成 `cp .env.example .env`，其余命令相同。

另开一个终端启动前端：

```powershell
cd frontend
npm run dev
```

打开 <http://127.0.0.1:5173>，在身份页选择教师或学生。Windows 也可以直接双击 `启动湛知.bat`：它会检查 8000/5173、先执行迁移、再启动两个服务并打开页面；`停止湛知.bat` 只停止本项目的进程。启动器的细节与常见问题见 [快捷启动](docs/快捷启动.md)。

- 健康检查：<http://127.0.0.1:8000/api/v1/health>
- 接口文档：<http://127.0.0.1:8000/api/docs>
- 前端接口清单（已冻结）：[docs/api-surface.md](docs/api-surface.md)

## 技术架构（答辩速查）

这一节给答辩准备用，按“请求从哪里进、数据在哪里落、结论怎么核”三条线说明。更完整的设计依据见 `docs/formal-design/` 和 `docs/交付/设计方案_v2.0.pdf`。

### 1. 分层与模块边界

```text
React/TypeScript 前端
        ↓ HTTP / SSE
FastAPI 路由层（api/）
        ↓
业务模块（knowledge / analysis / recommendation / exports）
        ↓
SQLAlchemy + SQLite（db/、migrations/）
        ↑
后台任务 worker（jobs/）与 Agent 工具（agent/）
```

- `src/study_companion/api/`：路由、会话、权限、错误包络、幂等。
- `src/study_companion/knowledge/`：A 模块，课程知识、教材文本层、关系与审核。
- `src/study_companion/analysis/`：B 模块，清洗、指标、评分、诊断、班级汇总。
- `src/study_companion/recommendation/`：C 模块，策略、任务组、微课堂、审核发布。
- `src/study_companion/agent/`：受控工具循环、事实校验、提示词任务。
- `src/study_companion/exports/`：冻结版本、依赖闭包、ZIP 组装与校验。
- `src/study_companion/pipeline.py`：把 A/B/C 的结果写成正式版本并发布。
- `src/study_companion/contracts/`：跨模块 DTO 与 Schema。

核心原则是单向依赖：A 不读 B，B 不读 C，C 只读 A/B 的正式版本；Agent 不复制业务判断，只通过工具访问业务入口。

### 2. A/B/C/Agent 各自负责什么

| 模块 | 输入 | 核心工作 | 输出 |
|---|---|---|---|
| A 课程知识 | 课程要求 CSV、题目与材料、教材 PDF | 范围计划、文本切片、知识点候选、关系、题目与评分点对齐、独立复核 | `knowledge` 正式版本、候选审核队列 |
| B 学情分析 | A 正式版本、作答记录、评分点 | 清洗、分子分母、掌握状态、错因诊断、班级汇总 | `student_analysis`、`class_analysis` 正式版本 |
| C 学习方案 | B 正式版本、A 知识点与材料 | 六类策略、任务组、活动、微课堂、审核发布 | `plan`、`lesson` 正式版本 |
| Agent | 用户问题、当前会话、受控工具 | 任务路由、工具调用、事实校验、候选准备 | 回答、trace、待确认候选；不直接发布 |

答辩时可以用一句话概括：

> A 决定“教什么”，B 决定“学生现在怎样”，C 决定“下一步怎么教”，Agent 负责把问题接到这几层正式结果上。

### 3. 导入与四步任务链

导入入口是 `POST /api/v1/imports`：

1. `api/routes/imports.py` 接收 `files` 和 `metadata`，按表头/工作表识别六张逻辑表。
2. `library/imports.py` 建导入记录、暂存文件、做缺失与重复检查，需要时返回 `needs_confirmation`。
3. 确认后 `_materialize` 建数据集、目录和快照，并调用 `pipeline.enqueue_after_import`。
4. 后台 `import_process` 按依赖执行 `load → knowledge → analysis → plans`。

三个容易问的点：

- 导入确认回执保留 `job_id`，前端才能直接跳到任务进度；这个字段在 `confirm_import` 返回前被保留。
- 任务状态分三层：执行状态（queued/running/succeeded/failed）、审核状态（draft/needs_review/validated/rejected）、发布状态（unpublished/published/superseded）。
- 任务成功不等于审核通过，也不等于学生可见；正式读取只走 `formal_heads`。

### 4. 版本、证据与导出闭包

正式结果不是“一张会变的表”，而是：

- `versions`：不可变版本和 payload/hash。
- `formal_heads`：当前正式指针。
- `publications`：发布记录。
- `artifact_edges`：带角色的依赖边。
- `evidence_index`：证据引用索引。

发布使用条件更新，版本/代次不匹配就回滚冲突，避免两个任务互相覆盖。

导出不是把数据库表直接打包：

1. 冻结本次运行、节点、案例学生和版本。
2. 计算依赖闭包：方案带学情版本，班级带成员版本，微课堂带正文版本。
3. 读取冻结版本，组装 JSON/CSV。
4. 回读校验文件哈希、JSON 解析、记录引用和 ZIP 完整性。
5. 缺任何必需版本就返回 422，不生成半包。

对应代码主要在 `exports/service.py`，接口在 `api/routes/exports.py`。

### 5. 规则与模型怎么协作

当前实现不是“让模型自由发挥”，而是把任务拆成“规则定值、模型释义、独立复核”：

- 分数、分母、掌握状态、发布状态由规则计算。
- 模型只输出结构化草稿，例如错因解释、教材候选、方案复核、微课堂正文。
- 草稿要过 schema、引用存在性、范围、数学/答案保护检查；失败时保留规则结果并标真实生成方式。
- 模型调用有任务预算和超时，超预算或模型不可用时退回规则，不伪造模型输出。

模型配置和外部授权：

- `MODEL_PROVIDER`、`MODEL_BASE_URL`、`MODEL_NAME`、`MODEL_API_KEY` 在 `.env` 或教师端“模型与外发授权”里配置。
- 远端模型必须显式开启 `ALLOW_EXTERNAL_MODEL_INPUT=true`；本地 loopback 模型不需要。
- 业务任务声明可外发，但 `ModelService` 仍会检查全局授权；未授权时返回 `MODEL_EXTERNAL_NOT_ALLOWED`，不会静默外发。
- 模型失败会在任务/限制里留下原因，不能把失败说成成功。

对应代码：`model_service.py`、`agent/`、`knowledge/*_model.py`、`analysis/diagnosis_model.py`、`recommendation/*_model.py`。

### 6. 当前最终口径

以 `docs/交付/湛知成果包_最终版.zip` 的最终快照为准：

| 项目 | 数值 |
|---|---:|
| 成果包 | 805,265 字节，16 个文件 |
| 学生 / 班级 | 40 名学生、2 个班 |
| 候选知识点 | 237 个（19 validated、218 needs_review） |
| 知识关系 | 12 条 |
| 材料标注 | 57 条 |
| 学生学情 | 80 份当前结果 |
| 班级分析 | 4 份（DC01、DC02 × N01、N02） |
| 方案 | 80 份当前方案、160 个版本、159 个任务组 |
| 微课堂 | 159 份（6 份 model、153 份 rule） |
| 证据 | 799 条，记录引用缺失 0 |
| 自动化测试 | 后端 841 条、前端 82 条 |

口径说明：

- 237 是候选知识点，不等于 237 个已正式通过；正式方案只使用 validated 或教师确认的知识点。
- 364 条诊断中 11 条带模型解释；159 份微课堂中 6 份模型正文，其余为规则模板。
- 答辩时不要把“候选”“待审核”“规则生成”混成“全部正式/全部模型”。

### 7. 答辩常见问题简答

**为什么不全交给模型？**

因为分数、分母、掌握状态和发布状态必须可复现；模型负责语义解释，产物还要独立复核。只靠模型会失去稳定基线。

**怎么防止模型乱说？**

模型只读工具返回的正式版本；输出过 schema、引用、范围、答案保护检查；数字来自工具结果，不能自己改；失败保留限制。

**为什么知识审核还有待审核？**

教材候选先进入教师审核队列，通过后才进入正式知识。237 个是候选，19 个通过复核，218 个待教师确认；这是有意设计，不是静默发布。

**怎么证明结论可追溯？**

每个结论有 metric/finding/record 的 evidence_ref，版本和依赖边写入数据库；导出把依赖闭包一起打包，缺环就 422。

**独立评测怎么准备？**

用六张 CSV 建独立 family，模型和教材 PDF 可选；小样本下会更多出现“证据不足”，系统应明确写限制，而不是硬下结论。

**系统边界是什么？**

本机双端 Web、SQLite、单进程 worker；不是多租户 SaaS，不做账号体系、分布式云部署和模型训练。

## 当前实现状态（如实）

| 能力 | 状态 | 说明 |
|---|---|---|
| 统一导入（CSV/XLSX/PDF 分类、内容寻址存证、待确认） | 已实现 | `POST /imports`，旧 `POST /datasets` 兼容 |
| 数据库统一迁移（main 与 D 双头合并为单 head） | 已实现 | `0001`—`0006`，空库与两个旧头升级均验证 |
| 正式版本与依赖（不可变版本、CAS 发布、依赖边与证据索引） | 已实现 | `versions` / `formal_heads` / `publications` / `artifact_edges` / `artifact_use` / `evidence_index` / `version_compatibility` |
| A：课程知识体系、教材文本层与质量报告 | 已实现（规则路径 + 模型路径） | 指标级知识点、关系、材料关联、覆盖与映射缺口、版本差异与影响集；教材 PDF 的文本层、章节与范围计划、定义句候选、页面级统计与页面来源走规则；配置模型后执行页面语义提取。真实教材端到端未验收 |
| B：学情统计、评分、进展、班级与诊断 | 已实现（规则路径 + 模型评分） | 分指标发布、选择/填空规则评分、进展四分类、掌握程度、错误类型、班级共性与重点关注学生、质量报告、教师评分修订；解答题按评分点两阶段模型评分，未配置模型时保持待复核 |
| C：选题、负担、策略试验与三条发布路径 | 已实现（规则路径 + 模型复核） | 候选评分/难度/指纹/负担/策略试验与刹车/质量报告/教师介入；`system_auto`、`teacher_direct`（`human_confirmed`）、`agent_revision` 均已通。配置模型后增加方案独立复核，每次任务有调用预算，失败时保留规则审核结果 |
| 微课堂（六类组件 schema + 完成事件） | 已实现（规则模板 + 模型生成） | 阅读只记接触、不计分；教师预览可读；配置模型后按知识点与错因生成，超出单次任务预算或模型失败时用规则模板，来源按实际生成方式标注 |
| 学习事件账本（幂等、序号、高水位、组完成触发） | 已实现 | 组完成→局部 B→C→重新发布 |
| 后台任务（入队去重、CAS 领取、租约恢复、取消、一次教师重试） | 已实现 | 单进程 worker，重启可恢复 |
| 导出（冻结闭包、16 文件 ZIP、预检、适用性、学习历史、授权下载） | 已实现 | `POST /runs/{run_id}/exports`、`GET /runs/{run_id}/exports/preflight` |
| 备份/校验/恢复 | 已实现 | `study-companion backup / verify-backup / restore` |
| Agent 对话（受控工具、确认卡、事实校验、工具轨迹） | 已实现（无模型时规则摘要） | 只读工具、候选生成→确认→`agent_revision` 发布、事实校验与 `tool_traces` 已通；语义回答需要模型 |
| Web 教师/学生页面 | 已实现 | `frontend/`：真实 API；方案编辑器、审核、质量、导出预检、确认卡均已对接。截图见 [docs/evidence/ui](docs/evidence/ui) 与 [docs/交付/screenshots](docs/交付/screenshots) |

> 未配置模型时，系统不会伪造模型成果：需要语义的任务返回明确的 `MODEL_NOT_CONFIGURED` 或标注「规则结果/待复核」。哪些功能降级见 [部署与数据准备 §3.4](docs/交付/部署与数据准备.md#34-不配置模型时哪些功能降级)。

## 环境要求

- Python **3.12**（`pyproject.toml` 限定 `>=3.12,<3.13`）、[uv](https://docs.astral.sh/uv/)
- Node.js **22.12 及以上**、npm
- Windows 10/11 或 Linux；macOS 同理。`启动湛知.bat` 只在 Windows 可用
- 默认 SQLite，数据在 `data/`，导出在 `outputs/`

系统 PATH 里的 `python` 不是 3.12 不影响使用；`uv sync` 会按项目要求选择 3.12。本机没有 3.12 时先执行：

```powershell
uv python install 3.12
```

## 配置 `.env`

必须从模板复制：

```powershell
Copy-Item .env.example .env
```

模型三要素是 `MODEL_PROVIDER`、`MODEL_BASE_URL`、`MODEL_NAME`，再加 `MODEL_API_KEY`。要用模型能力，这四项都必须填写。`MODEL_PROVIDER` 必须精确填 `openai_compatible`，接口地址填到 `/v1` 这一层。远端模型还要显式打开 `ALLOW_EXTERNAL_MODEL_INPUT`，本地 `127.0.0.1`/`localhost` 不需要。

也可以启动后在教师端「数据管理」→「模型与外发授权」里配置，设置写入 `data/model-settings.json`，覆盖 `.env` 且不需要重启。`.env` 改完则要重启后端。

只填三要素、不填密钥时，健康检查仍显示 `model_configured=true`，但调用会返回 `MODEL_NOT_CONFIGURED`。没有模型时导入、A 规则知识、B 统计与规则评分、C 规则方案、微课堂规则模板、正式导出都能用；Agent 语义对话与解答题模型评分不可用，部分对象可给规则摘要。

## 数据库：必须先迁移

空库不会自动建表。首次运行、每次升级代码后都要执行：

```powershell
uv run alembic upgrade head
uv run alembic heads
```

`alembic heads` 应为单头 `0006_delivery_backfill`。跳过迁移直接启动，业务接口会因缺表返回 500，后端日志出现 `no such table`。

`启动湛知.bat` 在需要启动后端时会先执行迁移，迁移失败则不启动后端。已有数据库升级前先备份，不要删除 `data/app.sqlite3` 重来。

## 准备数据并导入

仓库只带合成样例 `tests/fixtures/six_tables/`。真实数据、独立评测数据、教材与课标 PDF 都要自己准备；`.env`、`data/`、`outputs/`、`data/model-settings.json`、赛题数据都不随仓库下载。`data/` 在首次迁移时创建，`outputs/` 在首次导出时创建；里面的历史数据库、原始文件与导出包需要另行备份恢复。

六张逻辑表：课程要求、题目与材料、模拟学生、测验节点、作答记录、字段说明。程序按表头识别角色，不看文件名。字段口径、枚举、评分点格式与示例见 [部署与数据准备 §6](docs/交付/部署与数据准备.md#6-六张-csv-的字段口径)。

界面入口：身份页选「教师」→「数据管理」→「数据集」→ 导入方式选「新建独立数据系列」→ 选六张 CSV → 上传。任务链依次执行 `load` → `knowledge` → `analysis` → `plans`，四步都成功才算跑完。

命令行导入（PowerShell，已验证）：

```powershell
$session = Invoke-RestMethod -Method Post `
  -Uri http://127.0.0.1:8000/api/v1/demo-sessions `
  -ContentType 'application/json' `
  -Body (@{ role = 'teacher' } | ConvertTo-Json)
$token = $session.data.session_token

$form = @()
Get-ChildItem tests\fixtures\six_tables\*.csv | ForEach-Object {
  $form += @('-F', "files=@$($_.FullName)")
}
curl.exe -s -X POST http://127.0.0.1:8000/api/v1/imports `
  -H "Authorization: Bearer $token" @form
```

成功时返回 `dataset_id`、`dataset_family_id`、`job_id`、`input_status: "ready"`。不传 `metadata` 时按自动识别处理，同样新建独立 family；旧数据集不会被覆盖。同一份六表重复导入会产生两个数据集，导入前先确认要新建还是补充。

要用 `append_to_family` 往已有系列追加快照，必须同时传 `dataset_family_id` 与 `expected_parent_dataset_id`；界面的「补充到现有系列」目前不带这两个 ID，会被服务端拒绝。独立评测数据请用「新建独立数据系列」。

独立评测数据（10—20 名学生、100—400 条记录）的准备清单、编号闭环检查、模型配置与教材 PDF 的影响，见 [部署与数据准备 §7.4](docs/交付/部署与数据准备.md#74-独立评测数据准备清单)。

## 最短验证

四条命令覆盖后端、前端、导入与导出预检。详细版见 [部署与数据准备 §10](docs/交付/部署与数据准备.md#10-最短验证)。

```powershell
# 1. 健康检查：database_ok=true
curl.exe -s http://127.0.0.1:8000/api/v1/health

# 2. 前端：返回 200
curl.exe -s -o NUL -w "%{http_code}" http://127.0.0.1:5173/

# 3. 导入合成六表：返回 dataset_id 与 job_id
$session = Invoke-RestMethod -Method Post `
  -Uri http://127.0.0.1:8000/api/v1/demo-sessions `
  -ContentType 'application/json' `
  -Body (@{ role = 'teacher' } | ConvertTo-Json)
$token = $session.data.session_token
$form = @()
Get-ChildItem tests\fixtures\six_tables\*.csv | ForEach-Object {
  $form += @('-F', "files=@$($_.FullName)")
}
$receipt = curl.exe -s -X POST http://127.0.0.1:8000/api/v1/imports `
  -H "Authorization: Bearer $token" @form | ConvertFrom-Json

# 4. 导出预检：ready=true（任务跑完后执行）
$ds = $receipt.data.dataset_id
$bound = Invoke-RestMethod -Method Post `
  -Uri http://127.0.0.1:8000/api/v1/demo-sessions `
  -ContentType 'application/json' `
  -Body (@{ role = 'teacher'; dataset_id = $ds } | ConvertTo-Json)
$headers = @{ Authorization = "Bearer $($bound.data.session_token)" }
$runs = Invoke-RestMethod -Uri "http://127.0.0.1:8000/api/v1/datasets/$ds/runs" -Headers $headers
$runId = $runs.data.items[0].run_id
Invoke-RestMethod -Uri "http://127.0.0.1:8000/api/v1/runs/$runId/exports/preflight" -Headers $headers
```

Linux 下健康检查与前端检查分别为 `curl -s http://127.0.0.1:8000/api/v1/health` 与 `curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5173/`。

## 常见失败

| 现象 | 原因与处理 |
|---|---|
| 503 `MODEL_NOT_CONFIGURED` | 三要素没填、`MODEL_PROVIDER` 不是 `openai_compatible`、或密钥无效。补齐配置；`.env` 改完重启后端 |
| 500 `MODEL_EXTERNAL_NOT_ALLOWED` | 远端模型未授权外发。确认合规后打开 `ALLOW_EXTERNAL_MODEL_INPUT` 或界面勾选 |
| 空库接口 500，日志 `no such table` | 没执行迁移。运行 `uv run alembic upgrade head` |
| 跨数据集 403 `FORBIDDEN` | 教师会话已绑定另一个数据集。回身份页重选，或新建绑定该数据集的会话 |
| 导出 422 `EXPORT_INCOMPLETE`，明细含 `PLAN_UNPUBLISHED` | 方案未发布。发布或重新生成方案后再预检，不能绕过预检 |
| 导入 `incomplete` / `needs_confirmation` | 缺表时补齐六表重传；文件角色未定时调用 `/imports/{id}/confirm` 指定角色 |
| 前端能开但请求全失败 | 后端未启动、端口不对或 `VITE_API_BASE_URL` 配错。前端不会回退演示数据 |

更完整的排查表见 [部署与数据准备 §9](docs/交付/部署与数据准备.md#9-常见失败)。

## 常用命令

| 命令 | 作用 |
|---|---|
| `uv run pytest -q` | 后端全量测试（合成数据） |
| `uv run alembic upgrade head` | 迁移到最新 head |
| `uv run alembic heads` | 查看当前 head（应为单头） |
| `uv run study-companion export-contracts` | 导出 JSON Schema / OpenAPI |
| `uv run study-companion backup --out .\backup\2026-11-28` | 停写窗口备份 |
| `uv run study-companion verify-backup .\backup\2026-11-28` | 校验备份 |
| `uv run study-companion restore .\backup\2026-11-28 --target .\restored` | 恢复演练 |
| `cd frontend; npm run typecheck; npm run build; npm test -- --run` | 前端质量门 |

## 目录结构

```text
src/study_companion/
  contracts/       共享契约（base/common/catalog/raw/analysis/plan/events/jobs/chat/views）
  api/             包络、错误、会话、幂等与全部路由
  db/              ORM 模型、版本仓储、证据解析
  jobs/            任务注册表、服务与 worker
  library/         数据集快照、统一导入、文件存证、学习事件账本
  curriculum/      课程目录与题库构建
  knowledge/       A：知识体系构建、读取与质量
  analysis/        B：清洗、统计、评分
  recommendation/  C：六策略、方案、微调、审核发布、微课堂
  agent/           受控工具循环与供应商适配
  exports/         正式成果导出（冻结、序列化、校验）
  maintenance/     备份、校验、恢复
  pipeline.py      把纯函数结果落成正式版本并发布
migrations/        Alembic 迁移（0001—0006）
tests/             后端测试与合成样本
frontend/          React + TypeScript + Vite 双端界面
docs/formal-design/ 设计与验收依据（00—09、视觉规范、决策记录）
docs/api-surface.md 已冻结的 HTTP 接口面
docs/交付/          交付说明、部署与数据准备、截图
docs/evidence/      实际运行证据（环境、测试输出、截图）
```

## 关键约束（实现时严格遵守）

- 原始记录、历史版本、已完成作答一律不改写；评分修订追加，原记录保留。
- 正式读取只走 `formal_heads` 指针；候选、草稿、被拒对象不进正式读取。
- 学生只能读本人；未完成题目不下发答案、解析、评分细则（路由层就裁剪，不靠前端隐藏）。
- 任务成功 ≠ 审核通过 ≠ 已发布：三者分别记录，页面上分别展示。
- 模型失败明确报错或降级为规则结果，并标注生成方式；不用预设文本冒充模型输出。
- 导出只打包冻结的正式版本闭包，不调用模型、不重算业务。

## 已知未完成项

不依赖模型的设计项已全部落地（见 [设计补齐清单](docs/设计补齐清单.md)）。剩下的是需要外部条件才能验收的部分：

1. 真实赛方数据（40 学生 2 班）与真实模型下的验收，需授权环境，当前标记 `not_run`。
2. A 的教材页面语义提取已接入模型；公式核对与关系判断尚未形成可验收能力，真实教材上的效果未验收。课标扫描件与教材公式提取存在已知错误，页码与公式需要人工核对。
3. C 的方案模型独立复核与微课堂模型生成已接入流水线，真实模型下的质量与成本未验收；每次任务有调用预算，超出后按规则结果继续。
4. 解答题按评分点逐项评分依赖模型；未配置模型时保持「待复核」，不给分。
5. Agent 的教学解释、事实组织与回答审查：程序侧事实校验与工具轨迹已完成，语义回答需要模型，真实模型下的效果未验收。
6. 界面「补充到现有系列」尚未收集 family 与父快照，追加导入目前只能用 API 完成。

## 数据与合规

- `.env`、密钥、数据库、原始赛事资料、学生作答原文都不进 Git（见 `.gitignore`）。
- 仓库自带的都是**合成**样例（`tests/fixtures/`），只用于验证机制，不证明真实教学成效。
- 未获授权不向外部模型发送赛事原始材料；`ALLOW_EXTERNAL_MODEL_INPUT` 默认关闭。
