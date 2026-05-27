# 活动复盘（事后学习 · 活动数据复盘分析）

> 本文档**板式**与 [skill.md（库存预警示例）](./skill.md)、[活动页创建skill.md](./活动页创建skill.md) 一致：输入参数 → 执行步骤四段 → **数据/归因风险分类表** → **验证标准** → 异常处理 → 完成标准；每步含 **调用工具** 与 JSON 代码块示例。  
> 图 1–6 为产品界面，图 7 为 MCP 工具清单（文末附录嵌入截图）。  
> **报告五 Tab 的交互与字段**以本节「报告结构规范」为准；若与历史截图卡数不一致，以本文 **Plan** 为数据契约，UI 可做 4 卡 / 6 卡等版式裁剪。

---

## 输入参数

| 参数 | 必填 | 说明 |
|------|------|------|
| activity_id | 是 | 活动唯一 ID（与数仓、CRM 对齐） |
| activity_name | 是 | 活动名称，如「2025 年元旦活动」 |
| store_id | 否 | 门店 ID；省略表示区域/总部视角汇总 |
| start_date | 是 | 活动开始日期 `YYYY-MM-DD` |
| end_date | 是 | 活动结束日期 `YYYY-MM-DD` |
| report_generated_at | 否 | 报告生成时间展示用，默认当前日 |
| current_campaign_label | 否 | Tab2 表格中高亮行用的活动展示名，如「2025元旦狂欢」 |
| knowledge_tags | 否 | 沉淀知识库时的标签，如 `["爆品引流","大促复盘"]` |

---

## 报告结构规范（Tab 1～5）

### Tab 1：销售数据

**交互约束**

- **默认**：**4 个核心指标卡** + **1 张折线图**（宿主可将 6 个数据字段合并为 4 卡，例如「销售额+同比」「目标完成度」「线上规模+环比」「订单+客单」等；或扩展为 6 卡与附录截图一致，以产品稿为准）。
- **折线图**：`daily_sales_trend`，支持对指定日/节点配置 **文本高亮**（如「爆发期」）。

**数据字段**

| 字段 | 说明 |
|------|------|
| `total_sales` | 累计销售额（全渠道），需带 **同比** 趋势展示（箭头 + 百分比文案） |
| `target_completion` | 销售目标金额 + **完成度百分比**，需 **进度条** UI |
| `online_ratio` | 线上销售额（O2O）及占全渠道比例，需 **环比激增** 等趋势文案（如线上单量 +22%） |
| `total_orders` | 累计订单量，需 **同比** 趋势 |
| `atv` | 平均客单价（Average Ticket Value），需 **升/降警示**（颜色或箭头） |
| `new_customer_ratio` | 新客占比，需 **文本标注**（如「拉新效果显著，符合预期」） |
| `daily_sales_trend` | 活动周期内每日销售额序列（单位与图表标题一致，如万元）；含可选 `annotations[]`：`{ "day_index": 5, "label": "爆发期" }` |

### Tab 2：活动效果对比

**交互约束**

- **历史活动横向对比表格** + **简要对比分析卡片**（LLM 生成）。
- 表格需 **高亮本次活动** 行（如「2025元旦狂欢」与 `current_campaign_label` 对齐）。

**数据字段**

| 字段 | 说明 |
|------|------|
| `comparison_list` | 数组；每项含：`活动名称`, `销售额`, `订单量`, `线上占比`, `新客占比`, `客单价` |
| `brief_analysis` | 大模型基于表格的总结；需对 **关键异动指标**（如「新客占比」）做 **加粗** 与 **归因解释**（宿主渲染 Markdown 或结构化 `emphasis_spans`） |

### Tab 3：用户洞察

**交互约束**

- **环形图**：新老客结构、性别分布。
- **条形图 / 多段进度条**：年龄画像、会员等级人均贡献对比。

**数据字段**

| 字段 | 说明 |
|------|------|
| `customer_structure` | 新客 vs 老客占比（供环形图） |
| `gender_distribution` | 男 vs 女消费占比（供环形图） |
| `age_portrait` | 年龄段：`18-25`, `26-35`, `36-45`, `45岁以上` 等分段占比或 TGI（供条形图） |
| `member_value` | 会员等级人均贡献对比，至少含 **TPLUS** 与 **普通会员**（供条形图） |

### Tab 4：各品类贡献分析

**交互约束**

- **左侧**：品类销售占比 **环形图**。  
- **右侧**：**拆解榜单列表**。

**数据字段**

| 字段 | 说明 |
|------|------|
| `category_sales_breakdown` | 列表；每项：`品类名称`, `代表商品/爆单点`, `销售额`, `占比`（0～1 或百分比） |
| **排序** | 按 `占比` **降序**（如生鲜果蔬 > 休食 > 肉禽水产 > …） |

### Tab 5：总结与建议

**交互约束**

- **绿色调卡片**：关键成功因素。  
- **橙/红色调警告卡片**：现场痛点与优化方向。  
- **行动区**：**一键沉淀至知识中心**、自动沉淀资产清单、**下次活动执行建议**列表。

