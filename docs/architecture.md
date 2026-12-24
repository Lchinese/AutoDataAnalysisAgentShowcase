# 系统架构与核心机制

> 本文档面向展示与答辩，说明 AutoDataAnalysisAgent 的整体架构、Agent 工作流、自动纠错、沙箱执行、认证安全与部署方式。
> 对应源码仓库在答辩前保持私有，本文档只描述设计与机制，不含完整源码。

## 1. 设计目标

传统数据分析依赖人工编写脚本：取数、清洗、EDA、建模、画图、写报告各自割裂。本项目用 LLM 构建自主分析 Agent，目标是把「探索 → 分析 → 可视化 → 报告」串成一条自动流水线，同时满足三个工程约束：

- **可靠**：LLM 输出不稳定，必须用模板与降级策略兜底，不能因为一次解析失败让整条流程崩掉
- **安全**：LLM 生成的代码不可信，必须在隔离沙箱中执行，限制网络、内存、CPU 与执行时长
- **可交付**：同时支持 Web 前端与 Electron 桌面端，Docker Compose 一键部署

## 2. 总体架构

```
┌────────────────────────── 接入层 ──────────────────────────┐
│  React Web 前端（Ant Design 6 + Zustand 状态管理）         │
│  Electron 桌面客户端（复用 Web 渲染层 + 本地后端管理）       │
└──────────────────────┬────────────────────────────────────┘
                       │ REST /api/v1 + WebSocket 端点
┌──────────────────────▼────────────────────────────────────┐
│              FastAPI 后端（分层：路由 → 服务 → 仓储）         │
│  认证 / 数据集 / 分析任务 / 报告   │  JWT 双 Token + 黑名单   │
│  中间件：请求日志 · snake_case ↔ camelCase 字段自动转换       │
└──────────────────────┬────────────────────────────────────┘
                       │
┌──────────────────────▼────────────────────────────────────┐
│                     Agent 编排层                          │
│  WorkflowOrchestrator（六阶段状态机 + 进度回调）             │
│   ├─ WorkflowChain   各阶段 LLM Chain（Jinja2 Prompt 模板）  │
│   ├─ CorrectionChain 错误分析 → 代码重生成（最多 3 次）       │
│   └─ Tools           DataLoader / CodeExecutor /           │
│                      StatisticalAnalysis / Visualizer      │
└──────────────────────┬────────────────────────────────────┘
                       │
┌──────────────────────▼────────────────────────────────────┐
│        执行环境：Docker 沙箱（python:3.10-slim）            │
│        无网络 · 2GB 内存 · 2 CPU · 超时强杀 · 容器即用即毁    │
└───────────────────────────────────────────────────────────┘
        LLM 提供商：OpenAI / 通义千问 / 智谱 / DeepSeek（配置化切换）
```

## 3. Agent 内核：六阶段工作流

`WorkflowOrchestrator.start_analysis()` 是唯一入口，按固定阶段推进，并在每个阶段通过 `progress_callback` 上报进度（30% → 40% → 50% → 60% → 75% → 80% → 90% → 100%）。

```mermaid
flowchart TD
    A[用户查询 + 数据集] --> B[1 意图识别]
    B --> C[2 数据探查]
    C --> D[3 代码生成 - 测试模式]
    D --> E[4 测试执行 60s]
    E -->|成功| G[5 代码生成 - 全量模式]
    E -->|失败| F[CorrectionChain<br/>错误分析 → 重新生成代码]
    F -->|≤3 次重试| E
    E -->|修正后成功| G
    G --> H[全量执行 300s]
    H --> I[6 报告生成]
    I --> J[返回结果 + 图表 + 报告]
```

