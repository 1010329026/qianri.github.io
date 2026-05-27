# 超市经理 Agent · 意图分级与承接矩阵（全量补齐）

> 表头对齐你提供的模版：**一级意图**｜**二级意图**｜**意图描述**｜**典型表达举例**｜**意图层级与边界**｜**对应承接动作**。  
> 五类 **技能（Skill）** 与仓库文档一一对应；**问答助手** 按业务常见子意图展开，便于路由与权限控制。  
> 与首层提示词联动：[超市经理Agent-意图识别与路由提示词.md](./超市经理Agent-意图识别与路由提示词.md)。

---

## 一、技能类意图（Agent 8002 · 多步编排）

下列二级意图均映射 `intent_type=技能意图` 与稳定 `skill_id`（见文末对照）。

| 一级意图 | 二级意图 | 意图描述 | 典型表达举例 | 意图层级与边界 | 对应承接动作 |
|----------|----------|----------|--------------|----------------|--------------|
| 人员与组织管理 | **智能排班** | 结合请假、客流预测、技能与劳动规则，生成/调整/解释门店多部门周排班，并支持审核发布与员工工单。 | 「智能排班」「生成 5.13–5.19 全店周表」「晚高峰保障版再来一版」「一键发布排班」「谁可以支援 O2O」 | **合规优先**：须满足劳动法规与店内规则；违规改班须拦截或提示确认。**数据依赖**：OA 请假、员工画像、客流/天气等；缺数据时降级并标注。**不越权**：不代替店长签字，仅生成草案与校验结果。 | 触发 `scheduling_phase1_sync`（或并行 `get_store_sales_trend` / `get_traffic_prediction` / `get_weather_calendar` / `get_huosu_leave_records` / `get_staff_profiles` / `get_last_week_task_records`）→ `generate_task_blocks` + `generate_schedule_plan` → `validate_compliance` / `update_manual_schedule` / `regenerate_schedule_plan` → `publish_schedule` / `send_employee_task_card` / `sync_employee_feedback` / `update_staff_skill_tags`。详见 [智能排班skill.md](./智能排班skill.md)。 |
| 营销与活动管理 | **促销活动与活动页（促销方案 AI 设计）** | 基于全网热点与本地 SKU 库存交叉分析，完成参数填槽、营销 JSON、主视觉与多尺寸延展、楼层文案与配图、资产打包及审批推送。 | 「促销活动」「创建活动页」「春季轻食大促主视觉 + 楼层条」「推送任务给李总监审核」 | **内容生成边界**：系统内改价、改促销规则须人工/风控审批；Agent 产出方案与物料草案。**版权与合规**：引用外链须带溯源；生图需过审。**不替代**：天易/ CMS 最终上架由 `system_publish_mcp` 在审批通过后执行。 | `web_search_mcp` + `sku_inventory_rag_mcp` → LLM 企划 JSON + Nano Banana Pro 主视觉与延展 → 楼层并发文案与楼层生图 → `multimodal_layout_qa`（或等价校验）→ `package_activity_assets` → `send_activity_approval_card` →（同意）`system_publish_mcp`；成功模式 `memory_save_success_pattern`。详见 [活动页创建skill.md](./活动页创建skill.md)。 |
| 营销与活动管理 | **活动复盘与沉淀** | 对指定活动进行全渠道经营复盘，输出五 Tab 报告（销售、效果对比、用户洞察、品类贡献、总结与建议），支持 PDF 与一键知识沉淀。 | 「活动复盘」「2025 元旦活动复盘报告」「导出 PDF」「一键沉淀至知识中心」 | **数据闭环依赖**：依赖 POS / O2O / 会员等闭环数据；缺失时 Tab 内显式标注。**只读分析为主**：不在本 Skill 内直接改订货/排班，仅产出建议与知识条目。**排序与展示**：品类榜按占比降序；Tab1 指标与折线图以产品契约为准。 | `fetch_omnichannel_data` → 并行 `compare_historical_campaigns`、`get_user_portrait_insights`、`analyze_category_performance` → `llm_compose_activity_review_report`（宿主）→ 前端五 Tab + 导出 PDF → `update_knowledge_base`。详见 [活动复盘skill.md](./活动复盘skill.md)。 |
| 业务诊断与干预 | **业绩缺口预警** | 基于评估日、月度目标与已完成业绩，测算缺口与日均需达成，结合流水/缺货/对标做归因，并生成可下发的策略卡片（含营销受众圈选与风控校验）。 | 「业绩缺口预警」「月目标 500 万才完成 280 万怎么办」「剩余 10 天每天要卖多少」 | **建议不代执行**：输出预警、归因与策略草案；促销发券等须 `validate_strategy_draft` 通过。**不对赌结果**：预测与 ROI 为估算。**隐私**：CRM 圈选为脱敏聚合。 | `performance_gap_phase1_sync`（内嵌 `get_store_revenue_details` / `get_inventory_alerts` / `get_peer_benchmarks`）→ LLM 合成报告 → 按需 `query_crm_audience` + `validate_strategy_draft` → 任务/营销宿主派发；回顾可复查流水 MCP。详见 [业绩缺口预警skill.md](./业绩缺口预警skill.md)。 |
| 业务诊断与干预 | **智能库存预警** | 定时或手动巡检门店库存与外部信号，诊断低库存、断货、临期、需求激增等风险，生成日报与火速任务，并支持完成验证。 | 「智能库存预警」「跑库存巡检」「临期 SKU 列表」「生成补货任务」 | **ERP/库存写权限**：Agent 不直接改账面库存；跨店调拨依赖 ERP 能力边界。**置信度门控**：低于阈值仅观察不自动建任务。**重复合并**：同类风险合并派发。 | `collect_inventory_context`（或等价多数据源聚合）→ `diagnose_inventory_warning` → `execute_inventory_resolution` → `verify_inventory_resolution`。详见 [skill.md](./skill.md)、[智能库存预警.md](./智能库存预警.md)。 |

