# AutoDataAnalysisAgent · 展示仓库

> 自动化数据分析 Agent —— 毕业设计作品（开发中，2026.03 - 至今）
>
> 源代码仓库暂不公开（毕设保密阶段），本仓库提供功能展示、架构说明与运行演示。

## 一句话介绍

基于 LLM 的自主数据分析 Agent：上传数据后，Agent 自动完成 **数据探索 → 统计分析 → 可视化 → 报告生成** 全流程，无需人工编写脚本。

## 核心特性

- **Agent 内核**：LangChain ReAct 决策 + 六阶段工作流编排，CorrectionChain 对生成代码自动纠错，失败自动重试
- **分析能力**：EDA 探索分析、假设检验、回归预测（Linear / RandomForest / XGBoost / LightGBM），支持 CSV / Excel / JSON / Parquet
- **可视化与报告**：ECharts 交互图表，PDF / HTML / Markdown 多格式报告导出
- **安全执行**：LLM 生成的代码在 Docker 沙箱中隔离运行，限制网络与系统调用
- **认证体系**：JWT 双 Token（Access + Refresh）+ 黑名单机制——登出注销、刷新轮换、改密全局失效
- **多端交付**：FastAPI 后端 + React/TypeScript Web 前端 + Electron 桌面客户端，Docker Compose 一键部署
- **多模型支持**：OpenAI / 通义千问 / 智谱 AI 配置化切换，混合「LLM 生成 / 模板渲染」调度策略 + 空响应自动重试，兼顾质量与稳定性

## 系统架构

```mermaid
flowchart LR
    U[用户] --> FE[React Web 前端]
    U --> ED[Electron 桌面端]
    FE --> API[FastAPI 后端<br/>JWT 双 Token 认证]
    ED --> API
    API --> AG[Agent 编排层]
    AG --> RE[ReAct 决策<br/>六阶段工作流]
    RE --> CC[CorrectionChain<br/>自动纠错 / 重试]
    CC --> SB[Docker 沙箱执行]
    SB --> OUT[EDA · 假设检验 · 回归预测]
    OUT --> VIS[ECharts 可视化]
    OUT --> RPT[PDF / HTML / MD 报告]
    API -. WebSocket 进度推送 .-> FE
    LLM[(OpenAI / 通义 / 智谱)] --> AG
```

更完整的架构说明、六阶段流程、纠错与沙箱机制见 [docs/architecture.md](docs/architecture.md)。

## 文档导航

| 文档 | 内容 |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | 系统架构与核心机制：六阶段工作流、混合 LLM 调度、CorrectionChain、Docker 沙箱、认证安全、部署形态 |
| [docs/evaluation.md](docs/evaluation.md) | 性能评价模型：四层指标体系、AHP 权重确定、消融实验设计与 CPI 综合性能指数 |
| [docs/api.md](docs/api.md) | 后端 API 设计文档：认证 / 数据集 / 分析 / 报告 / 健康检查接口字段与约束 |
| [prompts/](prompts/) | Agent 角色与工作流提示词模板（Prompt 工程实践） |
| [docs/screenshots/](docs/screenshots/) | 运行截图清单（待补充） |

## 量化成果

| 指标 | 结果 |
| --- | --- |
| Token 优化 | 成本降低 90%+ |
| 性能基准测试 | 13/13 通过 |
| 功能测试 | 33/33 通过 |
| Few-shot Prompt 工程 | 代码生成准确率提升至 90%+ |

## 技术栈

`LangChain` `ReAct` `FastAPI` `React` `TypeScript` `Electron` `Docker` `Docker Compose` `SQLite` `WebSocket` `ECharts` `XGBoost / LightGBM`

## 运行演示

> 待补充截图（见 [docs/screenshots](docs/screenshots/)）

<!-- 示例占位，补图后启用：
![Web 仪表盘](docs/screenshots/dashboard.png)
![分析工作流](docs/screenshots/workflow.png)
![分析报告](docs/screenshots/report.png)
-->

## 版本历程（节选）

- **v1.x**（2026-03）：Agent 核心——ReAct 决策、六阶段工作流、CorrectionChain、Docker 沙箱、多模型接入
- **v2.x**（2026-03）：后端全栈——四大业务服务、WebSocket 实时推送、集成测试、Token 优化 90%+
- **v3.x**（2026-03）：React + TypeScript Web 前端
- **v4.x**（2026-07 起）：Electron 桌面端、Docker Compose 部署、输入校验与 Token 黑名单加固

## 说明

- 本项目为毕业设计作品，源代码仓库在答辩前保持私有
- 如需查看代码或现场演示，欢迎通过简历中的联系方式联系本人
