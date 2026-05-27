# 智能库存预警

> 本文档**板式**对齐图 1–6 的 Skill 模版（输入参数 → 执行步骤四段 → 诊断分类表 → 验证标准 → 异常处理 → 完成标准；每步含 **调用工具** 与 JSON 代码块示例）。  
> 字段与枚举以 [inventory_warning_skill.json](./inventory_warning_skill.json) 为准；扩展说明、术语与 `checks` 详解见 [智能库存预警.md](./智能库存预警.md)。

---

## 输入参数

| 参数 | 必填 | 说明 |
|------|------|------|
| store_id | 是 | 门店 ID 或门店编码 |
| store_name | 是 | 门店名称 |
| manager_id | 是 | 店长 ID 或任务默认接收人 ID |
| trigger_time | 否 | 定时触发时刻，默认 `09:00` |
| sku_scope | 否 | 巡检 SKU 范围，默认 `all` |
| category_scope | 否 | 巡检品类；省略表示全品类 |
| warning_type | 否 | 预警类型过滤；省略表示不按类型过滤 |
| date_range | 否 | 主分析窗口，默认最近 30 天 |
| confidence_threshold | 否 | 自动建任务门控，默认 `0.75`（0～1） |

---

## 执行步骤

### Step 1：收集数据

在按 `trigger_time` 触发的巡检周期内（未配置则默认每日 `09:00`），于向店长推送预警前，拉取与本门店相关的经营与外部数据。

1. 收集 POS 销售数据：近 7 / 14 / 30 天销量、销售额、动销趋势；
2. 收集实时库存：当前库存、可售库存、安全库存、锁定库存；
3. 收集商品批次与保质期：生产日期、到期日、剩余保质期；
4. 收集采购与在途：采购单、供应商到货周期、在途库存；
5. 收集外部需求信号：天气、节假日、周边客流、促销活动；
6. 收集历史预警与任务执行记录。

**调用工具**：`collect_inventory_context`

```json
{
  "tool": "collect_inventory_context",
  "params": {
    "store_id": "<门店ID>",
    "store_name": "<门店名称>",
    "manager_id": "<店长ID>",
    "trigger_type": "scheduled",
    "trigger_time": "09:00",
    "date_range": "last_30_days",
    "sku_scope": "all",
    "category_scope": "<可选；省略或空表示全品类>",
    "warning_type": "<可选；省略或空表示不按类型过滤>",
    "confidence_threshold": 0.75,
    "data_types": [
      "pos_sales",
      "real_time_inventory",
      "sku_batch",
      "purchase_order",
      "supplier_lead_time",
      "in_transit_stock",
      "weather",
      "holiday",
      "passenger_flow",
      "promotion",
      "historical_warning",
      "task_execution_record"
    ]
  }
}
```

**关键输出**：

- 门店基础信息；
- 近 7 / 14 / 30 天销售趋势；
- 当前库存、可售库存、安全库存；
- 商品批次与保质期；
- 采购单、在途库存、供应商到货周期；
- 天气、节假日、客流、促销等外部信号；
- 历史预警与任务处理记录。

### Step 2：诊断原因

基于 Step 1 的结构化数据进行规则与模型分析，给出可解释的根因、等级、分数及是否建议建任务。

1. 计算库存比例、与安全库存的差值、可售天数；
2. 判断是否低于安全库存线；
3. 在 `sellable_days_less_than_supplier_lead_time` 为 `true` 时，判断可售天数相对到货周期是否构成断货风险；
4. 判断是否达到临期消耗比例阈值；
5. 结合外部信号判断是否需求激增；
6. 判断系统库存与实物是否存在异常差异；
7. 判断是否滞销积压；
8. 与知识库 SOP、历史案例做相似度匹配；
9. 输出风险列表，并将每条风险的预测置信度与 `confidence_threshold` 比较，得到「自动建任务 / 仅观察」建议。

**调用工具**：`diagnose_inventory_warning`

```json
{
  "tool": "diagnose_inventory_warning",
  "params": {
    "store_id": "<门店ID>",
    "sales_data": "<由 Step 1 产出的 POS 聚合>",
    "inventory_data": "<由 Step 1 产出的库存快照>",
    "batch_data": "<由 Step 1 产出的批次>",
    "purchase_data": "<由 Step 1 产出的采购与在途>",
    "external_signals": {
      "weather": "<天气>",
      "holiday": "<节假日>",
      "passenger_flow": "<客流>",
      "promotion": "<促销>"
    },
    "rag_sources": [
      "replenishment_sop",
      "near_expiry_handling_rule",
      "inventory_loss_checklist",
      "supplier_policy",
      "promotion_policy",
      "store_operation_sop"
    ],
    "risk_types": [
      "low_stock",
      "stockout_forecast",
      "near_expiry",
      "demand_surge",
      "abnormal_loss",
      "overstock"
    ],
    "thresholds": {
      "low_stock_ratio": 0.2,
      "sellable_days_less_than_supplier_lead_time": true,
      "near_expiry_ratio": 0.8,
      "demand_surge_ratio": 0.2,
      "stock_difference_ratio": 0.08,
      "overstock_turnover_days": 30
    },
    "confidence_threshold": 0.75
  }
}
```