**数据字段**

| 字段 | 说明 |
|------|------|
| `key_success_factors` | 有序列表；每项含策略名 + 可量化表现（如「社群前置锁客」+ 核销率） |
| `pain_points_optimization` | 列表；每项含 `痛点描述` + `优化动作`（可映射到补货模型、排班、陈列 SOP 等） |
| `knowledge_action` | 对象：`one_click_deposit` 触发条件、`auto_assets[]`（案例卡、库更新、清单更新文案）、`next_campaign_suggestions[]`（如下次「春季尝鲜节」复用策略） |

---

## 执行步骤

### Step 1：全域数据拉取（全渠道经营底座）

按活动 `activity_id` 与时间窗拉取 POS、小程序、外卖等 **全渠道** 汇总指标，作为 Tab1 看板与后续归因的数值底座；与产品卡片「全域数据拉取与归因分析」第 1～2 步对齐。

**调用工具**：`fetch_omnichannel_data`

```json
{
  "tool": "fetch_omnichannel_data",
  "params": {
    "activity_id": "<活动ID>",
    "start_date": "<YYYY-MM-DD>",
    "end_date": "<YYYY-MM-DD>"
  }
}
```

**关键输出**（映射 Tab1）：

- `total_sales`、`total_orders`、`atv`、`online_ratio`（及线上额）；  
- 目标额与 `target_completion` 所需分子分母（若接口未直接给完成度，由宿主用活动配置目标计算）；  
- `new_customer_ratio`；  
- `daily_sales_trend` 原始序列。

---

### Step 2：历史对比、用户画像、品类扫描（并行 MCP）

拉取 **历史同类型/同层级** 活动对比数据（Tab2）；**CRM 脱敏画像** 与会员价值（Tab3）；一级品类 **占比 + 核心 SKU**（Tab4）。三者可并行调用。

**调用工具**：`compare_historical_campaigns`、`get_user_portrait_insights`、`analyze_category_performance`

```json
{
  "tool": "compare_historical_campaigns",
  "params": {
    "activity_type": "holiday_promotion",
    "metrics": ["sales", "orders", "new_customer_ratio", "online_ratio", "atv"]
  }
}
```

```json
{
  "tool": "get_user_portrait_insights",
  "params": {
    "activity_id": "<活动ID>"
  }
}
```

```json
{
  "tool": "analyze_category_performance",
  "params": {
    "activity_id": "<活动ID>",
    "granularity": "category",
    "top_n": 20
  }
}
```

**关键输出**：

- `comparison_list` 数据源 + 历史活动名称列表；  
- `customer_structure`、`gender_distribution`、年龄相关统计、`member_value`；  
- `category_sales_breakdown`（已按占比降序可由 MCP 或宿主排序）。

---

### Step 3：大模型归因、Tab 装配与可视化报告定稿

将 Step 1～2 的结构化结果输入 **宿主 LLM**，完成：核心单品扫描叙述、会员生命周期解读、**Tab2 `brief_analysis`**（加粗/归因）、Tab5 **成功因素 / 痛点优化 / 下次活动建议** 草稿；合并为一份 **`activity_review_report_json`**（含五 Tab 字段与图表注解），并生成「智能归因」「SOP 提炼」等步骤条对外展示。

**调用工具**：`llm_compose_activity_review_report`（示例名，非图 7 MCP）

```json
{
  "tool": "llm_compose_activity_review_report",
  "params": {
    "activity_id": "<活动ID>",
    "activity_name": "<活动名称>",
    "current_campaign_label": "<表格高亮用>",
    "omnichannel": "<fetch_omnichannel_data 输出>",
    "historical_compare": "<compare_historical_campaigns 输出>",
    "user_insights": "<get_user_portrait_insights 输出>",
    "category_breakdown": "<analyze_category_performance 输出>",
    "output_tabs": {
      "tab1_sales": ["total_sales", "target_completion", "online_ratio", "total_orders", "atv", "new_customer_ratio", "daily_sales_trend"],
      "tab2_compare": ["comparison_list", "brief_analysis"],
      "tab3_users": ["customer_structure", "gender_distribution", "age_portrait", "member_value"],
      "tab4_category": ["category_sales_breakdown"],
      "tab5_summary": ["key_success_factors", "pain_points_optimization", "knowledge_action"]
    }
  }
}
```

**关键输出**：

- 可渲染的五 Tab 报告 JSON / 状态卡片「全域数据拉取与归因分析」全流程完成态；  
- 「事后学习 · xxx 活动数据复盘分析」页签数据与 **导出报告 PDF** 所需结构。

---

### Step 4：知识沉淀与导出闭环

用户浏览报告后，可 **导出 PDF**（宿主导出服务）；在 Tab5 点击 **一键沉淀至知识中心** 时，将提炼规则与标签写入企业知识库，供后续订货预警、排班、陈列等 Skill 检索。

**调用工具**：`update_knowledge_base`

