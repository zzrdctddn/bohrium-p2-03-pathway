# 执行配方（v7 零坐标）

本 Skill 的关键：执行 Agent 只做**内容抽取**，布局/渲染/导出由 `scripts/build_artifact.py` 确定性完成。

1. 先写 `result.json` 的 partial 占位。
2. 读 `/input/case.json` 与材料，抽取 实体、关系类型与方向、分组、图例项（每条带来源），每条带 source_anchor。
3. 按 `examples/spec_example.json` 格式写 `/app/work/spec.json`（**不填 x/y 坐标**）。
4. 运行 `python /skills/weekly-skill/scripts/build_artifact.py --spec /app/work/spec.json --out /app/output --name deliverable`。
5. 看 `build_report.json`：`missing_source_anchor` 必须为 0；产物见 `artifacts`。
6. 回填 result.json 的 success/partial、artifacts、evidence_map、export_checks、usage_gain_evidence。

## 构建器三模式
- svg：零坐标自动分层布局，activate=箭头 / inhibit=T 形端，分层 SVG+PDF+PNG
- chart：数据驱动出图 + 可编辑 CSV/JSON；matplotlib 缺失自动 reportlab 兜底
- pptx：可编辑 PPTX + 每页备注(主张/来源/证据) + 证据映射页 + PDF

## 反例（不要做）
- 不要手填坐标浪费预算；不要让 agent 手写绘图代码；不要补造材料外的实体/数值。

## v14 起始文件继承（核心）
- 若 /input 有 .svg 源图或 case.json 指明待编辑源图：把绝对路径写进 spec.json 的 `source_svg` 字段。构建器会检测并保留其可编辑来源与图层结构，做 source-preserving edit。
- 没有起始文件就不填该字段，构建器自动从零生成（已验证的稳定回退）。**不要编造不存在的源图路径。**


## v15 source-preserving edit（核心得分点）
- 先列 `/input` 全部文件；有起始文件必须把绝对路径写入 spec 的 `source_svg`（PPTX/SVG）或 `source_data`（图表）。
- 构建器会解析源 DOM、保留原有节点并在其上增量编辑，同时交付 `<name>_source_original.*` 作为可核验证据。
- 检查 `build_report.json` 的 `source_preserved=true`（无源文件时为 false 属正常），并把该字段写入 result.json 的 provenance。
- 找不到源文件不要编造路径；留空走已验证的从零生成路径。