# 业绩缺口预警（门店业绩深度诊断）

> 本文档**板式**与 [skill.md（库存预警示例）](./skill.md) 一致：输入参数 → 执行步骤四段 → **诊断/归因分类表** → **验证标准** → 异常处理 → 完成标准；每步含 **调用工具** 与 JSON 代码块示例。  
> 图 1–3 为产品界面（参数录入、诊断进度与核心指标卡、深度趋势与 AI 建议），图 4 为时序图，图 5 为 MCP 工具清单（文末附录嵌入截图）。  
> 说明：用户消息中「图 1–3 为智能排班」系口误；本 Skill 对应 **业绩缺口预警诊断** 产品流。

---

## 输入参数

| 参数 | 必填 | 说明 |
|------|------|------|
| store_id | 是 | 门店 ID |
| store_name | 否 | 门店名称（展示用，如「朝阳公园门店」） |
| evaluation_date | 是 | 当前评估日期，如 `2026-04-20` |
| monthly_sales_target_10k | 是 | 月度销售目标，单位 **万元** |
| completed_performance_10k | 是 | 截至评估日已完成业绩，单位 **万元** |
| manager_id | 否 | 店长或默认接收人 ID（任务下发用） |
| city | 否 | 门店所在城市（若后续扩展天气/商圈接口） |
| strategy_regenerate_hint | 否 | 用户点击「重新生成建议」时的偏好说明 |

---

## 执行步骤

### Step 1：确认业务参数并拉取经营数据

业务人员在 Agent 中触发「业绩缺口预警」后，界面弹出 **输入业务参数** 卡片；用户核对评估日期、月度目标、已完成业绩并点击 **确认并生成方案**。Agent 在隐藏表单、进入分析态后，并行拉取 POS / O2O 流水结构、高频缺货与损耗告警、同级门店对标数据。

1. 拉取门店销售流水明细：分渠道、分品类的销售占比与环比变化；  
2. 拉取库存侧异常：高频缺货、重点时段缺货率、异常损耗提示；  
3. 拉取横向对标：同级店或商圈内门店的核心指标均值与本店差距。

**调用工具**：编排层可一次聚合为 `performance_gap_phase1_sync`（示例）；宿主实现可直接拆成多次真实 MCP 调用。

```json
{
  "tool": "performance_gap_phase1_sync",
  "params": {
    "store_id": "<门店ID>",
    "evaluation_date": "<评估日 YYYY-MM-DD>",
    "business_context": {
      "monthly_sales_target_10k": 500,
      "completed_performance_10k": 280
    },
    "mcp_calls": [
      {
        "tool": "get_store_revenue_details",
        "params": {
          "date_range": "<当月1日..evaluation_date>",
          "store_id": "<门店ID>"
        }
      },
      {
        "tool": "get_inventory_alerts",
        "params": {
          "date_range": "<与流水分析窗口一致，如近30天或当月>",
          "store_id": "<门店ID>",
          "category": "all"
        }
      },
      {
        "tool": "get_peer_benchmarks",
        "params": {
          "store_id": "<门店ID>",
          "metric_type": "month_completion_rate"
        }
      }
    ]
  }
}
```

**关键输出**：

- 分品类、分渠道的销售结构与环比（如休食环比下降）；  
- 高频缺货条目、时段与缺货率（如叶菜晚高峰缺货）；  
- 同级/商圈平均完成率与本店差距（如大盘 72.5% vs 本店 56.0%）。

---

### Step 2：缺口测算、归因溯源与策略组合（规则 + LLM）

在 Agent 内完成：目标与时间进度的剪刀差测算、**剩余缺口**、**当月剩余天数**、**后续日均需达成**；对比历史日均产出，给出「需在剩余 X 天内日均提升 Y%」类结论；结合 Step 1 的结构化数据，调用 **大模型** 完成归因段落与 **干预策略组合**（与界面「深度业绩诊断进行中」四步及报告卡片字段对齐）。

1. 提取当月门店流水分布（可由 Step 1 数据归纳）；  
2. 测算日均销售缺口与线性外推下的达标压力；  
3. 定位业绩脱落品类与渠道（生鲜、高毛利休食等）；  
4. 生成可落地的干预策略组合（生鲜补货防线、周末热点引流、沉睡会员唤醒等）。

**调用工具**：非图 5 表内 MCP，由 **宿主 LLM 服务** 消费 Step 1 汇总 JSON 与业务参数，产出结构化诊断稿（字段建议与 UI 卡片一致）。以下仅为 **约定请求体示例**。