| 阶段 | 核心动作 | LLM 参与方式 | 失败兜底 |
| --- | --- | --- | --- |
| 1 意图识别 | 解析查询 → 分析计划（类型 / 目标 / 指标 / 可视化建议） | 短 Prompt，`intent_recognition.md` | 非 JSON 或异常时使用默认 EDA 计划，流程继续 |
| 2 数据探查 | `DataLoader` 读取真实元数据（shape / columns / dtypes / head） | 短 Prompt，`data_profiling.md` 生成质量评估 | LLM 失败时用元数据构造基础探查结果 |
| 3 代码生成 | 按分析计划生成 Python 分析脚本，分测试 / 全量两轮 | 模板优先，模板不可用时回退 `code_generation.md` | 模板或 LLM 都失败时返回最小可用脚本 |
| 4 测试执行 | 沙箱中试跑，验证脚本可运行并产出结果 | 执行后可由 `execution_control.md` 评估 | 失败进入 CorrectionChain 自动修正 |
| 5 全量执行 | 用同一计划生成并执行全量分析脚本（超时 300s） | 同阶段 3 | 执行失败直接终止并上报阶段与错误 |
| 6 报告生成 | 模板提取结构化发现与建议，再用短 Prompt 让 LLM 润色摘要与建议 | 仅摘要/建议段落调用 LLM | LLM 失败回退纯模板报告 |

### 3.1 混合 LLM 调度策略

LLM 用于「适合生成语言」的环节（意图理解、质量解读、报告摘要），而对确定性要求高的环节（代码骨架、图表生成、结果汇总）优先使用模板。具体体现：

- **代码生成模板优先**：EDA 场景由 `_generate_eda_template()` 直接产出带中文字体处理、缺失值统计、分布图 / 箱线图 / 相关性热力图 / 分类分布的完整脚本，不消耗 Token；
- **报告生成两段式**：先由模板从分析结果中提取数据规模、变量类型、缺失值、变异系数等客观事实，再由短 Prompt 交给 LLM 生成摘要与 3–5 条具体建议；
- **JSON 解析降级**：所有阶段带 `SimpleOutputParser`，解析失败或返回非 JSON 时走各阶段自己的降级分支，而不是抛错中断；
- **空响应重试**：`BaseAgent.invoke()` 检测到 LLM 返回空内容时按指数退避重试（默认最多 5 次，初始 2s、倍率 2.0），应对 GLM-5 等模型的偶发空响应。

这套策略直接对应了「Token 优化降本 90%+」：长 Prompt 与代码生成不再走 LLM，只保留短 Prompt 的语义环节。

### 3.2 CorrectionChain：自动纠错

测试执行失败时，`_attempt_correction()` 调用 `CorrectionChain.attempt_correction()`：

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant C as CorrectionChain
    participant L as LLM
    O->>C: code + error_message
    C->>L: analyze_error.md（代码 + 报错 + 上下文）
    L-->>C: 错误类型 / 根因 / 修复建议
    C->>L: regenerate_code.md（原代码 + 错误分析 + 数据集信息）
    L-->>C: 修正后的代码
    alt 代码为空或调用异常
        C->>C: 递归重试（attempt + 1）
    end
    C-->>O: corrected_code + attempts_used
    O->>O: 重新执行测试，通过才进入全量阶段
