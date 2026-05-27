# 智能排班

> 本文档**板式**与 [skill.md（库存预警示例）](./skill.md) 一致：输入参数 → 执行步骤四段 → **约束/冲突分类表** → **验证标准** → 异常处理 → 完成标准；每步含 **调用工具** 与 JSON 代码块示例。  
> 图 1–7 为产品界面，图 8 为时序图，图 9 为 MCP 工具清单（文末附录嵌入截图）。

---

## 输入参数

| 参数 | 必填 | 说明 |
|------|------|------|
| store_id | 是 | 门店 ID |
| store_name | 否 | 门店名称（展示用） |
| week_start | 是 | 排班周起始日期，如 `2026-05-13` |
| week_end | 是 | 排班周结束日期，如 `2026-05-19` |
| manager_id | 是 | 店长 ID（审核与发布责任人） |
| city | 否 | 天气查询用城市编码或名称，默认取门店配置 |
| trigger_type | 否 | `scheduled`（定时）或 `manual`（店长手动），默认 `scheduled` |
| strategy_hint | 否 | 求解偏好提示，如成本优先、晚高峰保障、新人带教等 |
| staff_pool_scope | 否 | 人员池范围，默认全店在岗人员 |

---

## 执行步骤

### Step 1：触发与数据同步

由定时任务或店长触发后，拉取排班所需的经营数据、外部信号、请假与员工画像、上周任务履约记录。

1. 拉取门店销售与品类趋势（近 7 / 14 / 30 天及 O2O）；  
2. 拉取客流与订单量预测、晚高峰等时段预测；  
3. 拉取天气、节假日、促销与商圈活动对客流的影响；  
4. 同步 OA / 火速请假：已审批请假、调休、加班等；  
5. 拉取员工画像：部门、岗位认证、技能标签、可跨岗范围；  
6. 拉取上周主线/支线任务完成度、现场上传与异常处理记录。

**调用工具**：编排层可并行调用以下 MCP（示例聚合为一次 `phase1_sync` 请求体；宿主实现可直接拆成多次 RPC）。

```json
{
  "tool": "scheduling_phase1_sync",
  "params": {
    "store_id": "<门店ID>",
    "date_range": {
      "week_start": "<week_start>",
      "week_end": "<week_end>"
    },
    "mcp_calls": [
      {
        "tool": "get_store_sales_trend",
        "params": {
          "store_id": "<门店ID>",
          "date_range": "last_30d",
          "category": "all"
        }
      },
      {
        "tool": "get_traffic_prediction",
        "params": {
          "date_range": "<week_start>..<week_end>",
          "store_id": "<门店ID>"
        }
      },
      {
        "tool": "get_weather_calendar",
        "params": {
          "store_id": "<门店ID>",
          "date_range": "<week_start>..<week_end>",
          "city": "<城市>"
        }
      },
      {
        "tool": "get_huosu_leave_records",
        "params": {
          "date_range": "<week_start>..<week_end>",
          "store_id": "<门店ID>",
          "employee_id": null
        }
      },
      {
        "tool": "get_staff_profiles",
        "params": {
          "store_id": "<门店ID>",
          "dept": null,
          "employee_id": null
        }
      },
      {
        "tool": "get_last_week_task_records",
        "params": {
          "store_id": "<门店ID>",
          "date_range": "last_week",
          "employee_id": null
        }
      }
    ]
  }
}
```

**关键输出**：

- 销售与 O2O 趋势、品类峰值线索；  
- 客流与时段预测结构；  
- 天气/节假日/促销信号；  
- 请假与可用人力缺口；  
- 员工技能与认证标签池；  
- 上周履约与异常摘要（用于本周主线/支线建议）。

### Step 2：任务拆解、策略生成与排班求解

在规则引擎内完成班次需求识别、不可用人员剔除、技能与岗位匹配；将工作拆解为 **2 小时颗粒度** 主线/支线任务块；调用 LLM 生成策略说明与风险提示；由排班求解器在劳动规则与成本策略下输出 **全局最优或近似最优** 周方案。

1. 识别早/中/晚班需求与关键高峰窗口；  
2. 过滤请假、不可用时段与认证不符人员；  
3. 按部门需求生成 `generate_task_blocks` 所需输入；  
4. 调用 LLM 产出策略叙述、跨岗支援与风险说明（宿主侧对接大模型）；  
5. 调用排班求解器生成 `plan_id`、总工时、人员覆盖矩阵。

**调用工具**：`generate_task_blocks`（可按员工循环或批量），随后 **`generate_schedule_plan`**。

```json
{
  "tool": "generate_task_blocks",
  "params": {
    "employee_profile": "<单员工画像 JSON>",
    "shift_time": "<例如 14:00-23:00>",
    "dept_demand": "<部门当日需求描述或结构化需求>",
    "task_rules": "<主线/支线规则与优先级>"
  }
}
```

