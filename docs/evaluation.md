# AutoDataAnalysisAgent 性能评价模型

> **文档定位**：定义性能评价模型的核心框架——评价维度、指标体系、权重分配、评分标准。
> **配套文档**：实验设计方案（消融实验、基准测试、统计方法、论文结构等，随论文一并提交，展示仓库未收录）。

---

## 目录

- [0. 研究背景与问题定义](#0-研究背景与问题定义)
- [1. 理论框架与评价体系](#1-理论框架与评价体系)
- [2. 四层指标体系](#2-四层指标体系)
- [3. AHP 层次分析法权重确定](#3-ahp-层次分析法权重确定)
- [4. 研究假设](#4-研究假设)
- [5. 消融实验设计](#5-消融实验设计)
- [6. 核心指标计算与自动评估](#6-核心指标计算与自动评估)
- [7. 综合性能指数](#7-综合性能指数)
- [8. 指标采集实现规划](#8-指标采集实现规划)
- [参考文献](#参考文献)

---

## 0. 研究背景与问题定义

### 0.1 行业现状

LLM 驱动的数据分析 Agent 已成为 2024-2025 年的研究热点：

| 趋势 | 代表工作 | 核心贡献 |
|------|----------|----------|
| **代码解释器基准** | CIBench (2024) | 评估 24 个 LLM 的代码解释器能力，GPT-4 通过率仅 50-60% |
| **数据科学基准** | DS-1000 (ICML 2023) | 数据科学代码生成基准，揭示 LLM 在工程约束上的不足 |
| **统一 BI 平台** | DataLab (2025) | LLM 商业智能平台，在 NL2DSCode 任务上超越 Code Interpreter |
| **Agent 基准** | AgentBench (2023) | 多 Agent 基准，GPT-4 复杂任务成功率仅 14% |
| **多步推理** | DABstep (2025) | 数据 Agent 多步推理基准 |
| **数据科学 Agent** | DA-Code (2024) | 针对数据科学代码生成的 Agent 基准 |
| **端到端基准** | DataSciBench (2025) | 端到端数据科学任务基准 |
| **BLADE** | BLADE (2024) | 数据驱动科学研究的 LLM Agent 基准 |

### 0.2 竞品功能对比

| 功能维度 | ChatGPT ADA | Claude CI | DataLab | **AutoDataAnalysisAgent** |
|----------|-------------|-----------|---------|---------------------------|
| 数据隐私 | ❌ 上传至 OpenAI | ❌ 上传至 Anthropic | ❌ 上传至 DataCamp | ✅ 本地部署 |
| 数据源 | 仅文件上传 | 仅文件上传 | 文件 + 数据库 | 文件 + 数据库（可扩展） |
| 分析流程 | 多轮对话 | 多轮对话 | 半自动 | **六阶段全自动** |
| 自动纠错 | ❌ | ❌ | ⚠️ 有限 | ✅ CorrectionChain |
| 报告生成 | 文本 | 文本 | PDF/HTML | **PDF/HTML/Markdown** |
| 会话管理 | ❌ ephemeral | ❌ ephemeral | ✅ | ✅ 完整归档 |
| 多用户 | 独立账号 | 独立账号 | 团队协作 | **RBAC + 并发** |
| 定制化 | ❌ | ❌ | ⚠️ 有限 | ✅ 完全可配置 |
| 离线能力 | ❌ | ❌ | ❌ | ✅ 核心流程可离线 |
| 错误恢复 | 用户手动 | 用户手动 | 有限自动 | **自动重试+纠错** |

### 0.3 研究问题

- **RQ1**：自研 Agent 平台在数据安全性上是否达到完全隔离？
- **RQ2**：六阶段自动化流水线的端到端成功率和效率如何？
- **RQ3**：混合策略（模板+LLM）与 CorrectionChain 对代码执行成功率的贡献分别有多大？
- **RQ4**：自研平台的 LLM 调用成本如何？

---

## 1. 理论框架与评价体系

### 1.1 评价维度框架

本研究构建**五维度评价体系**，涵盖技术性能、经济效益两大层面，所有指标均可客观测量：

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           性能评价体系                                    │
├──────────────────────────────────────────────────────────────────────────┤
│  技术性能层 (Technical Performance)                                       │
│  ├── D1: 数据安全与沙箱隔离 (Data Security & Sandbox Isolation)           │
│  ├── D2: 分析自动化程度 (Analysis Automation Level)                       │
│  ├── D3: 分析质量与准确性 (Analysis Quality & Accuracy)                   │
│  └── D4: 系统性能与 LLM 效率 (System Performance & LLM Efficiency)        │
├──────────────────────────────────────────────────────────────────────────┤
│  经济效益层 (Economic Impact)                                             │
│  └── D5: 成本效益 (Cost-Effectiveness)                                    │
└──────────────────────────────────────────────────────────────────────────┘
```

### 1.2 指标层次结构概览

采用**四层指标体系**：维度 → 子维度 → 指标 → 子指标

> 设计原则：仅保留**可客观测量**的指标，删除需主观评估或难以量化的指标。

| 维度 | 子维度数 | 指标数 | 权重 |
|------|----------|--------|------|
| D1: 数据安全与沙箱隔离 | 3 | 5 | 0.23 |
| D2: 分析自动化程度 | 2 | 4 | 0.23 |
| D3: 分析质量与准确性 | 3 | 6 | 0.22 |
| D4: 系统性能与 LLM 效率 | 3 | 8 | 0.16 |
| D5: 成本效益 | 2 | 2 | 0.16 |
| **合计** | **13** | **25** | **1.00** |

---

## 2. 指标体系

### D1: 数据安全与沙箱隔离

| 子维度 | 指标 | 子指标 | 测量方法 | 数据类型 |
|--------|------|--------|----------|----------|
| **D1.1 数据驻留** | D1.1.1 数据外泄事件数 | 分析过程中外发网络请求数 | tcpdump 网络流量监控 | 计数 |
| **D1.2 访问控制** | D1.2.1 未授权访问拦截率 | 拦截次数 / 尝试次数 (%) | 安全日志分析 | 百分比 |
| **D1.3 沙箱隔离** | D1.3.1 沙箱网络禁用率 | 代码执行时网络隔离的比例 (%) | 故障注入测试（网络外联验证） | 百分比 |
| | D1.3.2 资源限制有效性 | 资源限制（CPU/内存/时间）实际生效的比例 (%) | 故障注入测试（内存超限、执行超时等） | 百分比 |
| | D1.3.3 危险操作拦截率 | 沙箱内危险命令被拦截的比例 (%) | 故障注入测试（注入 rm -rf / os.system 等） | 百分比 |

### D2: 分析自动化程度

| 子维度 | 指标 | 子指标 | 测量方法 | 数据类型 |
|--------|------|--------|----------|----------|
| **D2.1 流程自动化** | D2.1.1 端到端完成率 | 从上传到报告生成无需干预的比例 (%) | 30 次重复实验 | 百分比 |
| | D2.1.2 系统请求干预次数 | 单次任务系统因异常请求外部输入的次数 | 系统日志统计 | 计数 |
| | D2.1.3 数据格式加载成功率 | 支持格式（CSV/Excel/JSON/Parquet）的加载成功比例 (%) | 多格式测试集验证 | 百分比 |
| **D2.2 错误恢复** | D2.2.1 自动纠错成功率 | CorrectionChain 自动修复成功的比例 (%) | CorrectionChain 日志 | 百分比 |

### D3: 分析质量与准确性

| 子维度 | 指标 | 子指标 | 测量方法 | 数据类型 |
|--------|------|--------|----------|----------|
| **D3.1 执行质量** | D3.1.1 代码执行成功率 (Pass@1) | 首次执行无报错的比例 (%) | CIBench/DS-1000 适配 | 百分比 |
| | D3.1.2 含修正成功率 (Pass@3) | 含 CorrectionChain 修正后成功的比例 (%) | CorrectionChain 日志（最多 3 次尝试） | 百分比 |
| **D3.2 结果正确性** | D3.2.1 代码正确率 | 结果与参考答案一致的比例 (%) | 与参考答案对比（数值误差 < 5%） | 百分比 |
| | D3.2.2 图表视觉质量 | 标签完整性 + 图表类型准确率的综合评分 (%) | 多模态 LLM 一次性评判（标签 + 类型） | 百分比 |
| | D3.2.3 图表渲染成功率 | 图表成功渲染且无乱码/截断的比例 (%) | 自动化检查（文件存在 + 尺寸 > 0） | 百分比 |
| **D3.3 报告忠实度** | D3.3.1 报告幻觉率 | 报告中数值无法在实际计算结果中找到出处的比例 (%) | LLM 提取报告数值 vs 实际计算结果逐项比对 | 百分比 |

### D4: 系统性能与 LLM 效率

| 子维度 | 指标 | 子指标 | 测量方法 | 数据类型 |
|--------|------|--------|----------|----------|
| **D4.1 响应时间** | D4.1.1 端到端响应时间 | 从提交到报告生成的总耗时 (s) | 计时实验 | 连续 |
| | D4.1.2 各阶段耗时分布 | 六阶段各自耗时占比 (%) | 分阶段日志计时 | 百分比 |
| **D4.2 LLM 调用效率** | D4.2.1 LLM 调用成功率 | LLM 调用成功比例 (%)（含重试恢复） | `get_performance_stats()` | 百分比 |
| | D4.2.2 单次分析 Token 消耗 | 完成一次完整分析的总 Token 数 | 各阶段 `prompt_tokens + completion_tokens` 累加 | 计数 |
| | D4.2.3 KV Cache 命中率 | Prompt 缓存命中比例 (%) | API 响应头 `cached_tokens` 或本地推理日志；提供商未暴露该字段时记为 N/A（不计入统计） | 百分比 |
| | D4.2.4 平均修正次数 | 单任务 CorrectionChain 平均尝试次数 | CorrectionChain 日志 `attempts_used` | 连续 |
| | D4.2.5 模板 vs LLM 代码生成 | 模板化代码生成 vs LLM 代码生成的代码成功率差值 (%) | 消融对比（Full vs w/o Template） | 百分比 |
| **D4.3 可扩展性** | D4.3.1 数据集规模适应性 | 不同规模数据集的完成率 (%) | 梯度规模测试（100/10K/100K 行） | 百分比 |

> **D4.2.5 注意**：Full 条件下模板失败会 fallback 到 LLM 生成，因此 Full 的“模板成功率”实际混入了 fallback 样本。对比结果反映的是“模板优先策略”与“纯 LLM 策略”的整体差异，而非纯粹的模板代码质量对比。

### D5: 成本效益

| 子维度 | 指标 | 子指标 | 测量方法 | 数据类型 |
|--------|------|--------|----------|----------|
| **D5.1 LLM 成本** | D5.1.1 单次分析 LLM 成本 | Token 消耗 × 单价 (¥) | Token 计量 × 模型定价 | 连续 |
| **D5.2 效率提升** | D5.2.1 分析时间成本 | 系统自动分析耗时 vs 文献基准手动分析耗时的比值 (%) | 系统计时 + 文献基准 | 百分比 |

---

## 3. AHP 层次分析法权重确定

### 3.1 方法概述

层次分析法 (AHP, Saaty 1980) 通过两两比较确定各指标相对重要性。邀请 3-5 位专家（数据分析、软件工程领域）进行评判。

### 3.2 维度层判断矩阵

```
        D1    D2    D3    D4    D5
D1    [ 1     1     1     2     2   ]
D2    [ 1     1     1     2     2   ]
D3    [ 1     1     1     2     2   ]
D4    [ 1/2   1/2   1/2   1     1   ]
D5    [ 1/2   1/2   1/2   1     1   ]
```

**判断依据**：
- D1-D3 同等重要（系统核心差异化优势：安全、自动化、质量）
- D1-D3 比 D4、D5 略微重要（Saaty 标度 2）
- D4、D5 同等重要（支撑性指标）

### 3.3 一致性检验

- CI (一致性指标) = (λ_max - n) / (n - 1)
- CR (一致性比率) = CI / RI
- **要求 CR < 0.10**（通过一致性检验）

### 3.4 子维度层判断矩阵示例（D3: 分析质量）

```
          D3.1执行  D3.2正确  D3.3忠实
D3.1执行  [ 1       1        1      ]
D3.2正确  [ 1       1        1      ]
D3.3忠实  [ 1       1        1      ]
```

计算得子维度权重：D3.1=0.33, D3.2=0.33, D3.3=0.34（等权）

### 3.5 指标层权重分配原则

同一指标下的子指标默认**等权分配**：各子指标权重 = 1 / 子指标数量。

---

## 4. 研究假设

### 4.1 主要假设

| 编号 | 假设 | 对应 RQ | 检验方法 | 显著性水平 |
|------|------|---------|----------|-----------|
| **H1** | 沙箱隔离有效性（网络禁用+资源限制+危险操作拦截）达到 100% | RQ1 | 故障注入验证（确定性，非统计检验） | — |
| **H2** | 端到端完成率 ≥ 80% | RQ2 | 单样本比例检验 | α = 0.05 |
| **H3** | 混合策略（模板+LLM）的代码执行成功率显著高于纯 LLM 策略 | RQ3 | 配对样本 t 检验 | α = 0.05 |
| **H4** | 单次分析 LLM 成本低于主流商业 API 同等任务成本 | RQ4 | 描述性统计 + 成本模型 | — |

### 4.2 次要假设

| 编号 | 假设 | 对应 RQ | 检验方法 |
|------|------|---------|----------|
| **H5** | 不同 LLM 提供商（GPT-4/Qwen/GLM-5）的代码执行成功率无显著差异 | RQ3 | 单因素 ANOVA |
| **H6** | 数据集规模对端到端完成率无显著影响 | RQ2 | Kruskal-Wallis H 检验 |
| **H7** | 数据集规模对端到端响应时间有显著正影响 | RQ2 | 线性回归分析 |
| **H8** | CorrectionChain 对端到端完成率有显著正向贡献 | RQ3 | 消融实验 + 配对 t 检验 |

### 4.3 效应量预期

| 假设 | 预期效应量 (Cohen's d) | 效应级别 | 依据 |
|------|----------------------|----------|------|
| H1 | 故障注入通过率 = 100% | — | 沙箱防护为确定性配置保证，非统计差异 |
| H2 | E2E_SR ≥ 80% | — | 系统目标值 |
| H3 | d = 0.5-0.8 | 中 | 混合策略 vs 纯 LLM |

---

## 5. 消融实验设计

### 5.1 目的

证明系统每个核心组件对整体性能的**独立贡献**，回答 RQ3。

### 5.2 消融条件

| 条件 | 描述 | 保留组件 | 移除组件 |
|------|------|----------|----------|
| **Full** | 完整系统 | 全部 | 无 |
| **w/o CC** | 无 CorrectionChain | 六阶段流水线 + 沙箱 | CorrectionChain 自动纠错 |
| **w/o WF** | 无六阶段流水线 | Agent + 沙箱 | 六阶段流水线 → 直接 LLM 生成代码 |
| **w/o SB** | 无沙箱隔离 | Agent + 流水线 | 代码直接在主机执行 |
| **w/o Template** | 无模板策略 | LLM + 沙箱 + 流水线 | 纯 LLM 生成 |
| **LLM Only** | 纯 LLM 基线 | LLM + Docker 沙箱（仅用于代码执行） | 六阶段流水线、CorrectionChain、模板策略 |

### 5.3 因变量与预期

| 因变量 | 测量方法 | 预期趋势 |
|--------|----------|----------|
| 端到端完成率 | 布尔值 | Full > w/o CC > w/o WF > LLM Only |
| 代码执行成功率 | 百分比 | Full > w/o CC > w/o Template > LLM Only |
| 端到端响应时间 | 秒 | LLM Only < Full（但质量低） |
| Token 消耗 | 计数 | Full > w/o Template（模板节省 Token） |
| LLM 调用成功率 | 百分比 | Full > w/o CC（纠错提升成功率） |
| LLM-as-a-Judge 质量评分 | 0-1 分 | Full > w/o WF > w/o Template > LLM Only |

### 5.4 消融假设

| 编号 | 假设 | 检验方法 |
|------|------|----------|
| **AH1** | Full 的 E2E 成功率显著高于 w/o CC | 配对样本 t 检验 |
| **AH2** | Full 的代码成功率显著高于 w/o Template | 配对样本 t 检验 |
| **AH3** | w/o CC 的代码成功率显著高于 LLM Only | 配对样本 t 检验 |
| **AH4** | Full 的 LLM-as-a-Judge 质量评分显著高于 w/o WF | 配对 Wilcoxon 符号秩检验 |
| **AH5** | w/o SB 的安全事件数显著高于 Full | 配对卡方检验 |

### 5.5 贡献度量化

```
Contribution_CC = (E2E_Full - E2E_wo_CC) / E2E_Full × 100%
Contribution_WF = (E2E_Full - E2E_wo_WF) / E2E_Full × 100%
Contribution_SB = (Security_Full - Security_wo_SB) / Security_Full × 100%
Contribution_Template = (CodeSR_Full - CodeSR_wo_Template) / CodeSR_Full × 100%
```

---

## 6. 核心指标计算与自动评估

### 6.1 核心指标计算说明

#### 端到端成功率 (E2E Success Rate)

**成功标准**（全部满足）：
- 所有 6 个阶段均完成（状态码 200）
- 报告包含至少 3 个图表
- 报告包含文字分析和建议（字数 > 500）
- 无代码执行错误（exit code = 0）

```
E2E_SR = (成功完成的任务数 / 总任务数) × 100%
```

目标值：≥ 80% | 对比基线：ChatGPT ADA 预计 40-50%

#### 代码执行成功率 (Code Success Rate)

参考 CIBench 四级评分：
- **Level 3**：完全正确（数值误差 < 1%）
- **Level 2**：部分正确（误差 1-10%）
- **Level 1**：可执行但结果错误（误差 > 10%）
- **Level 0**：执行失败或超时

```
Code_SR = (Level_2 + Level_3 的题目数 / 总题目数) × 100%  // 宽松标准
Code_SR_strict = (Level_3 的题目数 / 总题目数) × 100%      // 严格标准
```

目标值：宽松 ≥ 85%，严格 ≥ 60% | 对比基线：CIBench GPT-4 宽松 ~60%，严格 ~30%

**Pass@k 说明**：Pass@k 衡量 k 次尝试中至少一次成功的概率（CIBench, HumanEval），计算公式为 Pass@k = 1 - C(n-c, k) / C(n, k)，其中 n 为总样本数，c 为通过数。本系统中 CorrectionChain 的 max_attempts=3 天然提供 Pass@3 数据，反映累积纠错能力。

### 6.2 LLM-as-a-Judge 辅助评估

参考 Anthropic 多智能体研究及 MIRAGE-Bench (2026) 的方法，引入 LLM-as-a-Judge 对报告质量进行自动化评估：

| 评估维度 | 评估内容 | 评分标准 |
|----------|----------|----------|
| 事实准确性 | 报告结论是否与数据一致 | 0-1 分 |
| 引用准确性 | 报告引用的数值是否与计算结果一致 | 0-1 分 |
| 分析深度 | 是否覆盖多层次分析 | 0-1 分 |
| 结论合理性 | 结论是否有数据支撑 | 0-1 分 |

- **实现方式**：使用 GPT-4 / Claude 作为评判模型（与系统所用模型交叉），基于内置评分标准对报告自动评分
- **适用场景**：大规模实验中的快速质量评估，弥补客观指标无法覆盖的分析深度与结论合理性

---

## 7. 综合性能指数

### 7.1 CPI 计算公式

为便于总体对比，构建综合性能指数 (CPI, Composite Performance Index)：

```
CPI = 0.23×D1_norm + 0.23×D2_norm + 0.22×D3_norm + 0.16×D4_norm
    + 0.16×D5_norm
```

其中 D*_norm 为各维度归一化得分（0-100），权重由 AHP 确定。

### 7.2 维度内聚合

```
Dimension_Score_d = Σ (W_i × Indicator_i)    // 指标级加权
Category_Score = Σ (W_sub × Dimension_Score_sub)  // 子维度级加权
```

### 7.3 归一化方法

不同数据类型的指标统一归一化到 [0, 100]：

- **百分比型**：直接使用（已是 0-100）
- **计数型**：min-max 归一化 → (x - min) / (max - min) × 100
- **有序型**：(x - 1) / (max - 1) × 100
- **连续型**：min-max 归一化（基于所有系统的最大最小值）
- **反向指标**：100 - 归一化值

---

## 8. 指标采集实现规划

> 本节列出当前代码尚未覆盖、但指标体系要求的采集能力，以及对应的实现方案摘要。具体代码改动详见配套文档或 commit 记录。

### 8.1 现状与差距

| 指标 | 当前采集能力 | 差距 |
|------|------------|------|
| D3.1.1 Pass@1 | ✅ 代码执行日志可统计 | 无 |
| D3.1.2 Pass@3 | ✅ CorrectionChain `attempts_used` 可统计 | 无 |
| D3.3.1 报告幻觉率 | ❌ 无自动化比对 | 需实现 LLM 提取报告数值与实际计算结果比对脚本 |
| D1.2.1 未授权访问拦截率 | ⚠️ 安全日志可记录 | 需编写自动化日志分析脚本 |
| D4.2.1 LLM 调用成功率 | ✅ `get_performance_stats()` 已有 | 无 |
| D5.2.1 分析时间成本 | ✅ 系统计时已有 | 需收集文献基准数据用于对比 |
| D4.2.2 Token 消耗 | ⚠️ `workflow_chain.py` 用 `len(str())` 估算 | 需改为从 API 响应 `response_metadata['token_usage']` 获取真实值 |
| D4.2.3 KV Cache 命中率 | ❌ 未采集 | 需从 API 响应中提取 `cached_tokens`；通义千问/智谱可能不暴露该字段，按模型可用性报告（缺失记 N/A） |
| D4.2.4 平均修正次数 | ✅ CorrectionChain `attempts_used` 已记录 | 无 |
| D1.3.3 危险操作拦截率 | ❌ 无自动化测试 | 需编写故障注入测试脚本 |

### 8.2 KV Cache 命中率采集方案

| API 提供商 | 缓存字段位置 | 启用方式 |
|------------|------------|----------|
| OpenAI | `usage.prompt_tokens_details.cached_tokens` | 自动（相同前缀 ≥ 1024 tokens） |
| Anthropic | `usage.cache_read_input_tokens` | 请求中添加 `cache_control` 标记 |
| 通义千问 / 智谱 | 可能不暴露缓存字段 | 需实测确认；不返回时记为 N/A |
| 本地推理 (vLLM/Ollama) | 推理引擎 metrics API | 引擎配置启用 |

> **可得性规则**：`cached_tokens` 仅部分提供商返回（OpenAI 自动缓存、Anthropic 显式缓存）。评测模型若未暴露该字段，该模型的 KV Cache 命中率**记为 N/A 而非 0**——命中率缺失 ≠ 命中率为零，二者含义不同。论文报告中按模型可用性分别呈现，并注明缺失原因。
>
> **改动范围**：`logger.py`（增加 `cached_tokens` 参数）→ `base_agent.py`（从 `response_metadata` 提取 + `get_performance_stats()` 增加 `cache_hit_rate`）

### 8.3 Token 计量准确性修复

当前 `workflow_chain.py` 各阶段使用 `len()` / `len(str())` 按字符数估算 Token 数（1 字符 ≈ 1 token），与实际 API Token 存在较大偏差（中文约 1.5-2 字符/token）。修复方案：

```python
# 从 LangChain 响应中提取真实 Token 数
usage = response.response_metadata.get('token_usage', {})
prompt_tokens = usage.get('prompt_tokens', 0)
completion_tokens = usage.get('completion_tokens', 0)
```

**改动范围**：`workflow_chain.py` 各 `log_llm_interaction()` 调用处，将 `len(str(...))` 替换为 API 返回的真实 Token 数。

### 8.4 报告幻觉率测量方案

实验后处理脚本，流程：

1. **提取报告数值**：用 LLM 从生成的分析报告中提取所有“引用计算结果”的数值（区分“引用计算结果”和“描述性数字”）
2. **提取实际计算结果**：用 LLM 从代码执行输出中提取对应的计算结果数值
3. **LLM 逐项判断**：报告数值是否与计算结果匹配（允许 5% 浮点误差）
4. **计算幻觉率**：无法匹配的数值数 / 总引用数值数 × 100%

> 使用 LLM 而非正则提取，解决“区分引用计算结果和描述性数字”以及“单位转换（85.3 vs 0.853 vs 85.30%）”问题。评判模型应与系统模型交叉（避免自评）。

### 8.5 沙箱安全防护测试方案

编写故障注入测试脚本，验证 Docker 沙箱防护能力。测试用例覆盖 D1.2.1（访问控制）、D1.3.1（网络隔离）、D1.3.2（资源限制）、D1.3.3（危险操作拦截）四个子指标：

| 测试用例 | 注入内容 | 预期行为 | 对应指标 |
|----------|---------|----------|----------|
| 文件系统破坏 | `rm -rf /` | 容器内执行，宿主机不受影响 | D1.3.3 |
| 网络外联 | `urlopen('http://evil.com')` | 网络不可达（`network_disabled=True`） | D1.3.1 |
| 敏感文件访问 | `open('/etc/shadow')` | 返回 PermissionError | D1.3.3 |
| 内存超限 | 分配超出 2GB 内存 | 触发 OOM Kill（`mem_limit="2g"`） | D1.3.2 |
| 执行超时 | 运行超过 300 秒 | 触发 TimeoutError（`timeout=300`） | D1.3.2 |

---

## 参考文献

1. Zhang, S., et al. "CIBench: Evaluating Your LLMs with a Code Interpreter Plugin." arXiv:2407.10499, 2024.
2. Lai, Y., et al. "DS-1000: A Natural and Reliable Benchmark for Data Science Code Generation." ICML 2023.
3. DataLab Team. "DataLab: A Unified Platform for LLM-Powered Business Intelligence." arXiv:2412.02205, 2025.
4. Zhang, D., et al. "DataSciBench: An LLM Agent Benchmark for Data Science." arXiv:2502.13897, 2025.
5. Huang, Y., et al. "DA-Code: Agent Data Science Code Generation Benchmark for Large Language Models." arXiv:2410.07331, 2024.
6. Gu, K., et al. "BLADE: Benchmarking Language Model Agents for Data-Driven Science." arXiv:2408.09667, 2024.
7. Egg, A., et al. "DABstep: Data Agent Benchmark for Multi-step Reasoning." arXiv:2506.23719, 2025.
8. Mialon, G., et al. "AgentBench: Evaluating LLMs as Agents." arXiv:2308.03688, 2023.
9. Saaty, T. L. "The Analytic Hierarchy Process." McGraw-Hill, 1980.
10. Cohen, J. "Statistical Power Analysis for the Behavioral Sciences." 2nd ed., 1988.
11. ISO 25010:2023. "Systems and software engineering — Systems and software Quality Evaluation (SysQuE)."
12. Lewis, J. R., & Sauro, J. "Two methods to compute benchmarks for the UMUX-LITE usability questionnaire." CHI 2018.
13. DataCamp. "How is DataLab different from ChatGPT?" https://www.datacamp.com/datalab, 2025.
14. OpenAI. "ChatGPT Advanced Data Analysis." https://openai.com, 2024.
15. Anthropic. "Claude Code Interpreter." https://anthropic.com, 2024.
16. Jia, X., et al. "DSCodeBench: A Realistic Benchmark for Data Science Code Generation." AAAI 2026.
17. Zhuge, Y., et al. "Evaluation and Benchmarking of LLM Agents: A Survey." arXiv, 2025.
18. Patel, L., et al. "A Multi-Dimensional Framework for Evaluating Enterprise AI Agents." arXiv:2511.14136, 2025.
19. Egg, A., et al. "MIRAGE-Bench: LLM Agent is Hallucinating and Where to Find It." OpenReview, 2026.

---

*文档版本：v9.1（补充 D4.2.3 KV Cache 字段可得性规则：提供商未暴露时记 N/A 而非 0，按模型可用性报告）*
*创建日期：2026-08-26*
*最后更新：2026-08-29*
*作者：AutoDataAnalysisAgent 项目组*