**诊断分类**：

| 根因类别 | 典型表现 | 置信度要求 |
|----------|----------|------------|
| 安全库存不足 | 当前库存低于安全库存线，库存比例小于 20% | ≥ 80% |
| 断货风险 | 可售天数相对到货周期处于不利区间 | ≥ 85% |
| 临期风险 | 保质期消耗超过 80%，且库存仍较高 | ≥ 80% |
| 需求激增 | 外部信号与销量预示需求上涨超过 20% | ≥ 70% |
| 异常损耗 | 系统账与实物差异超过 8% | ≥ 75% |
| 滞销积压 | 库存高、动销低，周转天数超过 30 天 | ≥ 70% |
| 供应延迟 | 预计到货时间晚于按当前库存推算的可售耗尽时间 | ≥ 75% |
| 重复预警 | 同一 SKU 在 48 小时内多次触发同类风险 | ≥ 70% |

**关键输出**：

- 风险 SKU 列表；
- 风险根因与类型；
- 风险等级（P0～P3）与 Risk Score；
- 触发原因与关键证据；
- 匹配到的 SOP 或历史案例；
- 是否建议创建火速任务；
- 每条风险的预测置信度及与 `confidence_threshold` 比较后的处置建议。

### Step 3：执行处理

依据 Step 2 的风险列表生成日报文案与任务草稿；高影响动作须在 `confirm_required` 为 `true` 时由店长确认后再派发。

**安全库存不足**

1. 生成补货建议与任务草稿；
2. 按近 7 / 14 / 30 天销量给出补货量区间；
3. 到货周期过长时，建议大仓或邻店调拨；
4. 对高优先级 SKU 标注加急采购。

**断货风险**

1. 估算预计断货时点；
2. 与供应商承诺到货比对；
3. 若将断货早于到货，生成加急补货或调拨草稿；
4. 通知采购负责人。

**临期风险**

1. 优先上架与陈列调整；
2. 高曝光位与关联陈列；
3. 必要时生成折扣或临期清理任务草稿。

**需求激增**

1. 上调备货建议并写入日报；
2. 端架、冷柜、入口等资源位建议；
3. 提醒采购跟踪；
4. 对未来 48 小时销量设定跟踪提醒。

**异常损耗**

1. 二次盘点任务草稿；
2. 核对收货、上架、报损、退货；
3. 账实对比；
4. 持续差异则升级人工核查。

**滞销积压**

1. 下调后续采购建议；
2. 陈列调整建议；
3. 组合促销或折扣清理建议；
4. 对长期低动销 SKU 给出淘汰或收缩建议。

**调用工具**：`execute_inventory_resolution`

```json
{
  "tool": "execute_inventory_resolution",
  "params": {
    "store_id": "<门店ID>",
    "manager_id": "<店长ID>",
    "risk_items": "<Step 2 输出的风险列表>",
    "fix_type": "<补货|调拨|临期处理|盘点|促销|供应商跟进|滞销清理>",
    "confirm_required": true,
    "task_channel": "huosu_chat",
    "task_generation_rules": {
      "create_task_for_levels": ["P0", "P1"],
      "mark_observation_for_levels": ["P2", "P3"],
      "allow_manager_edit": true,
      "allow_batch_dispatch": true
    },
    "task_detail": {
      "task_source": "inventory_warning_skill",
      "risk_level": "<P0|P1|P2|P3>",
      "risk_score": "<风险分>",
      "sku_id": "<SKU ID>",
      "sku_name": "<商品名称>",
      "trigger_reason": "<触发原因>",
      "evidence": "<关键证据>",
      "action_plan": "<处理方案>",
      "owner": "<负责人>",
      "deadline": "<截止时间>"
    }
  }
}
```

**关键输出**：

- 自然语言库存预警日报；
- 火速任务卡片；
- 补货、调拨、临期、盘点、促销、供应商跟进等任务建议；
- 待店长确认的任务列表。

### Step 4：验证结果

在任务进入已完成或部分完成后，校验库存与经营指标是否恢复，并做短时复发监控。

