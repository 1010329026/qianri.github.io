# 活动页创建（促销活动）

> 本文档**板式**与 [skill.md（库存预警示例）](./skill.md) 一致：输入参数 → 执行步骤四段（对应产品内 **T1～T6** 能力分段聚合）→ **环节风险/阻断分类表** → **验证标准** → 异常处理 → 完成标准；每步含 **调用工具** 与 JSON 代码块示例。  
> 图 1–8 为产品界面，图 9 为时序图（文末附录嵌入截图）。

---

## 输入参数

| 参数 | 必填 | 说明 |
|------|------|------|
| store_id | 是 | 门店 ID |
| store_name | 否 | 门店名称（展示用） |
| user_intent | 是 | 用户入口意图，如 `促销活动` |
| main_title | 否 | 活动主标题；可由榜单联动填槽或 AI 生成 |
| subtitle | 否 | 副标题 / 利益点文案，如「满199减20」 |
| main_material_sku | 否 | 主推素材 SKU 或商品名（驱动主视觉） |
| floor_count | 否 | 活动楼层数量，默认 `8` |
| activity_start_at | 是 | 活动开始时间（ISO 8601 或业务约定格式） |
| activity_end_at | 是 | 活动结束时间 |
| approver_id | 是 | 审批人 ID（如「李总监」在通讯录中的 ID） |
| initiator_id | 否 | 发起人 ID |
| prompt_mode | 否 | `default`（默认提示词）或 `manual`（手动提示词模式） |
| manual_style_prompt | 否 | `prompt_mode=manual` 时由用户补充的风格/约束 |

---

## 执行步骤

### Step 1：分析信息与明确结构（T1）

多模态大模型解析用户指令，识别 **「促销活动 / 创建活动页」** 意图；并行调用全网检索与本地库存 RAG，产出带 **溯源链接** 的热点与本地爆款风向标；用户通过 **智能参数填槽**（可点击榜单多选联动）补全主标题、副标题、主推素材、楼层数、起止时间、审核人等；Agent 汇总结构化数据后调用 LLM，输出 **营销方案 JSON** 及供 **Nano Banana Pro** 使用的高质量 **主视觉 Prompt**（含风格、主体、构图与品牌约束）。

1. 意图识别：解析 `user_intent` 与对话上下文，锁定活动页生成任务；  
2. 工具调用：拉取全网热点（小红书 / 抖音 / 微博等检索摘要及链接）与本地 SKU 库存爆款、紧俏度；  
3. 参数补齐：校验填槽字段，缺失项提示用户或通过榜单一键写入；  
4. 企划草案：生成楼层结构草案、各模块文案需求、生图需求列表及 `marketing_plan_json`。

**调用工具**：`web_search_mcp`、`sku_inventory_rag_mcp`；企划草案由 **宿主 LLM** 产出（示例聚合为一次请求体）。

```json
{
  "tool": "activity_page_phase1_planning",
  "params": {
    "store_id": "<门店ID>",
    "user_intent": "促销活动",
    "mcp_calls": [
      {
        "tool": "web_search_mcp",
        "params": {
          "query_topics": ["必买清单", "零售爆款", "生鲜热卖", "话题标签"],
          "channels": ["xiaohongshu", "douyin", "weibo"],
          "require_citations": true
        }
      },
      {
        "tool": "sku_inventory_rag_mcp",
        "params": {
          "store_id": "<门店ID>",
          "scope": "hot_sku_and_inventory_status",
          "cross_check_with_trends": true
        }
      }
    ],
    "slot_payload": {
      "main_title": "<主标题>",
      "subtitle": "<满减/利益点>",
      "main_material_sku": "<主推素材>",
      "floor_count": 8,
      "activity_start_at": "<开始时间>",
      "activity_end_at": "<结束时间>",
      "approver_id": "<审批人ID>",
      "prompt_mode": "default"
    },
    "llm_output_expectation": {
      "marketing_plan_json": "<结构化营销方案>",
      "nano_banana_main_visual_prompt": "<高质量英文/中文生图提示词>",
      "floor_outline": [
        { "floor_id": 1, "theme": "春鲜果切", "copy_brief": "<一句话卖点>" }
      ]
    }
  }
}
```

