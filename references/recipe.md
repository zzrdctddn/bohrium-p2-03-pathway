# 生物机制图与通路图（BMP）· 可执行技术配方

> 本配方回应评审 "more complete and rigorous"。SKILL §2 是原则，本文件是可照做的实现。预算紧时**先读本文件再动手**：把"完整严谨"拆成工具调用、代码骨架、自检命令与填满的账本样例。示例值仅演示**填写粒度**，真实案例必须用材料实际内容替换。

## 0. 工具探测（第一步，约 30 秒，禁止臆断）
```python
import importlib, shutil
for m in ("graphviz", "cairosvg", "PIL"):
    try:
        mod = importlib.import_module(m); print("OK", m, getattr(mod, "__version__", "?"))
    except Exception as e:
        print("MISS", m, type(e).__name__)
for b in ("dot", "rsvg-convert", "pdftoppm"):
    print("BIN", b, shutil.which(b))
```
按探测结果选路径；无某工具时用备选并在 `uncertainties` 写明，不假报已核验。

## 1. 最小代码骨架：实体来源表 → 关系台账 → 方向正确的通路图
关键点：entity_source_map 逐条锚定分子；relation_ledger 记类型/方向/来源（抑制画钝端、激活画箭头）；上下游顺序编号；图例覆盖所有符号类型。
```python
import json, os
import graphviz  # 若 MISS：手写分层 SVG，节点可移、文字可选

ent = json.load(open("/app/work/entity_source_map.json", encoding="utf-8"))
rel = json.load(open("/app/work/relation_ledger.json", encoding="utf-8"))
# rel: [{"from","to","type":"activate|inhibit|phosphorylate|bind|translocate","source_anchor"}]
STYLE = {"activate":"normal","inhibit":"tee","phosphorylate":"normal",
         "bind":"none","translocate":"dashed"}
g = graphviz.Digraph("pathway")
for e in ent:
    g.node(e["id"], label=e.get("label", e["id"]))
for r in rel:
    g.edge(r["from"], r["to"], dir=STYLE.get(r["type"], "normal"),
           label=r["type"])
os.makedirs("/app/output", exist_ok=True)
g.render("/app/output/pathway", format="svg", cleanup=True)
g.render("/app/output/pathway", format="pdf", cleanup=True)

```
**硬错误防线**：材料外分子/位点不得出现；抑制必须钝端、上下游不得颠倒；每条关系带 source_anchor；图例符号与类型一一对应。

## 2. 填满的账本样例（演示粒度；真实案例按材料替换）
```json
{
  "case_id": "<原样回填>",
  "status": "success",
  "method": "BMP",
  "artifacts": {
    "editable_source": "/app/output/pathway.svg",
    "export": [
      "/app/output/pathway.pdf",
      "/app/output/pathway.png"
    ],
    "source_map": "entity_source_map.json + relation_ledger.json"
  },
  "evidence_map": {
    "ent-p53": {
      "claim": "实体 p53（示例）",
      "kind": "gene",
      "source_anchor": "materials[0].txt 第2段第1句"
    },
    "rel-p53-MDM2": {
      "claim": "p53 激活 MDM2（示例）",
      "type": "activate",
      "source_anchor": "materials[0].txt 第3段"
    },
    "rel-MDM2-p53": {
      "claim": "MDM2 抑制 p53（示例，反馈环）",
      "type": "inhibit",
      "source_anchor": "materials[0].txt 第4段反馈描述"
    }
  },
  "export_checks": {
    "format": "SVG/PDF（实际导出）",
    "resolution": "PNG 300 dpi（实测）",
    "font": "字体名+嵌入（探测）",
    "color": "RGB（实测）",
    "linewidth": "最小线宽 pt（实测）"
  },
  "usage_gain_evidence": {
    "baseline": "基础 Agent 照描述画箭头，易画反抑制/上下游",
    "quality_delta": "先建关系台账逐条定类型方向再数据驱动绘图，反馈环编号",
    "verification": "relation_ledger.json 每条含 type/direction/source_anchor；pathway.svg 可编辑"
  },
  "uncertainties": [],
  "human_review_items": [],
  "change_log": [
    {
      "step": 1,
      "action": "抽取实体与关系并逐条锚定来源",
      "reason": "保证方向与科学正确"
    }
  ]
}
```
账本条目须**逐项覆盖**主产物要素，`source_anchor` 指回材料页/段/表行；`export_checks` 用探测实测值填写，不留空、不臆测。

## 3. 产物级自检（不是只查 result.json 字段）
```python
import json, os
E = json.load(open("/app/work/entity_source_map.json", encoding="utf-8"))
R = json.load(open("/app/work/relation_ledger.json", encoding="utf-8"))
ids = {e["id"] for e in E}
assert len(E) >= 3 and len(R) >= 2, "实体/关系过少"
for r in R:
    assert r["from"] in ids and r["to"] in ids, "关系端点不在实体表: " + str(r)
    assert r.get("type") and r.get("source_anchor"), "关系缺类型或来源"
    assert r["type"] in ("activate","inhibit","phosphorylate","bind","translocate","expression_up","expression_down"), "未知关系类型"
for f in ("pathway.svg","pathway.pdf"):
    p = "/app/output/"+f
    assert os.path.exists(p) and os.path.getsize(p) > 500, f + " 缺失或过小"
print("产物级自检 PASS：实体", len(E), "关系", len(R))

```
再运行一次 `python scripts/verify_result.py /app/output/result.json`（作品内实际路径），两次结论记入 `change_log`。

## 4. 本题"看似完成其实不完整"反模式
- 抑制画成激活、上下游颠倒 → 用 relation_ledger 的 type/direction 数据驱动，不手画。
- 出现材料外基因/位点/浓度 → entity_source_map 逐条锚定，无来源不画。
- 图例符号与关系类型不符 → 图例覆盖 ledger 中所有 type。
- 复合体画成并列 → 用包含边界/分组表达。
- 只给位图或导出参数臆测 → 交可编辑 SVG 并用实测值填 export_checks。

通用反模式：用占位符冒充真实内容；把无法判断写成事实；声称不存在的 benchmark 分数或软件状态；输出只有位图不可编辑；导出参数未实测却写"合规"。