```json
{
  "tool": "generate_schedule_plan",
  "params": {
    "store_id": "<门店ID>",
    "date_range": {
      "week_start": "<week_start>",
      "week_end": "<week_end>"
    },
    "staff_pool": "<人员池 JSON>",
    "traffic_forecast": "<Step1 客流预测>",
    "task_blocks": "<由 generate_task_blocks 汇总>",
    "rules": "<劳动规则与业务策略 JSON>"
  }
}
```

**关键输出**：

- 2 小时颗粒任务块列表（主线/支线）；  
- LLM 策略与风险说明（自然语言 + 结构化字段）；  
- 排班方案 `plan_id`、总人数、总工时、部门覆盖与 AI 动态调优说明（如晚高峰保障、暴雨 O2O 增量等）。

### Step 3：店长审核与手工调整

店长端展示预测客流、编制建议、颗粒任务列表与个人完成度；支持评分、改人、改时段、改任务类型与内容；可触发 **重新生成** 另一套方案（如晚高峰保障版）；每次变更后做 **合规校验**。

1. 展示方案草案与冲突/告警提示；  
2. 店长查看员工详情（完成率、技能标签、上周表现）；  
3. 手工调整排块并提交；  
4. 调用合规校验，若有违规则返回警告或阻断；  
5. 可选：指定 `strategy_type` 重新生成备选方案。

**调用工具**：`validate_compliance`；若有人工修改则调用 `update_manual_schedule`；若需多套方案则调用 `regenerate_schedule_plan`。

```json
{
  "tool": "validate_compliance",
  "params": {
    "draft_schedule_json": "<当前草案 JSON>",
    "labor_rules": "<劳动法规与店内规则>",
    "staff_profiles": "<员工画像列表>"
  }
}
```

```json
{
  "tool": "update_manual_schedule",
  "params": {
    "plan_id": "<plan_id>",
    "employee_id": "<员工ID>",
    "schedule_blocks": "<修改后的时间段与任务块数组>"
  }
}
```

```json
{
  "tool": "regenerate_schedule_plan",
  "params": {
    "current_plan_id": "<plan_id>",
    "strategy_type": "<晚高峰保障版|成本优先|新人带教等>",
    "constraints": "<额外约束 JSON>"
  }
}
```

**关键输出**：

- 合规校验结果（`pass` / 警告 / 阻断原因）；  
- 更新后的草案版本号或 `plan_id`；  
- 备选方案差异说明（如增员、成本增量）。

### Step 4：发布排班与执行反馈

店长 **一键发布** 后，向员工端推送排班工单与任务时间轴；员工确认执行并上传现场材料；系统回写画像与技能标签，为下一轮排班提供输入。

1. 发布方案到员工端渠道；  
2. 按人生成任务卡片（含工单号、班次、主线/支线时间轴）；  
3. 同步员工反馈、照片与完成度；  
4. 更新技能标签与经理评分；  
5. 向店长端回传执行状态与异常。

**调用工具**：`publish_schedule`，并批量或异步调用 `send_employee_task_card`、`sync_employee_feedback`、`update_staff_skill_tags`。

```json
{
  "tool": "publish_schedule",
  "params": {
    "plan_id": "<plan_id>",
    "store_id": "<门店ID>",
    "publish_scope": "<all|dept_list|employee_list>"
  }
}
```

```json
{
  "tool": "send_employee_task_card",
  "params": {
    "employee_id": "<员工ID>",
    "task_card_json": "<含班次、主线/支线、时间轴、工单编号等>"
  }
}
```

```json
{
  "tool": "sync_employee_feedback",
  "params": {
    "employee_id": "<员工ID>",
    "task_id": "<任务或工单ID>",
    "feedback_type": "<photo|progress|exception|rating>",
    "content": "<结构化反馈>"
  }
}
```

```json
{
  "tool": "update_staff_skill_tags",
  "params": {
    "employee_id": "<员工ID>",
    "add_tags": ["<新标签>"],
    "remove_tags": []
  }
}
```

**关键输出**：

- 发布状态与推送人数；  
- 员工任务卡片送达回执；  
- 同步后的完成率、照片数量、异常单；  
- 更新后的技能标签集。

---

## 约束与冲突分类（排班域「诊断分类」）

| 类别 | 典型表现 | 处理优先级建议 |
|------|----------|----------------|
| 技能与岗位不匹配 | 高峰岗位需要认证/技能，可用人员标签不足 | 高 |
| 工时与休息合规风险 | 连续夜班、超工时、休息间隔不足 | 高 |
| 请假与可用人力冲突 | 请假已批但岗位无人顶岗 | 高 |
| 客流与编制错配 | 预测高峰与排班人力峰值不一致 | 中 |
| 跨岗支援过载 | 同一人多次被抽调到支援岗位 | 中 |
| 任务颗粒度缺失 | 未覆盖 2h 主线或支线空档 | 低 |

---

## 验证标准