**关键输出**：

- 「全网实时热点与本地风向标」卡片数据（话题榜、爆款风向、热销榜+库存状态）；  
- 用户确认后的 **智能参数填槽** 快照；  
- `marketing_plan_json`、楼层大纲、**Nano Banana Pro 主视觉 Prompt**。

---

### Step 2：Nano Banana Pro 主视觉与多尺寸适配（T2 + T3）

基于 Step 1 的 `main_material_sku` 与 `nano_banana_main_visual_prompt`，调用 **Nano Banana Pro** 生成高保真主视觉；再按规范画布 **智能延展** 多端物料尺寸（宿主侧调度同一模型或专用延展服务）。

1. 高保真主视觉：单张活动页主 KV；  
2. 智能延展（至少包含以下规格，可与设计系统对齐）：  
   - 主视觉 / 活动页主图：`750 × 600` px  
   - Banner / 小程序：`702 × 252` px  
   - 弹窗：`600 × 800` px  
   - POS 电子屏：`1080 × 1920` px  
   - （可选）分享卡片：`500 × 400` px（与时序图扩展一致时可启用）

**调用工具**：宿主 **Nano Banana Pro** 接口（示例名 `nano_banana_pro_generate`）。

```json
{
  "tool": "nano_banana_pro_generate",
  "params": {
    "job_type": "main_visual",
    "prompt": "<Step1 产出的 nano_banana_main_visual_prompt>",
    "product_reference": {
      "main_material_sku": "<主推素材SKU>",
      "brand_constraints": "<可选品牌规范>"
    },
    "output": {
      "width": 750,
      "height": 600,
      "format": "png"
    }
  }
}
```

```json
{
  "tool": "nano_banana_pro_generate",
  "params": {
    "job_type": "resize_bundle",
    "source_asset_url": "<主视觉生成结果URL>",
    "targets": [
      { "label": "activity_page", "width": 750, "height": 600 },
      { "label": "banner_miniprogram", "width": 702, "height": 252 },
      { "label": "popup", "width": 600, "height": 800 },
      { "label": "pos_screen", "width": 1080, "height": 1920 },
      { "label": "share_card", "width": 500, "height": 400, "optional": true }
    ]
  }
}
```

**关键输出**：

- 主视觉海报 URL / 资源 ID；  
- 各端尺寸物料列表（含用途标签与下载地址）。

---

### Step 3：楼层生成、多模态校验、资产打包与推流（T4 + T5）

LLM **并发** 规划楼层结构并生成分类文案（如「春鲜果切」「轻盈零食」等）；对每个楼层再次调度 **Nano Banana Pro** 生成楼层配图组件；多模态模型校验 **留白与主体遮挡**，不通过则自动重绘或标红提示；前端支持 **单楼层「重新 AI 生成」** 与文案编辑。全部通过后进入 **资产灯箱**：预览、放大检查、下载压缩包；支持 **丢弃进度重来**；用户点击 **「推送任务」** 进入审批流。

1. 文案并发：按 `marketing_plan_json` 分发各楼层 copy 生成任务；  
2. 配图与组装：楼层组件图 + 与文案组装为 750×600 楼层条；  
3. 多模态校验：检测文字安全区、主体截断、留白异常；  
4. 协同微调：单楼层 `regenerate_floor` 循环直至用户满意或达重试上限；  
5. 资产打包：主视觉 + 楼层条 + 延展物料 → 打包（如共 9 份附件口径与产品一致）；  
6. 推送任务：调用消息模块下发审核（示例 `send_activity_approval_card`）。

**调用工具**：宿主 LLM（`llm_generate_floor_copy`）、`nano_banana_pro_generate`（`job_type: floor_component`）、`multimodal_layout_qa`（示例名）、`package_activity_assets`、`send_activity_approval_card`。

