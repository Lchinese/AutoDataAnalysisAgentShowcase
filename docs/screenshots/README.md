# 运行截图说明

本目录为项目实际运行截图（2026-12-24 全流程回归测试产出），对应根目录 [README](../../README.md) 的「运行演示」一节。测试数据集为 100 行员工薪资与绩效 CSV，由 DeepSeek 驱动 Agent 完成探索性分析与报告生成；界面中的 **AutoDataAgent** 为产品显示名。

## Web 端

| 文件名 | 内容 | 说明 |
| --- | --- | --- |
| `dashboard.png` | Web 仪表盘首页 | 登录后主页，展示数据集 / 分析任务 / 已完成统计与快捷入口 |
| `datasets.png` | 数据集管理 | 数据集列表（名称 / 类型 / 大小 / 行数 / 描述 / 操作列），支持搜索过滤与删除二次确认 |
| `dataset_preview.png` | 数据集预览抽屉 | 查看按钮打开右侧抽屉：元数据（行数 / 类别 / 描述）与前 100 行数据表格 |
| `workflow.png` | 分析工作流执行中 | Agent 按「初始化 → 数据加载 → 数据分析 → 报告生成 → 完成」推进，顶部标签显示 WebSocket 实时推送已连接（轮询降级） |
| `preview_confirm.png` | 预览确认（人工介入） | 分析进行到 65% 时暂停：展示预览图表与关键发现，可确认继续或提交修改意见重新生成代码 |
| `charts.png` | 可视化分析图表 | 一次完整 EDA 分析产出的箱线图、类别分布、相关性热力图与数值分布 |
| `report.png` | 分析报告 | 自动生成的执行摘要、关键发现、建议与内嵌图表（整页） |
| `report_export.png` | 报告导出弹窗 | 报告页「生成分析报告」：选择模板与 Markdown / HTML / PDF 格式 |
| `history.png` | 历史记录 | 历史分析任务列表（状态 / 类型 / 时间），可跳转查看报告 |

## Electron 桌面端

| 文件名 | 内容 | 说明 |
| --- | --- | --- |
| `desktop_dashboard.png` | 桌面端仪表盘 | 顶栏实时显示「后端: 运行中」，渲染层与 Web 端共用 |
| `desktop_datasets.png` | 桌面端数据集预览 | 数据集列表与详情抽屉 |
| `desktop_workflow.png` | 桌面端分析进行中 | WebSocket 实时进度推送（30% 数据分析阶段） |
| `desktop_preview_confirm.png` | 桌面端预览确认 | 预览图表与关键发现的人工确认面板 |
| `desktop_charts.png` | 桌面端分析图表 | 完整 EDA 产出的四类图表 |
| `desktop_report.png` | 桌面端分析报告 | 执行摘要 / 关键发现 / 建议整页 |
| `desktop_report_export.png` | 桌面端报告导出 | 报告生成弹窗（模板与格式选择） |
| `desktop_history.png` | 桌面端历史记录 | 历史任务列表与查看报告入口 |
| `desktop_dark.png` | 桌面端暗色主题 | 亮 / 暗主题来回切换后的仪表盘效果 |

## 部署

| 文件名 | 内容 | 说明 |
| --- | --- | --- |
| `docker.png` | Docker Compose 部署 | `docker compose ps` 输出：backend / frontend / redis 三个服务均处于运行状态 |