---

## 二、问答类意图（通用问答 · 无固定 skill_id）

`intent_type=问答意图`，`output_format=null`。下列 **二级意图** 为产品/运营常用子类，便于埋点与路由到不同知识域（仍可由同一问答 Agent 承接）。

| 一级意图 | 二级意图 | 意图描述 | 典型表达举例 | 意图层级与边界 | 对应承接动作 |
|----------|----------|----------|--------------|----------------|--------------|
| 问答助手 | **业务 SOP 问答** | 回答门店日常规范、操作流程、生鲜退换、清洁消毒等「怎么做」类问题。 | 「生鲜退货流程」「闭店清洁检查表在哪」 | **以知识库为准**：无依据则明确「未检索到」；不编造内部制度版本。**与技能区分**：未要求「跑巡检/生成日报」则不走库存 Skill。 | 知识库 / iwiki / 企业文档检索 → 引用条款作答 → 可选「转任务」入口（跳转相关 Skill）。 |
| 问答助手 | **商品知识查询** | 回答储存条件、保质期、陈列标准、营养成分等商品说明书类问题。 | 「车厘子怎么储存」「这款牛奶开封后多久喝完」 | **严格限手册**：仅已有商品资料；禁止捏造批次与效期。**不替代质检**：涉及食品安全事故须引导人工上报。 | 商品主数据 / 说明书 RAG → 结构化短答 + 免责声明。 |
| 问答助手 | **合同与供应商查询** | 查询配送时效、合同条款、对账周期等（受权限控制）。 | 「供应商 A 合同里配送 SLA 是多少」 | **权限隔离**：采购价、返利等敏感字段按角色脱敏或拒绝。**不替代法务**：争议性解释引导法务。 | 合同与主数据查询（带权限校验）→ 脱敏展示 → 审计留痕。 |
| 问答助手 | **突发事件与客诉处置** | 提供停电、地滑、客诉升级等场景的应急话术与上报路径。 | 「顾客在卖场摔倒怎么处理」「全场停电找谁」 | **人命优先**：急救、119/120 优先展示。**不虚构联系人**：应急电话以知识库配置为准。 | 应急预案卡片 → 值班表 / 电话 → 可选生成「客诉记录草稿」（宿主工单）。 |
| 问答助手 | **IT 系统与设备支持** | SaaS、PDA、打印机、网络等轻量排障与入口指引。 | 「PDA 扫不上码」「打印机卡纸」 | **与业务 Skill 解耦**：不自动触发排班/库存 Skill；复杂故障引导「设备报修」工单。**不远程操控设备**。 | FAQ / 设备运维知识库 → 分步排障 → 跳转报修或 IT 工单。 |

---

## 三、工具类意图（Agent 8001 · 单次 MCP）

用户只要 **一次查询/一次写入**、且不构成上表完整 Skill 时，归 **工具意图**。典型二级意图（`intent_category` 示例）与承接动作如下（具体 `tool` 由 8001 选择）。

| 一级意图（归纳） | 二级意图（示例） | 意图描述 | 典型表达举例 | 边界 | 对应承接动作 |
|------------------|------------------|----------|--------------|------|--------------|
| 数据速查 | 全渠道流水快照 | 仅拉取短周期销售聚合，不要完整复盘报告。 | 「查一下上周本店全渠道销售额」 | 不自动生成五 Tab、不调用 LLM 长报告。 | `fetch_omnichannel_data` 单次调用。 |
| 数据速查 | 历史活动指标对比 | 仅要对比表，不要复盘叙述与 PDF。 | 「把去年双十一和今年元旦的销售额对比给我」 | 无「复盘」「沉淀」「建议」执行意图时不走活动复盘 Skill。 | `compare_historical_campaigns`。 |
| 数据速查 | 会员画像一眼 | 仅要 TPLUS/新老客比例等。 | 「这次活动新客占比多少」 | 无多 Tab 装配需求。 | `get_user_portrait_insights`。 |
| 数据速查 | 品类贡献速查 | 仅要品类占比与 TOP SKU。 | 「元旦档期生鲜占比多少」 | 无总结与知识沉淀。 | `analyze_category_performance`。 |
| 知识写入 | 知识库单条写入 | 用户已整理好条文，仅写入。 | 「把这条陈列规则写进知识库」 | 无自动提炼则不走复盘 Skill 的 LLM 提炼链路。 | `update_knowledge_base`。 |
| 数据速查 | 业绩相关单工具 | 仅查流水/缺货/对标之一，不要完整缺口方案。 | 「查一下叶菜晚高峰缺货率」 | 无目标/完成业绩填槽时不走业绩缺口 Skill。 | `get_store_revenue_details` / `get_inventory_alerts` / `get_peer_benchmarks` 择一。 |

---

## 四、`skill_id` 与文档对照（技能意图输出用）

| skill_id | 二级意图 |
|----------|----------|
| `intelligent-scheduling` | 智能排班 |
| `promotion-activity-page` | 促销活动与活动页 |
| `activity-review` | 活动复盘与沉淀 |
| `performance-gap-warning` | 业绩缺口预警 |
| `inventory-warning` | 智能库存预警 |

---

## 五、模版参考图

![意图分级表头参考](./assets/intent-hierarchy-table-ref.png)