```json
{
  "tool": "llm_generate_floor_copy",
  "params": {
    "marketing_plan_json": "<Step1 JSON>",
    "floor_outline": "<Step1 楼层大纲>",
    "concurrency": true
  }
}
```

```json
{
  "tool": "nano_banana_pro_generate",
  "params": {
    "job_type": "floor_component",
    "floor_id": 3,
    "floor_theme": "轻盈零食",
    "floor_copy": "<该楼层主副文案>",
    "style_prompt_suffix": "<与主视觉统一的风格后缀>"
  }
}
```

```json
{
  "tool": "multimodal_layout_qa",
  "params": {
    "image_url": "<楼层组件URL>",
    "rules": ["no_text_on_product_face", "min_margin_px": 16, "subject_not_clipped"]
  }
}
```

```json
{
  "tool": "package_activity_assets",
  "params": {
    "campaign_id": "<活动草案ID>",
    "include": ["main_visual", "floor_strips", "resized_bundle"],
    "zip_download": true
  }
}
```

```json
{
  "tool": "send_activity_approval_card",
  "params": {
    "approver_id": "<审批人ID>",
    "initiator_id": "<发起人ID>",
    "activity_theme": "<主标题>",
    "activity_benefit": "<副标题/利益点>",
    "schedule_display": "<活动排期展示>",
    "attachment_summary": {
      "main_poster": "主视觉海报.png",
      "floor_strip_count": 8,
      "total_attachments": 9
    }
  }
}
```

**关键输出**：

- 各楼层文案 + 配图组件 + 校验通过标记；  
- 「资产生成完成」卡片中的步骤日志与预览；  
- 已推送的 **活动上线审核单** 卡片消息 ID。

---

### Step 4：审批流转与闭环沉淀（T6）

消息模块向审批人推送 **「活动上线审核单」** 卡片（待火速审批 / 已同意 / 已驳回等状态）。**驳回**：红点提示、展示驳回理由，Agent 引导回到 Step 2/3 做视觉或文案微调。**同意**：调用 **`system_publish_mcp`** 在天易（或对接的 CMS）中进入 **配置活动页** 上线链路；同时将本次高转化主视觉 **Prompt 与企划 JSON 摘要** 写入 **记忆库**，供后续活动复用。

1. 审核下发：审批人 IM 内卡片操作；  
2. 动作反馈：同步 `reject` / `approve` 状态与理由；  
3. 系统发布：`approve` 后触发天易配置 deep link 或 API；  
4. 经验沉淀：`memory_save_success_pattern`（示例名）。

**调用工具**：`system_publish_mcp`；宿主消息回调解析；记忆写入为非 MCP 标准接口时可单独实现。

```json
{
  "tool": "system_publish_mcp",
  "params": {
    "campaign_id": "<活动ID>",
    "approval_status": "approved",
    "approver_id": "<审批人ID>",
    "payload": {
      "marketing_plan_json": "<定稿JSON>",
      "asset_bundle_id": "<打包资源ID>",
      "tianyi_action": "configure_activity_page"
    }
  }
}
```

```json
{
  "tool": "memory_save_success_pattern",
  "params": {
    "store_id": "<门店ID>",
    "pattern_type": "nano_banana_high_conversion",
    "main_visual_prompt": "<定稿主视觉Prompt>",
    "marketing_plan_excerpt": "<可检索摘要>",
    "tags": ["春季轻食", "满减", "高转化"]
  }
}
```

**验证标准**：

- 用户意图已识别为活动页创建，且 T1 热点/库存 MCP 已成功返回或可降级说明；  
- 填槽参数完整，企划 JSON 与主视觉 Prompt 已落库；  
- 主视觉与各延展尺寸均已生成且可下载；  
- 楼层文案与配图经多模态校验或已人工确认例外；  
- 资产包与预览一致，用户已显式点击「推送任务」；  
- 审批单已送达 `approver_id`；  
- 驳回路径下理由已展示并支持再次流转；  
- 同意路径下 `system_publish_mcp` 返回成功或明确错误码；  
- 成功路径下记忆库已写入 Prompt/摘要（若策略启用）。