```json
{
  "tool": "llm_synthesize_performance_gap_report",
  "params": {
    "store_id": "<门店ID>",
    "evaluation_date": "<评估日>",
    "monthly_sales_target_10k": 500,
    "completed_performance_10k": 280,
    "revenue_details": "<get_store_revenue_details 返回>",
    "inventory_alerts": "<get_inventory_alerts 返回>",
    "peer_benchmarks": "<get_peer_benchmarks 返回>",
    "llm_tasks": [
      "measure_gap_and_remaining_days",
      "compute_required_daily_average",
      "locate_underperforming_categories",
      "generate_intervention_strategy_mix"
    ],
    "output_schema": {
      "risk_level": "经营高风险|经营中风险|经营低风险",
      "completion_rate_pct": 56.0,
      "remaining_gap_10k": 220.0,
      "remaining_days_in_month": 10,
      "required_daily_10k": 22.0,
      "historical_avg_daily_10k": 14.0,
      "required_uplift_pct_vs_history": 57.1,
      "attribution_bullets": ["<根因要点1>", "<根因要点2>", "<根因要点3>"],
      "ai_suggestion_cards": [
        {
          "title": "<策略标题>",
          "logic": "<策略逻辑说明>",
          "owner_dept": "<生鲜部|营运部|营销系统>",
          "action_type": "dispatch_task|one_click_execute"
        }
      ]
    }
  }
}
```

**诊断 / 归因分类**：

| 类别 | 典型表现 | 置信度 / 说明 |
|------|----------|----------------|
| 目标进度剪刀差 | 完成率明显低于时间进度；剩余日均远高于历史日均 | 以规则计算为主，辅以 LLM 叙述 |
| 生鲜高频缺货致损 | 指定品类在高峰时段缺货率高，流水与客诉侧可交叉印证 | 结合 `get_inventory_alerts` |
| 高毛利品类脱落 | 分品类销售环比显著下滑（如休食 -12.5%） | 结合 `get_store_revenue_details` |
| 横向落后大盘 | 本店完成率低于 `peer_avg_completion` 所代表的对标带 | 结合 `get_peer_benchmarks` |
| 渠道结构恶化 | O2O 占比与毛利结构异常（由流水明细归纳） | 结合 `get_store_revenue_details` |
| 策略组合待校验 | 促销、发券、满减等组合尚未过风控 | 进入 Step 3 `validate_strategy_draft` |

**关键输出**：

- 诊断进度四步的完成态（可映射为前端步骤条）；  
- 核心指标卡：风险等级、当前完成率、剩余缺口、剩余天数、日均需达成及压力说明；  
- **深度趋势与根因溯源** 文案列表；  
- **AI 建议** 卡片列表（含责任部门与动作类型）。

---

### Step 3：受众圈选、策略风控校验与任务草稿

对涉及 **沉睡会员唤醒、发券、满减** 等营销类建议，先调用 `query_crm_audience` 获取可触达人群规模；将全部拟执行策略（含营运、生鲜任务参数）组装为 `strategy_json`，调用 **`validate_strategy_draft`** 做毛利与风控校验；未通过则返回修订建议，通过则标记可下发。

1. 对「沉睡 TPLUS」类卡片拉取受众规模与标签；  
2. 汇总促销满减、券规则、补货参数等到统一策略草案；  
3. 风控与毛利门禁校验；  
4. 生成待店长确认的「下发任务 / 一键执行」载荷。

**调用工具**：`query_crm_audience`（按需）、`validate_strategy_draft`。

```json
{
  "tool": "query_crm_audience",
  "params": {
    "store_id": "<门店ID>",
    "radius_km": 3,
    "inactive_days": 30
  }
}
```

```json
{
  "tool": "validate_strategy_draft",
  "params": {
    "strategy_json": {
      "store_id": "<门店ID>",
      "evaluation_date": "<评估日>",
      "cards": [
        {
          "type": "fresh_replenishment_threshold",
          "detail": "<补货阈值调整说明>"
        },
        {
          "type": "weekend_promotion_bundle",
          "detail": "<满减与陈列方案>"
        },
        {
          "type": "dormant_member_coupon",
          "audience": "<query_crm_audience 返回摘要>",
          "detail": "<券规则>"
        }
      ]
    }
  }
}
```

**关键输出**：

- 受众规模（如 TPLUS 沉睡约 850 人）；  
- 校验状态 `pass` / `fail`、风险提示与预估 ROI（如 `roi_est`）；  
- 通过校验后的 **任务草稿 ID 列表**（由宿主任务中台生成，本文不强制 MCP 名）。

---

### Step 4：报告呈现、二次交互与闭环

Agent 将 LLM 结构化结果渲染为 **门店业绩深度诊断报告**（含进度区、指标卡、趋势归因、AI 建议）。用户可点击 **下发任务**、**一键执行** 或 **重新生成部分建议**；二次交互由 Agent 更新状态并回写 UI（时序图 12–15 步）。

