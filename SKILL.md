---
name: bmp-pathway
description: 面向「生物机制图与通路图」任务的 Agent Skill：依据生物学来源材料绘制信号通路与机制链条，做到分子实体、修饰类型、上下游方向、包含/抑制关系科学正确且可编辑导出。当用户要求生物机制图与通路图、需要可编辑源文件与合规导出件、并要求每个元素/每页可回溯来源时使用。输出含核心账本、可编辑主产物、导出检查与自检结果。
version: 2.0.0
license: MIT
---

# 生物机制图与通路图（BMP）

> **先读 `references/recipe.md`**（本题可执行配方），再按 §1 契约执行。核心原则：依据生物学来源材料绘制信号通路与机制链条，做到分子实体、修饰类型、上下游方向、包含/抑制关系科学正确且可编辑导出。图中/页中每个科学实体、数值、单位、引用都必须来自材料，禁止补造。

## 1. 执行契约（Harbor Harness，最高优先级）
平台把本 Skill 装到 `/skills/weekly-skill`，用官方 DeepSeek Harness 在 3 个固定案例真实执行，预算仅 **64 请求 / 900 秒 / 每次 16384 tokens**。把预算花在真实内容与产物上，不要写长篇自述。

1. **读真实输入**：动手前读 `/input/case.json` 与 `/input/task.md`，用工具真实打开材料文件；禁止按文件名/领域标签臆测内容或补造数据。
2. **字段对齐**：若 `case.json` 含 `output_contract`，`result.json` 逐字保留每个字段键名与结构并原样带回 `case_id`；第 4 节字段是最小补充集，取并集、同名以契约为准。缺字段直接判不完整。
3. **先落盘**：先把诚实的部分结果（`status=partial`）写入 `/app/output/result.json` 与主产物，再增量补全，避免预算耗尽时无文件。
4. **诚实状态**：`status` 取 `success|partial|blocked` 如实反映；材料缺失、无法判断、运行失败分开记录；不编造事实、benchmark 分数、软件状态或来源不存在的科学实体/数值。

## 1.1 一键构建主产物（本题关键能力）
**不要手写绘图/排版代码**——用随作品交付、已实测的构建器，把精力放在把规格填实：
```bash
python scripts/build_artifact.py --spec /app/work/spec.json --out /app/output --name pathway
```
- 先按 `examples/spec_example.json` 的**填写粒度**把真实材料内容写进 `/app/work/spec.json`：`elements` 逐条写实体/数值节点、`relations` 写关系类型与方向、`legend` 写图例；每条带 source_anchor。
- 构建器自动产出**分层可编辑主产物 + 真实 PDF/PNG 预览**，并写 `build_report.json`（含元素/页数、图层数、缺失 source_anchor 计数）。
- 每个节点/关系/页都要带 `source_anchor` 指回材料位置；`build_report.json` 的 `missing_source_anchor` 必须为 0；缺失就补齐规格再跑，不要放过。
- 规格里的文字必须是本案例材料的真实内容，不得复制示例里的演示值。构建器只渲染、不编造内容。

## 1.2 完成度门槛（决定"实际效果 40 / 使用增益 25 / 创新增益 15"）
评委反复要求 "more complete and rigorous solution"。落实四条：
1. **质量门槛（第一优先）**：`result.json` 每个字段填针对本案例的真实内容，不用占位符敷衍；要求的结构（ledger/map/table）逐条填实，不留空数组。本题验收焦点：每个分子/反应须带文献或材料来源；激活/抑制/磷酸化等修饰类型与箭头方向不得颠倒；上下游因果链、复合体包含关系须可回溯；交付分层可编辑源文件 + 合规导出件。 无法取得的项按 §1 第 4 条写明原因，不空着也不编造——这本身就是可核验/可靠得分点。
2. **增益证据（轻量）**：在 `result.json` 的 `usage_gain_evidence` 用 1–3 句写清 baseline（不用本方法怎么做）→ quality_delta（实际多做了什么）→ verification（指向产物文件/字段）。无需整份对照文件；无真实差异如实标 `not_observed`，禁止编造量化收益。
3. **机器自检（单次）**：交付前运行一次 `python scripts/verify_result.py /app/output/result.json`，按报告修正明显缺字段/占位符即可，不必循环到 PASS；把结论记入 `change_log`。
4. **两遍分离**：先完成主产物草稿，再以审阅者身份独立按 §5 自检一遍，两遍不合并；每次修正记入 `change_log`。

## 2. 核心方法（BMP）
针对"生物机制图与通路图"最常见失败形态设计，把要求拆成可执行、可核对的机制，一一对应评分维度：
1. **逐条抽分子、基因、蛋白、复合体与修饰类型，建 entity_source_map；材料外的分子/位点不得出现。**
2. **区分激活、抑制、磷酸化、结合、转位、表达上调/下调，逐条记入 relation_ledger（类型/方向/来源）；方向错误是硬伤。**
3. **按上游→下游、分支、反馈环组织；复合体/家族用包含边界；因果链用编号或分区呈现，避免歧义。**
4. **通路符号（箭头/钝端/虚线）与修饰类型一一对应，图例逐项说明；颜色/形状与功能分类一致。**
5. **分层 SVG（文字可选、节点可移、可替换字体），导出 PDF/PNG 并记录分辨率/字体/线宽/色彩。**
贯穿铁律：**抽取 → 产出 → 核验**三遍分离；先建账本（来源可回溯），再用构建器产出主产物，最后独立自检，每次修正写入 `change_log`。