---

## 环节风险 / 阻断分类表

| 类别 | 典型表现 | 处置建议 |
|------|----------|----------|
| 热点检索失败 | `web_search_mcp` 超时或无溯源结果 | 重试；降级为仅本地热销榜 + 通用季节主题 |
| 本地库存 RAG 失败 | `sku_inventory_rag_mcp` 无返回 | 标注「库存匹配不可用」，主推素材改由用户手填 |
| 填槽不完整 | 缺主标题、时间或审批人 | 阻断生成，保持表单开启 |
| 主视觉生成失败 | Nano Banana 返回空或违规 | 调整 Prompt 敏感词后重试；切换备用风格模板 |
| 尺寸延展失败 | 某一端裁剪异常 | 单独重跑该尺寸或人工上传覆盖 |
| 楼层校验不通过 | 留白/主体遮挡未达标 | 自动重绘；超限则标红并允许用户手动编辑 |
| 审批驳回 | 卡片状态「已驳回」 | 展示驳回理由，回到 Step 2/3 微调 |
| 发布失败 | `system_publish_mcp` 错误 | 保留资产包，提示运维/天易侧排错，不丢失企划稿 |

---

## 异常处理

| 异常场景 | 处理方式 |
|----------|----------|
| 用户中途切换会话 | 草稿按 `campaign_id` 自动保存，回到会话可续跑 |
| 并发楼层生成部分失败 | 失败楼层单独重试，不影响已完成楼层 |
| 下载压缩包超时 | 提供异步下载链接与重试按钮 |
| 审批人离线 | 卡片保留待办，支持催办与改派 |
| 用户点击「丢弃重来」 | 重置流水线状态，保留可选历史版本号 |
| MCP 限流 | 退避重试；降级只读缓存的热点结果 |

---

## 完成标准

工作流结束时输出：

- 带溯源的热点与本地风向标分析结果；  
- 定稿的营销方案 JSON 与主视觉 Prompt；  
- 主视觉 + 多端延展物料 + 各楼层组件；  
- 资产预览页与可下载压缩包；  
- 已推送的活动上线审核单及最终审批状态；  
- 同意上线时天易配置入口或发布回执；  
- 记忆库中的成功模式沉淀记录（若启用）。

---

## 附录 A：产品界面（图 1–8）

![图1 全网分析完毕与风向标](./assets/activity-page-ui-01.png)

![图2 风向标与智能参数填槽](./assets/activity-page-ui-02.png)

![图3 资产生成进度与楼层列表](./assets/activity-page-ui-03.png)

![图4 资产生成完成与视觉预览](./assets/activity-page-ui-04.png)

![图5 活动上线审核单（待审批）](./assets/activity-page-ui-05.png)

![图6 活动上线审核单（已同意）](./assets/activity-page-ui-06.png)

![图7 审批完成与配置活动页](./assets/activity-page-ui-07.png)

![图8 审核驳回与修改建议](./assets/activity-page-ui-08.png)

---

## 附录 B：时序图（图 9）

![图9 活动页创建 Skill 时序（T1–T6）](./assets/activity-page-sequence-09.png)

---

## 附录 C：MCP 与关键宿主接口对照

| 名称 | 类型 | 说明 |
|------|------|------|
| `web_search_mcp` | MCP | 全网热点检索，需带可点击溯源链接 |
| `sku_inventory_rag_mcp` | MCP | 本地 SKU 与库存爆款、紧俏度交叉分析 |
| `system_publish_mcp` | MCP | 审批通过后驱动天易（或对接系统）活动页配置/上线 |
| `nano_banana_pro_generate` | 宿主模型服务 | 主视觉、延展尺寸、楼层配图生成 |
| `activity_page_phase1_planning` / `llm_*` / `multimodal_layout_qa` / `package_*` / `send_*` / `memory_*` | 宿主编排 | 与产品卡片、消息模块、记忆库对接，可按微服务拆分 |