1. 推送完整报告至店长端；  
2. 处理任务派发 / 营销一键执行回调；  
3. 若用户要求重新生成，携带 `strategy_regenerate_hint` 重复 Step 2–3 局部或全量；  
4. 可选：在后续经营日再次调用 `get_store_revenue_details` 做 **日均达成回顾**（与验证标准呼应）。

**调用工具**：以 **宿主任务中台 / 营销执行接口** 为主（图 5 未单独列出）；验证回顾可复用 `get_store_revenue_details`。

```json
{
  "tool": "get_store_revenue_details",
  "params": {
    "date_range": "<评估日次日..月末或下一检查点>",
    "store_id": "<门店ID>"
  }
}
```

**验证标准**：

- 用户已在界面确认评估日期、月度目标、已完成业绩；  
- Step 1 三类 MCP 均已成功返回或已按异常处理降级说明；  
- 报告含：风险等级、完成率、剩余缺口、剩余天数、日均需达成、历史日均对比与提升比例；  
- 根因溯源至少覆盖「缺货 / 品类 / 对标」中两类以上证据链；  
- AI 建议卡片含责任方与动作类型，且已通过 `validate_strategy_draft`（若策略含促销发券）；  
- 用户触发下发或一键执行后，宿主返回成功或明确失败原因；  
- 可选：在月末前至少一次用流水数据复核日均达成是否朝目标收敛。

---

## 异常处理

| 异常场景 | 处理方式 |
|----------|----------|
| 用户未填或漏填必填参数 | 阻断分析，保持表单开启并提示补全 |
| `get_store_revenue_details` 超时或失败 | 重试；仍失败则报告标注「流水数据不完整」，仅展示目标剪刀差与人工建议模板 |
| `get_inventory_alerts` 无数据 | 归因中不展示缺货类要点，或标注「缺货数据暂不可用」 |
| `get_peer_benchmarks` 失败 | 省略横向对比段落，避免杜撰大盘数值 |
| LLM 返回非 JSON / 字段缺失 | 重试一次；失败则降级为规则计算指标 + 简短固定话术 |
| `query_crm_audience` 失败 | 营销类卡片改为「待圈选」状态，不展示具体人数 |
| `validate_strategy_draft` 未通过 | 展示风控原因与修订建议，不启用一键执行 |
| 任务中台派发失败 | 保留草稿并通知店长手动处理 |
| 用户连续点击重新生成 | 节流与版本号递增，避免重复提交 |

---

## 完成标准

工作流结束时输出：

- 已确认的输入业务参数快照；  
- 门店业绩深度诊断报告（含进度、核心指标、趋势与归因、AI 建议）；  
- MCP 原始数据摘要引用（便于审计）；  
- 策略风控校验结果；  
- 已派发或待派发的任务 / 营销执行记录；  
- 若执行了验证回顾：后续窗口内的流水摘要与是否朝目标收敛的结论。

---

## 附录 A：产品界面（图 1–3）

![图1 输入业务参数](./assets/performance-gap-ui-01.png)

![图2 诊断进度与核心指标卡](./assets/performance-gap-ui-02.png)

![图3 深度趋势、归因与 AI 建议](./assets/performance-gap-ui-03.png)

---

## 附录 B：时序图（图 4）

![图4 业绩缺口预警时序](./assets/performance-gap-sequence-04.png)

---

## 附录 C：MCP 工具表（图 5）

![图5 MCP 工具](./assets/performance-gap-mcp-05.png)

| 工具名称 | 描述 | 输入参数 | 输出示例 |
|----------|------|----------|----------|
| `get_store_revenue_details` | 门店销售流水明细：分渠道、分品类占比及环比变化 | `date_range`, `store_id` | `[{"category":"休食","trend":"环比下降12.5%","o2o_ratio":"60%"}]` |
| `get_inventory_alerts` | 高频缺货与异常损耗告警 | `date_range`, `store_id`, `category` | `[{"item":"叶菜类","time":"晚高峰","oos_rate":"5.2%"}]` |
| `get_peer_benchmarks` | 同级店或商圈横向对标 | `store_id`, `metric_type` | `{"peer_avg_completion":"72.5%","gap":"-16.5%"}` |
| `query_crm_audience` | 按半径与沉睡天数圈选会员受众 | `store_id`, `radius_km`, `inactive_days` | `[{"type":"TPLUS沉睡","count":850}]` |
| `validate_strategy_draft` | 干预策略草案风控与毛利校验 | `strategy_json` | `{"status":"pass","roi_est":"+15%"}` |