```json
{
  "tool": "update_knowledge_base",
  "params": {
    "report_id": "<报告ID>",
    "extracted_rules": [
      "<从 key_success_factors 与 pain_points_optimization 抽取的可执行规则>",
      "<清单项，如节假日备货水位、O2O 高峰人力>"
    ],
    "tags": ["爆品引流", "大促复盘", "元旦"]
  }
}
```

**验证标准**：

- `fetch_omnichannel_data` 返回成功或可降级说明；  
- 三并行 MCP 至少完成其二且缺口在报告中标明；  
- Tab1～5 字段在 `activity_review_report_json` 中均可映射，Tab1 含 `daily_sales_trend` 与节点注解能力；  
- Tab2 表格含本次活动高亮与 `brief_analysis`；  
- Tab4 `category_sales_breakdown` 已按占比降序；  
- Tab5 含 `knowledge_action` 与一键沉淀交互定义；  
- 用户触发 `update_knowledge_base` 后返回 `status: success` 或明确错误；  
- PDF 导出成功或返回异步任务 ID。

---

## 数据 / 归因风险分类表

| 类别 | 典型表现 | 处置建议 |
|------|----------|----------|
| 全渠道数据缺口 | `fetch_omnichannel_data` 部分渠道延迟 | Tab1 标注数据截止时间；缺失渠道不参与同比 |
| 无历史可比活动 | `compare_historical_campaigns` 空列表 | Tab2 仅展示本次活动 + 文案说明 |
| 画像样本不足 | `get_user_portrait_insights` 置信度低 | Tab3 展示「样本量不足」提示 |
| 品类拆解不齐 | `analyze_category_performance` 缺少数品类 | Tab4 仅展示返回部分，并注释 |
| LLM 与数仓冲突 | 归因与原始表不一致 | 以 MCP 数值为准，重写 narrative |
| 知识库写入失败 | `update_knowledge_base` 错误 | 保留报告 JSON，提示重试或工单 |

---

## 异常处理

| 异常场景 | 处理方式 |
|----------|----------|
| 活动 ID 无效 | 阻断并提示重新选择活动 |
| 起止日期跨活动配置 | 以 `activity_id` 绑定配置为准裁剪日期 |
| MCP 超时 | 单工具重试；Step 3 带部分数据生成报告并标红缺失 |
| PDF 导出失败 | 提供 JSON 下载与再次导出 |
| 一键沉淀重复点击 | 幂等：`report_id` + 内容哈希去重 |

---

## 完成标准

工作流结束时输出：

- 「全域数据拉取与归因分析」七步（或等价）全部完成或可解释跳过；  
- 五 Tab 报告可交互浏览，`导出报告 PDF` 可用或已登记异步结果；  
- `update_knowledge_base` 在用户确认沉淀后返回成功及 `asset_id`；  
- 可选：将 `activity_review_report_json` 存档供审计。

---

## 附录 A：产品界面（图 1–6）

![图1 全域拉取与报告框架](./assets/activity-review-ui-01.png)

![图2 Tab1 销售数据看板（示例）](./assets/activity-review-ui-02.png)

![图3 Tab1 销售数据看板（变体/同系）](./assets/activity-review-ui-03.png)

![图4 Tab1 销售数据看板（变体/同系）](./assets/activity-review-ui-04.png)

![图5 Tab4 各品类贡献分析](./assets/activity-review-ui-05.png)

![图6 Tab5 总结与建议](./assets/activity-review-ui-06.png)

---

## 附录 B：MCP 工具表（图 7）

![图7 MCP 工具](./assets/activity-review-mcp-07.png)

| 工具名称 | 描述 | 输入参数 | 输出示例 |
|----------|------|----------|----------|
| `fetch_omnichannel_data` | 按活动时间从 POS、小程序、外卖等汇总销售额、订单量、客单价、线上占比等 | `activity_id`, `start_date`, `end_date` | `{"status":"success","data":{"total_sales":458000,"total_orders":8520,"online_ratio":0.404,"atv":53.8}}` |
| `compare_historical_campaigns` | 历史同类型/层级活动横向对比，支撑同比环比归因 | `activity_type`, `metrics[]` | `{"status":"success","data":[{"campaign_name":"双十一","sales":521000,"new_customer_ratio":0.182}]}` |
| `get_user_portrait_insights` | CRM 脱敏画像、新老客、会员等级贡献 | `activity_id` | `{"status":"success","data":{"new_customer_ratio":0.247,"gender_dist":{"female":0.58},"member_arpu":{"tplus":156.8,"normal":46.5}}}` |
| `analyze_category_performance` | 品类销售额占比与核心 SKU 下钻 | `activity_id`, `granularity`, `top_n` | `{"status":"success","data":[{"category":"生鲜果蔬","sales":125000,"ratio":0.27,"top_sku":"智利车厘子"}]}` |
| `update_knowledge_base` | 复盘规则与避坑指南向量化入库 | `report_id`, `extracted_rules[]`, `tags[]` | `{"status":"success","message":"已沉淀至知识库","asset_id":"kg_20260416_01"}` |