```

- 最大修正次数 `max_correction_attempts` 默认 3，可在 Agent 配置中调整；
- 修正后仍失败则工作流终止，并返回失败阶段与错误信息，不会带着错误脚本进入全量执行。

## 4. 安全执行：Docker 沙箱

`CodeExecutor` 负责执行 LLM 生成的代码，容器配置如下：

| 约束 | 取值 | 说明 |
| --- | --- | --- |
| 镜像 | `autodata-sandbox:latest` | 由 `Dockerfile.sandbox` 构建（Python 3.12-slim + pandas / numpy / scipy / scikit-learn / xgboost / lightgbm / matplotlib / seaborn / openpyxl / pyarrow + 文泉驿字体） |
| 网络 | `network_disabled=True` | 容器内无网络访问 |
| 内存 | `mem_limit=2g` | 防止内存耗尽 |
| CPU | `nano_cpus = 2.0 × 1e9` | 限制为 2 核 |
| 超时 | 测试 60s / 全量 300s | 超时即停止并强制删除容器 |
| 挂载 | 仅会话工作空间 → `/workspace` | 数据集复制到 `workspace/data`，图表输出到 `workspace/output/charts` |
| 生命周期 | 每次执行后 `remove(force=True)` | 容器即用即毁，异常路径也在 `finally` 中清理 |

执行脚本由 CodeExecutor 统一包装：固定工作目录、非交互式 Matplotlib 后端、注入 `dataset_path` 变量，并把 LLM 代码包进「用户代码开始 / 结束」标记之间，便于审计。若运行环境本身在容器内（无法 Docker-in-Docker）或 Docker daemon 不可用，自动降级为本地子进程执行并保留超时 / 取消终止保护，结果中以 `execution_mode` 标记实际执行模式（`docker` / `local`），保证开发环境可用。

## 5. 认证与安全体系

- **JWT 双 Token**：Access Token 短期访问 + Refresh Token 刷新轮换；
- **Token 黑名单**（内存级，无需 Redis，覆盖 Web / Desktop / Docker 三种部署模式）：
  - 以 `SHA-256(token)` 摘要为键，内存中不保存明文 Token；
  - 记录 Token 过期时间，条目随 Token 自然过期自动清理；
  - 支持三种失效场景：用户登出注销、Refresh 轮换后旧令牌失效、修改密码后全部旧令牌失效；
  - 读写加线程锁，保证并发安全；
- **密码存储**：BCrypt 哈希，注册接口校验密码长度（最少 8 位）；
- **字段命名隔离**：后端 Python 统一 `snake_case`，中间件在响应/请求边界自动转换为前端 `camelCase`，业务代码不手写两种命名；
- **数据本地化**：默认 SQLite 本地存储，数据集与生成图表保存在本地目录，数据不外传第三方分析平台。

## 6. 后端服务分层

严格遵循「路由不写业务、服务不碰 HTTP、仓储只做数据」：

```
Src/Backend/
├── api/v1/routes/        # auth / datasets / analysis / reports（参数校验 + 调度 Service）
├── api/v1/schemas/       # Pydantic 请求/响应模型
├── services/             # auth_service / data_service / analysis_service / report_service
├── repositories/         # user_repo / dataset_repo（SQLAlchemy 2.x 异步 ORM）
├── core/                 # config / database / security / exceptions / token_blacklist
├── middleware/           # logging / case_conversion
└── websocket/            # manager / handlers / endpoints（连接管理与消息处理）
```

主要接口（完整字段见 [api.md](api.md)）：

| 模块 | 路径前缀 | 能力 |
| --- | --- | --- |
| 认证 | `/api/v1/auth` | 注册、登录、刷新 Token、当前用户、修改密码、登出、注销账号 |
| 数据集 | `/api/v1/datasets` | 创建 / 上传、列表、详情、更新、预览、删除 |
| 分析 | `/api/v1/analysis` | 创建 EDA / 假设检验 / 预测模型任务，任务列表 / 状态查询，取消与删除任务 |
| 报告 | `/api/v1/reports` | 报告生成、查询、下载（Markdown / HTML / PDF） |

统一响应格式 `{success, message, data, meta}`，错误响应 `{success, error:{code, message, details}}`；分析进度由前端订阅 `/ws/analysis` WebSocket 实时推送（`progress_update` / `preview_ready` 等），同时保留 `GET /api/v1/analysis/tasks/{task_id}` 轮询降级；预览确认通过 `POST /api/v1/analysis/tasks/{task_id}/confirm` 或 WebSocket `user_action` 回传。

## 7. 前端与桌面端

- **Web 前端**（React + TypeScript + Vite）：Ant Design 6 组件、Zustand 状态管理（`authStore` / `analysisStore` / 主题 store），按功能模块组织 `features/`（dashboard / dataset / analysis / report / history / auth / help），支持亮/暗主题（`useTheme` 模块级 store 全局共享）；图表以服务端 matplotlib / seaborn 生成的 PNG 呈现（经 `/charts/{session_id}/{filename}` 访问）；
- **Electron 桌面端**：主进程负责窗口与本地后端管理（自动探测 8000 端口，Docker 后端已运行则直接复用），preload 提供安全 IPC 桥接，渲染进程复用 Web 页面（`features`）与 `services` / `stores` / `types` / `hooks` / `config`，通过 `electron-builder` 打包为 `.exe`。

## 8. 部署形态

```mermaid
flowchart LR
    subgraph Docker Compose
        FE[Nginx 静态托管 :3000<br/>反向代理 /api]
        BE[FastAPI 后端 :8000]
        R[(Redis :6379)]
        FE --> BE --> R
    end
    B[(SQLite Volume)] --- BE
    L[Logs Volume] --- BE
    DSK[Electron 桌面端<br/>electron-builder .exe] -. 可选直连 .-> BE