- 已生成带 `plan_id` 的周排班草案并通过 `validate_compliance`（或已记录需店长确认的豁免项）；  
- 店长端可查看部门筛选、员工维度、2h 颗粒任务列表；  
- 一键发布后，员工端收到任务卡片（含工单号、周期、班次、时间轴）；  
- `sync_employee_feedback` 能写回上周/本周履约数据；  
- 技能标签与评分可回写至 `get_staff_profiles` 数据源；  
- 形成闭环：**上岗完成 → 本周建议 → 员工执行 → 反馈记录**（与时序图一致）。

---

## 异常处理

| 异常场景 | 处理方式 |
|----------|----------|
| OA / 请假接口不可用 | 使用最近一次缓存请假数据，并在周表标注「请假数据可能过期」 |
| WMS / 销售中台超时 | 退避重试；失败则缩小 `date_range` 或降级为近 7 日数据 |
| 天气/节日 API 失败 | 使用默认系数，关闭强依赖天气的加人策略或改为人工确认 |
| 员工画像缺失 | 该员工仅排「待分配/培训」类占位班，需店长补全标签后重算 |
| 求解器无解或超时 | 返回松弛解说明 + 冲突列表，提示店长放宽约束或手工排班 |
| 合规校验不通过 | 阻断发布或强制店长勾选豁免原因后允许发布 |
| 发布渠道失败 | 记录失败名单，支持重试 `publish_schedule` 与补发 `send_employee_task_card` |
| 员工端未确认 | 超时提醒与店长二次通知 |

---

## 完成标准

工作流结束时输出：

- 全局最优（或近似最优）智能排班周表（含部门视图与个人视图）；  
- AI 动态调优策略说明（如晚高峰、暴雨 O2O、请假顶岗等）；  
- 合规校验报告与版本历史（含手工调整记录）；  
- 已发布任务卡片与工单编号列表；  
- 员工执行与反馈同步结果；  
- 更新后的员工技能标签与评分，供下一轮排班使用。

---

## 附录 A：产品界面（图 1–7）

![图1 智能排班求解流程与周表入口](./assets/scheduling-ui-01.png)

![图2 全局最优周表与 AI 动态调优、部门概览](./assets/scheduling-ui-02.png)

![图3 员工维度建议、主线/支线任务与发布入口](./assets/scheduling-ui-03.png)

![图4 个人完成度详情与技能标签](./assets/scheduling-ui-04.png)

![图5 2 小时颗粒任务列表与本周建议](./assets/scheduling-ui-05.png)

![图6 部门筛选与周视图网格](./assets/scheduling-ui-06.png)

![图7 员工端排班工单与任务时间轴](./assets/scheduling-ui-07.png)

---

## 附录 B：时序图（图 8）

![图8 智能排班 Agent 时序图](./assets/scheduling-sequence-08.png)

---

## 附录 C：MCP 工具清单（图 9）

![图9 MCP 工具表](./assets/scheduling-mcp-09.png)

| 工具名称 | 描述 | 主要输入参数 |
|----------|------|----------------|
| `get_huosu_leave_records` | 查询请假/调休/审批记录 | `date_range`, `store_id`, `employee_id` |
| `get_staff_profiles` | 员工画像、认证与技能标签 | `store_id`, `dept`, `employee_id` |
| `get_last_week_task_records` | 上周主线/支线完成与上传 | `store_id`, `date_range`, `employee_id` |
| `get_traffic_prediction` | 客流与 O2O 预测、高峰窗口 | `date_range`, `store_id` |
| `get_store_sales_trend` | 历史销售与品类趋势 | `store_id`, `date_range`, `category` |
| `get_weather_calendar` | 天气、节假日、促销影响 | `store_id`, `date_range`, `city` |
| `generate_task_blocks` | 2h 颗粒主线/支线任务块 | `employee_profile`, `shift_time`, `dept_demand`, `task_rules` |
| `generate_schedule_plan` | 生成排班方案 | `store_id`, `date_range`, `staff_pool`, `traffic_forecast`, `task_blocks`, `rules` |
| `validate_compliance` | 劳动规则与认证合规校验 | `draft_schedule_json`, `labor_rules`, `staff_profiles` |
| `regenerate_schedule_plan` | 按策略重生成备选方案 | `current_plan_id`, `strategy_type`, `constraints` |
| `update_manual_schedule` | 店长手工改班写回 | `plan_id`, `employee_id`, `schedule_blocks` |
| `publish_schedule` | 发布并推送员工端 | `plan_id`, `store_id`, `publish_scope` |
| `send_employee_task_card` | 单人任务卡片下发 | `employee_id`, `task_card_json` |
| `sync_employee_feedback` | 同步照片/进度/异常/评分 | `employee_id`, `task_id`, `feedback_type`, `content` |
| `update_staff_skill_tags` | 增删改技能标签 | `employee_id`, `add_tags`, `remove_tags` |