## 3. 工作流（SOP）
按顺序执行，每步有检查点；检查点不过则回退该步：
- Step 0 输入与边界：读 case.json/task.md，打开材料，确认目标/时长/页数/约束；证据不足标 partial，不编造。
- Step 1 建账本：按 §2 抽实体/关系/数值/页序，逐条带 source_anchor（写入 `/app/work/spec.json`）。检查点：每条可回溯、无材料外实体。
- Step 2 构建：运行 §1.1 构建器生成可编辑主产物 + 预览；检查 `build_report.json` 的 missing_source_anchor=0、产物存在。
- Step 3 证据与增益：填 `evidence_map`、`usage_gain_evidence`、`export_checks`；检查点：数字/单位/引用与材料一致。
- Step 4 核验：独立按 §5 自检，运行一次 verify_result.py，记 `change_log`；先落盘再完善。

## 4. 输出契约（最小补充集）
交付 `/app/output`：`result.json` + 可编辑主产物 + 预览件 + `build_report.json`。若 `case.json` 带 `output_contract`，以其为准并取并集。
```json
{
  "case_id": "<原样回填 case.json 的 case_id>",
  "status": "success|partial|blocked",
  "method": "BMP",
  "artifacts": {
    "editable_source": "<主产物路径，pathway.svg 或 pathway.pptx>",
    "export": ["<预览件路径，.pdf/.png>"],
    "source_map": "<账本/映射表路径或内联对象>"
  },
  "evidence_map": "<每个关键元素/页 → 材料图/表/章节/数据的定位>",
  "export_checks": {"format": "<实际格式>", "resolution": "<实测分辨率>", "font": "<字体/嵌入实测>", "color": "<色彩空间实测>"},
  "usage_gain_evidence": {"baseline": "1句", "quality_delta": "1句", "verification": "产物文件名/字段"},
  "uncertainties": ["<无法取得项及原因>"],
  "human_review_items": ["<需人工确认项>"],
  "change_log": [{"step": 0, "action": "<动作>", "reason": "<原因>"}]
}
```
字段原则：`partial` 必须写 `uncertainties`；映射每条指回材料；不编造来源不存在的实体/数值/软件状态；增益无数据标 `not_observed`。

## 5. 质量自检清单（审阅者视角）
- [ ] `result.json` 含 `output_contract` 全部字段，`case_id` 原样回填
- [ ] 每字段为本案例真实内容，无占位符，要求结构未留空数组
- [ ] 账本逐条可回溯；每个分子/反应须带文献或材料来源；激活/抑制/磷酸化等修饰类型与箭头方向不得颠倒；上下游因果链、复合体包含关系须可回溯；交付分层可编辑源文件 + 合规导出件。
- [ ] 关键实体/数值/单位/引用与来源一致，无材料外科学实体或数据
- [ ] 可编辑源文件分层/文字可选/备注分离；预览件可打开、参数合规
- [ ] `build_report.json` 的 missing_source_anchor=0，主产物与预览件存在
- [ ] `usage_gain_evidence` 已写 baseline→quality_delta→verification
- [ ] 主产物与 `result.json` 已写入 `/app/output`，先落盘诚实结果再迭代
- [ ] 已运行一次 `scripts/verify_result.py` 并记入 `change_log`

## 6. 异常处理与边界
| 情况 | 处置 |
|---|---|
| 材料缺失/无法判断 | 标 `status=partial` 或 `blocked`，写明缺什么；不臆测、不补造 |
| 来源自相矛盾 | 并列记录冲突与各自来源，进 `human_review_items`，不单方采信 |
| 图/表/公式无法提取 | 标 uncertain 并说明；不把示意图当实验数据 |
| 构建器缺依赖 | 用 `build_report.json` 的 warnings 如实记录降级产物，不假报 PDF 合规 |
| 导出失败/不合规 | 记录原因与已尝试方案；预览不可用只交可编辑源并说明 |
| 预算将尽 | 先落盘诚实 partial 结果，再增量完善 |

**不做**：超出题面的工作；本 Skill 不负责跨题内容（统计方法选择、正文写作、图像美化），按需标注范围外。

## 7. 生态与复用
- `scripts/build_artifact.py`：已实测的 spec→产物构建器（svg/pptx 双模式），可独立复用。
- `references/`：方法细则、字段字典、反例库与自检清单。
- `assets/`：本题模板，可直接套用；`examples/spec_example.json`：规格填写粒度示例（演示值，非真实案例）。
- `scripts/verify_result.py` + `contract_fields.json`：交付前单次运行的可复用自检器。
- 局限与维护：示例仅为接口示意，不冒充正式案例结果；规则随题面/平台版本更新。
