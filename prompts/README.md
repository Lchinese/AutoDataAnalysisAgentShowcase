# Prompts · 提示词模板

本目录收录 Agent 运行时使用的提示词模板（节选）。所有模板为 Markdown + Jinja2 变量，与代码分离管理，便于版本化、评审与迭代。

> 仅用于给 AI 编码助手用的 `coding_assistant.md` 不属于运行时提示词，未收录。

## 目录结构

| 文件 | 作用 | 使用的 LLM 环节 |
| --- | --- | --- |
| `data_analyst.md` | 数据分析师 Agent 的角色设定、六阶段职责、安全限制与输出规范 | Agent 人设（系统 Prompt） |
| `workflow/intent_recognition.md` | 理解用户查询，产出结构化分析计划（类型 / 目标 / 指标 / 步骤） | 阶段 1：意图识别（短 Prompt） |
| `workflow/data_profiling.md` | 基于真实数据元数据评估数据质量与处理建议 | 阶段 2：数据探查（短 Prompt） |
| `workflow/code_generation.md` | 把分析计划转成可执行 Python 脚本（模板不可用时的回退） | 阶段 3：代码生成（回退路径） |
| `workflow/execution_control.md` | 评估执行结果、判断是否继续全量执行 | 阶段 4：测试执行评估 |
| `workflow/reporting.md` | 汇总分析结果，生成结构化报告 | 阶段 6：报告生成 |
| `correction/analyze_error.md` | 对失败代码与报错做根因分析 | CorrectionChain 第 1 步 |
| `correction/regenerate_code.md` | 根据错误分析重写并修正代码 | CorrectionChain 第 2 步 |

## 设计要点

- **角色分离**：Agent 人设（`data_analyst.md`）与阶段任务（`workflow/*.md`、`correction/*.md`）拆开，避免一个超长 Prompt 承担所有职责；
- **输入显式化**：每个模板用 Jinja2 变量注入结构化输入（如 `{{analysis_plan}}`、`{{dataset_info}}`、`{{code}}`、`{{error}}`），减少模型自由发挥；
- **输出可解析**：多数阶段要求返回 JSON（由 `SimpleOutputParser` 解析），解析失败时由代码侧降级，而不是让流程中断；
- **安全写入 Prompt**：在角色与阶段模板中明确禁止网络访问、越权文件访问、执行系统命令，并限定可用库与资源上限，与 Docker 沙箱的资源/网络限制形成双重防线；
- **混合调度**：代码骨架与报告结构优先用模板生成，LLM 只负责意图理解、质量解读与摘要/建议润色，控制 Token 成本与输出稳定性。

完整机制见 [../docs/architecture.md](../docs/architecture.md)。
