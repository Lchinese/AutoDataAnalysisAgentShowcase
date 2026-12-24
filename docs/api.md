# 后端 API 接口文档

本文档包含后端主要 API 接口的详细信息，包括路径、路由和字段定义，已按当前实现核对。

> **实现状态说明**
> - 认证、数据集、分析任务（含列表 / 取消 / 预览确认 / 删除）与报告模块（生成 / 查询 / 下载 Markdown / HTML / PDF）均为已实现的主链路接口；
> - 界面中的分析报告来自分析任务结果 `result.report`（经 `GET /api/v1/analysis/tasks/{task_id}` 返回），也可在报告页通过 `/api/v1/reports` 生成并下载报告文件；
> - `/ws/analysis` 端点已实现鉴权、心跳、连接管理与分析进度实时推送（`progress_update` / `preview_ready` 等），前端订阅实时进度并保留轮询降级。

---

## 目录

- [认证授权](#认证授权)
- [数据集管理](#数据集管理)
- [数据分析](#数据分析)
- [报告生成](#报告生成)
- [WebSocket 进度通道](#websocket-进度通道)
- [健康检查与静态资源](#健康检查与静态资源)
- [附录](#附录)

---

## 认证授权

### 1. 用户注册

**路径名**: `/api/v1/auth/register`  
**路由**: `POST`  
**说明**: 创建新账号并自动登录

#### 请求字段表

| 字段名 | 类型 | 必填 | 描述 | 约束 |
|--------|------|------|------|------|
| email | EmailStr | 是 | 用户邮箱 | 有效邮箱格式 |
| password | str | 是 | 用户密码 | 最少 8 位 |
| name | str | 是 | 用户姓名 | - |
| department | str | 否 | 所属部门 | - |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| access_token | str | 访问令牌 |
| refresh_token | str | 刷新令牌 |
| user | UserResponse \| null | 用户信息（可选） |

---

### 2. 用户登录

**路径名**: `/api/v1/auth/login`  
**路由**: `POST`  
**说明**: 使用邮箱和密码登录，返回访问令牌和刷新令牌

#### 请求字段表

| 字段名 | 类型 | 必填 | 描述 | 约束 |
|--------|------|------|------|------|
| email | EmailStr | 是 | 用户邮箱 | 有效邮箱格式 |
| password | str | 是 | 用户密码 | 最少 8 位 |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| access_token | str | 访问令牌（用于后续请求认证） |
| refresh_token | str | 刷新令牌（用于获取新的访问令牌） |
| user | UserResponse \| null | 用户信息（可选） |

---

### 3. 刷新 Token

**路径名**: `/api/v1/auth/refresh`  
**路由**: `POST`  
**说明**: 使用刷新令牌获取新的访问令牌

#### 请求字段表

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| refresh_token | str | 是 | 刷新令牌 |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| access_token | str | 新的访问令牌 |
| refresh_token | str | 新的刷新令牌 |
| user | UserResponse \| null | 用户信息（可选） |

---

### 4. 获取当前用户信息

**路径名**: `/api/v1/auth/users/me`  
**路由**: `GET`  
**说明**: 获取当前登录用户的详细信息（需要 JWT 认证）

#### 请求头

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| Authorization | str | 是 | Bearer {token} |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| id | str | 用户 ID |
| username | str | 用户名称 |
| email | EmailStr | 用户邮箱 |
| avatar | str \| null | 头像 URL |
| created_at | datetime | 创建时间 |
| updated_at | datetime \| null | 更新时间 |

---

### 5. 修改密码

**路径名**: `/api/v1/auth/users/me/password`  
**路由**: `PUT`  
**说明**: 修改当前用户的登录密码（需要 JWT 认证）

#### 请求字段表

| 字段名 | 类型 | 必填 | 描述 | 约束 |
|--------|------|------|------|------|
| old_password | str | 是 | 当前密码 | 8-64 位 |
| new_password | str | 是 | 新密码 | 8-64 位 |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| message | str | 状态消息 |

---

### 6. 用户登出

**路径名**: `/api/v1/auth/logout`  
**路由**: `POST`  
**说明**: 使当前的访问令牌失效（需要 JWT 认证）

#### 请求头

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| Authorization | str | 是 | Bearer {token} |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| message | str | 状态消息 |

---

### 7. 注销账号

**路径名**: `/api/v1/auth/users/me`  
**路由**: `DELETE`  
**说明**: 永久删除当前用户的账号及所有关联数据，不可恢复（需要 JWT 认证）

#### 请求头

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| Authorization | str | 是 | Bearer {token} |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| data | dict | 包含 message 字段 |

---

## 数据集管理

### 1. 创建数据集

**路径名**: `/api/v1/datasets`  
**路由**: `POST`  
**说明**: 上传数据文件并创建数据集（需要 JWT 认证）

#### 请求字段表（FormData）

| 字段名 | 类型 | 必填 | 描述 | 约束 |
|--------|------|------|------|------|
| file | UploadFile | 是 | 数据文件 | 支持 CSV, Excel, JSON, Parquet |
| name | str | 是 | 数据集名称 | 1-200 字符 |
| description | str | 否 | 数据集描述 | 最多 1000 字符 |
| category | str | 否 | 数据类别 | 最多 50 字符 |
| tags | str | 否 | 标签列表 | 逗号分隔，最多 10 个标签 |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| data | DatasetResponse | 数据集详细信息 |

---

### 2. 获取数据集列表

**路径名**: `/api/v1/datasets`  
**路由**: `GET`  
**说明**: 分页获取数据集列表，支持筛选和搜索（需要 JWT 认证）

#### 查询参数

| 字段名 | 类型 | 必填 | 描述 | 默认值 |
|--------|------|------|------|--------|
| page | int | 否 | 页码 | 1 |
| pageSize | int | 否 | 每页数量 | 20（最大 100） |
| category | str | 否 | 按类别筛选 | - |
| status | str | 否 | 按状态筛选 | - |
| search | str | 否 | 搜索关键词 | - |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| items | DatasetListResponse[] | 当前页数据列表 |
| total | int | 总记录数 |
| page | int | 当前页码 |
| page_size | int | 每页数量 |
| total_pages | int | 总页数 |

---

### 3. 获取数据集详情

**路径名**: `/api/v1/datasets/{dataset_id}`  
**路由**: `GET`  
**说明**: 获取单个数据集的完整信息（需要 JWT 认证）

#### 路径参数

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| dataset_id | str | 是 | 数据集 ID |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| id | str | 数据集 ID |
| name | str | 数据集名称 |
| description | str \| null | 数据集描述 |
| file_path | str \| null | 文件路径 |
| file_size | int \| null | 文件大小（字节） |
| file_type | str \| null | 文件类型（csv/excel/json/parquet） |
| row_count | int \| null | 行数 |
| column_count | int \| null | 列数 |
| status | str | 状态（pending/processing/completed/failed） |
| owner_id | str | 所有者 ID |
| created_at | datetime | 创建时间 |
| updated_at | datetime | 更新时间 |

---

### 4. 更新数据集

**路径名**: `/api/v1/datasets/{dataset_id}`  
**路由**: `PUT`  
**说明**: 更新数据集的元数据信息（需要 JWT 认证）

#### 路径参数

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| dataset_id | str | 是 | 数据集 ID |

#### 请求字段表

| 字段名 | 类型 | 必填 | 描述 | 约束 |
|--------|------|------|------|------|
| name | str | 否 | 数据集名称 | 1-200 字符 |
| description | str | 否 | 数据集描述 | 最多 1000 字符 |
| category | str | 否 | 数据类别 | 最多 50 字符 |
| tags | str[] | 否 | 标签列表 | 最多 10 个 |
| is_public | bool | 否 | 是否公开 | - |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| data | DatasetResponse | 更新后的数据集信息 |

---

### 5. 预览数据集

**路径名**: `/api/v1/datasets/{dataset_id}/preview`  
**路由**: `GET`  
**说明**: 获取数据集前 100 行数据用于预览（需要 JWT 认证）

#### 路径参数

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| dataset_id | str | 是 | 数据集 ID |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| columns | str[] | 列名列表 |
| data | any[] | 前 100 行数据 |
| total_rows | int | 总行数 |

---

### 6. 删除数据集

**路径名**: `/api/v1/datasets/{dataset_id}`  
**路由**: `DELETE`  
**说明**: 删除数据集及其关联的文件和分析结果（需要 JWT 认证）

#### 路径参数

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| dataset_id | str | 是 | 数据集 ID |

#### 响应

成功返回 `204 No Content`，无响应体。

---

## 数据分析

> 说明：创建类接口返回 `202 Accepted`（任务异步执行），任务状态与结果通过任务查询接口获取；任务相关响应字段为 camelCase（如 `taskType`、`datasetId`）。

### 1. 创建 EDA 任务

**路径名**: `/api/v1/analysis/eda`  
**路由**: `POST`  
**说明**: 执行探索性数据分析（需要 JWT 认证）

#### 请求字段表

| 字段名 | 类型 | 必填 | 描述 | 约束 |
|--------|------|------|------|------|
| dataset_id | str | 是 | 数据集 ID | - |
| options.include_statistics | bool | 否 | 包含统计信息 | 默认 true |
| options.include_visualization | bool | 否 | 包含可视化 | 默认 true |
| options.correlation_method | str | 否 | 相关性分析方法 | 默认 pearson |
| options.outlier_detection | bool | 否 | 异常值检测 | 默认 true |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| data | TaskResponse | 任务信息 |

---

### 2. 创建假设检验任务

**路径名**: `/api/v1/analysis/hypothesis-test`  
**路由**: `POST`  
**说明**: 执行统计学假设检验（需要 JWT 认证）

#### 请求字段表

| 字段名 | 类型 | 必填 | 描述 | 约束 |
|--------|------|------|------|------|
| dataset_id | str | 是 | 数据集 ID | - |
| test_type | str | 是 | 检验类型 | t_test/anova/chi_square/mann_whitney |
| parameters | dict | 是 | 检验参数 | - |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| data | TaskResponse | 任务信息 |

---

### 3. 创建预测模型任务

**路径名**: `/api/v1/analysis/prediction`  
**路由**: `POST`  
**说明**: 训练机器学习预测模型（需要 JWT 认证）

#### 请求字段表

| 字段名 | 类型 | 必填 | 描述 | 约束 |
|--------|------|------|------|------|
| dataset_id | str | 是 | 数据集 ID | - |
| target_column | str | 是 | 目标列名 | - |
| model_type | str | 是 | 模型类型 | linear_regression/random_forest/xgboost/lightgbm |
| options.test_size | float | 否 | 测试集比例 | 默认 0.2 |
| options.cross_validation | int | 否 | 交叉验证折数 | 默认 5 |
| options.feature_importance | bool | 否 | 特征重要性 | 默认 true |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| data | TaskResponse | 任务信息 |

---

### 4. 获取任务列表

**路径名**: `/api/v1/analysis/tasks`  
**路由**: `GET`  
**说明**: 获取当前用户的分析任务列表（需要 JWT 认证）

#### 查询参数

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| status | str | 否 | 按状态筛选（pending/running/completed/failed/cancelled） |
| task_type | str | 否 | 按任务类型筛选（eda/hypothesis_test/prediction） |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| data | TaskResponse[] | 任务列表 |

---

### 5. 查询任务状态

**路径名**: `/api/v1/analysis/tasks/{task_id}`  
**路由**: `GET`  
**说明**: 获取分析任务的当前状态和进度（需要 JWT 认证）；报告页通过本接口返回的 `result.report` 展示分析报告

#### 路径参数

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| task_id | str | 是 | 任务 ID |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| data | TaskResponse | 任务详细信息 |

**TaskResponse 字段详情**:

| 字段名 | 类型 | 描述 |
|--------|------|------|
| id | str | 任务 ID |
| taskType | str | 任务类型（eda/hypothesis_test/prediction） |
| datasetId | str | 数据集 ID |
| status | str | 任务状态（pending/running/completed/failed/cancelled） |
| progress | int | 进度百分比（0-100，工作流按阶段上报 30 → 40 → 50 → 60 → 75 → 80 → 90 → 100） |
| result | str \| null | 任务结果 JSON 字符串（含 summary、analysis_results、charts、report 等字段） |
| errorMessage | str \| null | 错误消息 |
| createdAt | datetime | 创建时间 |

---

### 6. 取消任务

**路径名**: `/api/v1/analysis/tasks/{task_id}/cancel`  
**路由**: `POST`  
**说明**: 取消正在执行的分析任务（需要 JWT 认证）

#### 路径参数

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| task_id | str | 是 | 任务 ID |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否取消成功（任务不存在或已完成时返回 false） |
| message | str | 状态消息（任务已取消 / 任务不存在或已完成） |

---

### 7. 删除任务

**路径名**: `/api/v1/analysis/tasks/{task_id}`  
**路由**: `DELETE`  
**说明**: 删除指定的分析任务及其关联报告

#### 路径参数

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| task_id | str | 是 | 任务 ID |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| message | str | 状态消息（任务删除成功） |

---

## 报告生成

> `/api/v1/reports` 报告模块已实现：按请求格式（Markdown / HTML / PDF）生成真实报告文件，支持查询状态与下载；界面中的分析报告同样来自工作流输出的 `result.report`。

### 1. 生成报告

**路径名**: `/api/v1/reports`  
**路由**: `POST`  
**说明**: 根据数据集和分析结果生成分析报告（需要 JWT 认证）

#### 请求字段表

| 字段名 | 类型 | 必填 | 描述 | 约束 |
|--------|------|------|------|------|
| title | str | 是 | 报告标题 | 最多 200 字符 |
| dataset_ids | str[] | 是 | 数据集 ID 列表 | - |
| analysis_ids | str[] | 是 | 分析任务 ID 列表 | - |
| template | str | 否 | 报告模板类型 | executive_summary/detailed_analysis/custom（默认 executive_summary） |
| format | str | 否 | 输出格式 | pdf/html/md（默认 pdf） |
| sections | str[] | 否 | 报告章节列表 | - |
| branding | dict | 否 | 品牌定制选项 | - |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| data | ReportResponse | 报告信息 |

---

### 2. 获取报告信息

**路径名**: `/api/v1/reports/{report_id}`  
**路由**: `GET`  
**说明**: 获取报告的详细信息和状态（需要 JWT 认证）

#### 路径参数

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| report_id | str | 是 | 报告 ID |

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| success | bool | 是否成功 |
| data | ReportResponse | 报告详细信息 |

**ReportResponse 字段详情**:

| 字段名 | 类型 | 描述 |
|--------|------|------|
| report_id | str | 报告 ID |
| title | str | 报告标题 |
| template | str | 报告模板 |
| format | str | 输出格式 |
| status | str | 报告状态（generating/completed/failed） |
| file_path | str | 文件路径 |
| download_url | str | 下载链接 |
| preview_url | str | 预览链接 |
| user_id | str | 用户 ID |
| analysis_task_id | str | 分析任务 ID |
| created_at | datetime | 创建时间 |
| completed_at | datetime | 完成时间 |

---

### 3. 下载报告

**路径名**: `/api/v1/reports/{report_id}/download`  
**路由**: `GET`  
**说明**: 下载报告文件（需要 JWT 认证）

#### 路径参数

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| report_id | str | 是 | 报告 ID |

#### 响应

根据报告格式返回相应的文件流：
- PDF: `application/pdf`
- HTML: `text/html`
- Markdown: `text/markdown`

---

## WebSocket 进度通道

**路径名**: `/ws/analysis?token={access_token}&session_id={session_id}`  
**协议**: WebSocket  
**说明**: 分析任务进度与结果实时推送通道（鉴权、心跳、断线清理已实现；前端订阅 `progress_update` / `preview_ready` 等消息，并保留轮询降级）

#### 连接参数（Query）

| 参数名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| token | str | 是 | JWT 访问令牌 |
| session_id | str | 是 | 会话唯一标识 |

#### 消息类型（服务端 → 客户端）

| type | 说明 | 主要字段 |
|------|------|----------|
| connected | 连接成功 | session_id、timestamp |
| progress_update | 进度更新 | progress、message、details |
| execution_log | 执行日志 | log_type、content |
| preview_ready | 预览就绪 | thumbnail_url、key_findings |
| final_delivery | 交付完成 | report_url、charts |
| error | 错误通知 | error_code、message |
| pong | 心跳响应 | timestamp |

> 心跳超时（默认 60 秒无消息）服务端断开连接（close code 4008）。

---

## 健康检查与静态资源

### 1. 健康检查接口

**路径名**: `/health`  
**路由**: `GET`  
**说明**: 服务健康检查接口（无需认证）

#### 响应字段表

| 字段名 | 类型 | 描述 |
|--------|------|------|
| status | str | 服务状态（healthy） |
| version | str | 服务版本号（当前 1.1.0） |

---

### 2. 图表文件服务

**路径名**: `/charts/{session_id}/{filename}`（兼容旧路径 `/charts/{filename}`）  
**路由**: `GET`  
**说明**: 读取会话工作空间 `output/charts` 下的分析图表并返回 PNG（兼容旧路径读取 `./output/charts`，前端以图片形式展示）

#### 路径参数

| 字段名 | 类型 | 必填 | 描述 |
|--------|------|------|------|
| session_id | str | 是 | 分析会话 ID（旧路径无此参数） |
| filename | str | 是 | 图表文件名（仅 `.png` 可访问） |

#### 响应

- 存在：`image/png` 文件流
- 不存在：`{"error": "Chart not found"}`

---

## 附录

### 字段命名规范

#### 自动字段翻译

后端提供自动字段翻译中间件，实现前后端字段命名的无缝转换：

- **请求处理**：自动将 `camelCase`（前端格式）转换为 `snake_case`（后端格式）
- **响应处理**：自动将 `snake_case`（后端格式）转换为 `camelCase`（前端格式）

**示例**：
```json
// 前端发送 (camelCase)
{
  "userId": 1,
  "firstName": "John"
}

// 后端接收 (snake_case)
{
  "user_id": 1,
  "first_name": "John"
}

// 后端返回 (snake_case)
{
  "user_id": 1,
  "created_at": "2024-01-01T00:00:00Z"
}

// 前端接收 (camelCase)
{
  "userId": 1,
  "createdAt": "2024-01-01T00:00:00Z"
}
```

**技术细节**：
- 中间件位置：`Src/Backend/middleware/case_conversion.py`
- 转换工具：`Src/Backend/utils/case_converter.py`
- 排除路径：`/health`, `/docs`, `/redoc`, `/openapi.json`
- 仅处理 `application/json` Content-Type，不影响文件上传

**优势**：
- ✅ 前端开发者无需关心字段转换，直接使用 `camelCase`
- ✅ 后端保持 Python 标准的 `snake_case` 命名规范
- ✅ 自动处理嵌套对象和数组
- ✅ 统一的转换逻辑，减少错误

---

### 通用响应格式

#### 成功响应

```json
{
  "success": true,
  "data": {},
  "meta": {
    "timestamp": "2026-03-18T10:30:00Z",
    "request_id": "abc123-def456"
  }
}
```

#### 错误响应

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "错误描述",
    "details": []
  }
}
```

#### 分页响应

```json
{
  "success": true,
  "items": [],
  "total": 100,
  "page": 1,
  "page_size": 20,
  "total_pages": 5
}
```

### 认证方式

所有需要认证的接口都需要在请求头中携带 JWT Token：

```
Authorization: Bearer {access_token}
```

### HTTP 状态码

- `200 OK`: 请求成功
- `201 Created`: 资源创建成功
- `202 Accepted`: 请求已接受，正在处理
- `204 No Content`: 删除成功
- `400 Bad Request`: 请求参数错误
- `401 Unauthorized`: 未授权或认证失败
- `403 Forbidden`: 禁止访问
- `404 Not Found`: 资源不存在
- `429 Too Many Requests`: 请求过于频繁
- `500 Internal Server Error`: 服务器内部错误

---

**文档版本**: 1.4.0  
**最后更新**: 2026-12-24  
**API 版本**: v1
