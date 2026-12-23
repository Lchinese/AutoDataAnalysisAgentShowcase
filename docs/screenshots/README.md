# 运行截图说明

本目录为项目实际运行截图，对应根目录 [README](../../README.md) 的「运行演示」一节。测试数据集为 100 行员工薪资与绩效 CSV，由 DeepSeek 驱动 Agent 完成探索性分析与报告生成；界面中的 **AutoDataAgent** 为产品显示名。

| 文件名 | 内容 | 说明 |
| --- | --- | --- |
| `dashboard.png` | Web 仪表盘首页 | 登录后主页，展示数据集 / 分析任务 / 已完成统计与快捷入口 |
| `workflow.png` | 分析工作流执行中 | 上传数据集发起分析后，Agent 按阶段执行并更新进度（前端轮询任务状态） |
| `charts.png` | 可视化分析图表 | 一次完整 EDA 分析产出的箱线图、分布图、相关性热力图等 |
| `report.png` | 分析报告 | 自动生成的执行摘要、关键发现、建议与图表预览 |
| `desktop.png` | Electron 桌面客户端 | 桌面端主界面（顶部显示后端连接状态） |
| `docker.png` | Docker Compose 部署 | `docker compose ps` 输出：backend / frontend / redis 三个服务均处于运行状态 |
