# AutoDataAnalysisAgent · 展示仓库

> 自动化数据分析 Agent —— 毕业设计作品（2026.03 - 至今）
>
> 源代码仓库暂不公开（毕设保密阶段），本仓库提供功能展示、架构说明与运行演示。

## 一句话介绍

基于 LLM 的自主数据分析 Agent：上传数据后，Agent 自动完成 **数据探索 → 统计分析 → 可视化 → 报告生成** 全流程，无需人工编写脚本。

## 运行演示

> 以下截图均由项目实际运行产出：测试数据集为 100 行员工薪资与绩效 CSV，由 DeepSeek 驱动 Agent 完成探索性分析与报告生成。界面中的 **AutoDataAgent** 为产品显示名。

### Web 仪表盘

<img src="docs/screenshots/dashboard.png" alt="Web 仪表盘" width="820" />

### 分析工作流执行中

发起分析后，Agent 按「初始化 → 数据加载 → 数据分析 → 报告生成 → 完成」推进并更新进度。

<img src="docs/screenshots/workflow.png" alt="分析工作流执行中" width="720" />

### 可视化图表

一次完整 EDA 分析产出的箱线图、类别分布、相关性热力图与数值分布。

<img src="docs/screenshots/charts.png" alt="可视化图表" width="680" />

### 分析报告

自动汇总的执行摘要、关键发现与建议，并内嵌上述图表。

<img src="docs/screenshots/report.png" alt="分析报告" width="680" />

### Electron 桌面客户端

顶栏实时显示后端连接状态，渲染层与 Web 端共用。

<img src="docs/screenshots/desktop.png" alt="Electron 桌面客户端" width="820" />

### Docker Compose 部署

`docker compose ps` 显示 backend / frontend / redis 三个服务运行中。

<img src="docs/screenshots/docker.png" alt="Docker Compose 部署" width="100%" />

## 核心特性

- **Agent 内核**：LangChain LLM 调用链（Jinja2 Prompt + 结构化输出解析）+ 六阶段工作流状态机；CorrectionChain 对生成代码自动纠错，失败自动重试
- **分析能力**：EDA 探索分析、假设检验、回归预测（Linear / RandomForest / XGBoost / LightGBM），支持 CSV / Excel / JSON / Parquet
- **可视化与报告**：Agent 生成的 Python 脚本产出 matplotlib / seaborn 图表（箱线图、分布图、相关性热力图等，PNG 静态托管），流水线汇总为结构化分析报告（执行摘要 / 关键发现 / 建议）；报告导出接口（PDF / HTML / Markdown）当前为占位实现，界面报告来自工作流输出
- **安全执行**：LLM 生成的代码按沙箱策略隔离运行（Docker 容器内无网络 / 2GB 内存 / 2 CPU / 超时强杀）；Docker daemon 不可用或处于容器内时自动降级本地执行并保留超时保护
- **认证体系**：JWT 双 Token（Access + Refresh）+ 黑名单机制——登出注销、刷新轮换、改密全局失效
- **多端交付**：FastAPI 后端 + React/TypeScript Web 前端 + Electron 桌面客户端，Docker Compose 一键部署
- **多模型支持**：OpenAI / 通义千问 / 智谱 AI / DeepSeek 配置化切换，混合「LLM 生成 / 模板渲染」调度策略 + 空响应自动重试，兼顾质量与稳定性

## 系统架构

```mermaid
flowchart LR
    U[用户] --> FE[React Web 前端]
    U --> ED[Electron 桌面端]
    FE --> API[FastAPI 后端<br/>JWT 双 Token 认证]
    ED --> API
    API --> AG[Agent 编排层]
    AG --> WF[WorkflowChain<br/>六阶段工作流]
    WF --> CC[CorrectionChain<br/>自动纠错 / 重试]
    CC --> SB[沙箱执行<br/>Docker / 本地兜底]
    SB --> OUT[EDA · 假设检验 · 回归预测]
    OUT --> VIS[图表生成<br/>matplotlib / seaborn PNG]
    OUT --> RPT[结构化分析报告]
    API -. 任务进度轮询 .-> FE
    LLM[(OpenAI / 通义 / 智谱 / DeepSeek)] --> AG
```

更完整的架构说明、六阶段流程、纠错与沙箱机制见 [docs/architecture.md](docs/architecture.md)。

## 文档导航

| 文档 | 内容 |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | 系统架构与核心机制：六阶段工作流、混合 LLM 调度、CorrectionChain、沙箱执行、认证安全、部署形态与当前边界 |
| [docs/evaluation.md](docs/evaluation.md) | 性能评价模型：五维度 / 四层指标体系、AHP 权重确定、消融实验设计与 CPI 综合性能指数 |
| [docs/api.md](docs/api.md) | 后端 API 文档：认证 / 数据集 / 分析任务 / 报告 / WebSocket / 健康检查与图表服务（含实现状态说明） |
| [docs/screenshots/](docs/screenshots/) | 运行截图说明：仪表盘、分析工作流、可视化图表、分析报告、桌面端、Docker 部署 |
| [prompts/](prompts/) | Agent 角色与工作流提示词模板（Prompt 工程实践） |

## 目录结构

```
AutoDataAnalysisAgentShowcase/
├── README.md              # 项目总览：特性、运行演示、架构与文档导航
├── docs/
│   ├── architecture.md    # 系统架构与核心机制
│   ├── evaluation.md      # 性能评价模型（指标体系 / AHP / 消融实验 / CPI）
│   ├── api.md             # 后端 API 接口文档
│   └── screenshots/       # 项目实际运行截图与说明
└── prompts/               # Agent 提示词模板（节选）
```

## 量化成果

| 指标 | 结果 |
| --- | --- |
| Token 优化 | 成本降低 90%+ |
| 性能基准测试 | 13/13 通过 |
| 功能测试 | 33/33 通过 |
| Few-shot Prompt 工程 | 代码生成准确率提升至 90%+ |

## 技术栈

`LangChain` `Jinja2` `FastAPI` `Pydantic` `React` `TypeScript` `Ant Design` `Zustand` `Electron` `Docker` `Docker Compose` `SQLite` `matplotlib / seaborn` `XGBoost / LightGBM` `JWT`

## 版本历程（节选）

- **v1.x**（2026-03）：Agent 核心——WorkflowChain 编排、六阶段工作流、CorrectionChain、Docker 沙箱、多模型接入
- **v2.x**（2026-03）：后端全栈——四大业务服务、WebSocket 端点（鉴权 / 心跳 / 连接管理）、集成测试、Token 优化 90%+
- **v3.x**（2026-03）：React + TypeScript Web 前端
- **v4.x**（2026-07 起）：Electron 桌面端、Docker Compose 部署、输入校验与 Token 黑名单加固

## 说明

- 本项目为毕业设计作品，源代码仓库在答辩前保持私有
- 如需查看代码或现场演示，欢迎通过简历中的联系方式联系本人
- 当前已知边界（WebSocket 推送接线、沙箱执行路径、报告多格式导出等）见 [docs/architecture.md](docs/architecture.md#12-当前边界与后续演进)