```

- Web 前端以静态构建产物由 Nginx 托管并代理 `/api`；后端代码通过 Volume 挂载，修改后重启容器即可生效；
- 本地开发也支持 `uv sync` + `python -m Src.Backend.main` + `npm run dev` 的方式；
- 启动脚本 `Scripts/start.ps1` 串联「Docker 服务启动 → 等待后端就绪 → 清理 5173 端口旧进程 → 启动桌面端」。

## 9. 提示词工程

提示词与代码分离，统一放在 `Prompts/` 下，采用 Markdown + Jinja2 变量：

```
Prompts/
├── data_analyst.md          # 数据分析师 Agent 角色设定与六阶段职责
├── workflow/                # 各阶段模板
│   ├── intent_recognition.md
│   ├── data_profiling.md
│   ├── code_generation.md
│   ├── execution_control.md
│   └── reporting.md
└── correction/              # 纠错模板
    ├── analyze_error.md
    └── regenerate_code.md
```

展示仓库只收录了与 Agent 运行相关的模板，节选见 [../prompts/](../prompts/)。每个模板包含：角色设定、能力范围、输入信息（Jinja2 变量）、工作流程、输出格式与示例；安全限制（禁止网络/文件系统访问、库白名单、资源上限）也直接写入 Prompt，与沙箱约束形成双重防线。

## 10. 性能评价体系

系统配套了完整的效果评价方案，见 [evaluation.md](evaluation.md)：四层指标体系（维度 → 子维度 → 指标 → 子指标）覆盖五个维度（D1 数据安全与沙箱隔离、D2 分析自动化程度、D3 分析质量与准确性、D4 系统性能与 LLM 效率、D5 成本效益），采用 AHP 层次分析法确定权重，并设计消融实验（w/o CorrectionChain、w/o 六阶段流水线、w/o 沙箱、w/o 模板策略、纯 LLM 基线）与综合性能指数 CPI，用于量化验证各核心机制的真实贡献。

## 11. 工程化与测试

- 测试：`Tests/` 覆盖 Agent 核心、后端服务、中间件字段转换、Token 黑名单、任务取消、输入校验与集成测试；
- 规范：`ruff`（E/F/I 规则）代码检查、`black` 格式化、`mypy` 类型检查；
- 日志：`logging` 分级输出，`Logs/` 下 app / error / access / agent 分析日志分离，单文件 100MB 自动轮转、保留 7 份并 gzip 压缩；
- 依赖管理：后端使用 `uv`（`pyproject.toml` + `uv.lock`），前端/桌面端使用 npm。

## 12. 当前边界与后续演进

为保证展示内容与代码一致，以下为当前实现状态与已知边界：

- 认证、数据集、分析（EDA / 假设检验 / 预测建模、预览确认、取消）、报告生成（Markdown / HTML / PDF）、WebSocket 实时进度与前端页面均为已实现主链路；
- Docker 沙箱默认镜像为 `autodata-sandbox:latest`（由 `Dockerfile.sandbox` 构建，预装数据分析依赖与中文字体）；若镜像未构建且 Docker daemon 不可用，自动降级为本地子进程执行，结果中以 `execution_mode` 标记 `docker` / `local`（展示截图为本地执行模式产出）；
- 静态 `import` 白名单已拦截常见网络 / 系统调用，极端动态拼接混淆仍可能绕过，彻底防护需运行时审计钩子（见项目 README 沙箱说明）；
- 评价体系中的部分自动化指标（如报告幻觉率 LLM 抽取比对、KV Cache 字段可得性）按 [evaluation.md](evaluation.md) 第 8 节方案在实验后处理阶段执行，不进入运行时主链路。