1. 核对任务完成态；
2. 库存是否回到安全线以上；
3. 可售天数是否回到策略安全区间；
4. 临期是否已处理或进入清理流程；
5. 账实差异是否收敛或已升级核查；
6. 促销、调拨是否生效；
7. 销量是否企稳；
8. 48 小时窗口内观察是否复发；
9. 将验证结果写入规则与模型反馈通道。

**调用工具**：`verify_inventory_resolution`

```json
{
  "tool": "verify_inventory_resolution",
  "params": {
    "store_id": "<门店ID>",
    "task_ids": ["<任务ID_1>", "<任务ID_2>"],
    "checks": [
      "task_completed",
      "stock_recovered",
      "sellable_days_safe",
      "near_expiry_handled",
      "inventory_difference_fixed",
      "promotion_effective",
      "transfer_completed",
      "sales_stability",
      "risk_no_recurrence",
      "feedback_updated"
    ],
    "monitor_hours": 48
  }
}
```

**验证标准**：

- 店长已收到自然语言库存预警日报；
- P0 / P1 风险已生成火速任务卡片（若策略要求）；
- 任务卡片含风险等级、风险分、触发原因、关键证据、处理方案、负责人、截止时间；
- 店长确认后任务已成功派发；
- 责任人完成约定动作（补货、调拨、临期处理、盘点、促销等）；
- 库存与可售天数恢复策略要求；
- 临期与差异按策略闭环；
- 48 小时内未复发同级风险；
- 任务与验证结果已回流至规则与模型侧。

---

## 异常处理

| 异常场景 | 处理方式 |
|----------|----------|
| 无法获取库存数据 | 标记数据异常，创建人工盘点任务 |
| 销售数据同步延迟 | 使用最近一次成功同步，并在日报标注数据时点 |
| 商品批次数据缺失 | 降级为不做临期判断的普通库存预警 |
| 采购单数据缺失 | 使用供应商默认到货周期估算断货风险 |
| 天气 API 失败 | 使用默认需求系数，保留基础库存判断 |
| 节假日 API 失败 | 使用普通工作日需求系数 |
| 客流数据缺失 | 不参与需求激增分支，仅依赖销量趋势 |
| 促销数据缺失 | 不计算促销增量，仅用历史销量外推 |
| 负责人为空 | 默认派发给 `manager_id` 对应店长，由其再分配 |
| 任务派发失败 | 存为待办草稿并通知店长手动处理 |
| 风险置信度低于 `confidence_threshold` | 不自动创建任务，仅在日报标为观察项 |
| 同一 SKU 重复触发同类预警 | 合并为单条风险，避免重复派发 |
| 任务完成后风险复发 | 升级为二次预警并建议人工介入 |
| 诊断结果冲突 | 标记需人工确认，不自动生成执行类任务 |
| 库存或上游接口超时 | 退避重试；超限则记录异常并在日报标注「数据可能不完整」 |
| 接口限流（如 HTTP 429） | 降并发、延长间隔重试；仍失败则降级可用数据源并留痕 |

---

## 完成标准

工作流结束时输出：

- 库存风险分析报告；
- 自然语言库存预警日报；
- 风险 SKU 列表；
- 风险根因分析；
- 风险等级与风险分；
- 匹配到的 SOP 或历史案例；
- 处理方案；
- 火速任务卡片；
- 任务派发记录；
- 任务完成验证结果；
- 48 小时稳定性监控结果；
- 规则与模型反馈记录。

---

## 附录 A：版式参照（图 1–6 模版截图）

以下为你提供的**原文档结构**截图，便于对照本 `skill.md` 的章节与样式。

![模版图1 标题与输入参数、Step1](./assets/template-ref-01.png)

![模版图2 Step2 诊断与工具调用](./assets/template-ref-02.png)

![模版图3 诊断分类表](./assets/template-ref-03.png)

![模版图4 Step3 执行与工具调用](./assets/template-ref-04.png)

![模版图5 Step4 验证与工具调用](./assets/template-ref-05.png)

![模版图6 验证标准、异常处理、完成标准](./assets/template-ref-06.png)

---

## 附录 B：MCP 工具（与编排映射）

| 工具名称 | 描述 |
|----------|------|
| `wms_inventory_query` | 库存、可售、安全库存、到货周期 |
| `pos_sales_query` | 销量与动销趋势（7d/14d/30d） |
| `batch_expiry_query` | 批次与效期 |
| `amap_weather_query` | 高德天气与预报 |
| `mirror_hot_trend_query` | 魔镜热度与趋势 |
| `inventory_rule_engine` | 低库存、临期、可售天数等规则判定 |
| `llm_alert_report_generate` | 自然语言日报与结构化建议 |
| `task_dispatch_create` | 工单生成与派发 |

产品界面与时序图见 `./assets/skill-ui-*.png`、`skill-sequence-diagram.png`（若已纳入仓库）。
