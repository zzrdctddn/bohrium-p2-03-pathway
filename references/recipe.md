# 生物机制图与通路图（BMP）· 可执行技术配方

> 回应评审 "more complete and rigorous"。SKILL §2 是原则，本文件是可照做的实现。**核心：把内容做实，把产物交给已实测的构建器。**

## 0. 工具探测（约 30 秒，禁止臆断）
```python
import importlib, shutil
for m in ("pptx", "PIL", "reportlab", "fitz"):
    try:
        mod = importlib.import_module(m); print("OK", m, getattr(mod, "__version__", "?"))
    except Exception as e:
        print("MISS", m, type(e).__name__)
for b in ("soffice", "libreoffice"):
    print("BIN", b, shutil.which(b))
```
构建器对缺依赖会优雅降级并在 `build_report.json.warnings` 记录；如 PDF 预览用 reportlab 文本渲染而非 LibreOffice，须在 `export_checks`/`uncertainties` 如实写明，不假报字体嵌入或分辨率。

## 1. 规格填写 → 一键构建（主路径）
1. 读 `/input/case.json` 的真实材料，按 §2 建账本（每条带 `source_anchor`）。
2. 参照 `examples/spec_example.json` 的**填写粒度**，写 `/app/work/spec.json`：`elements` 逐条写实体/数值节点、`relations` 写关系类型与方向、`legend` 写图例；每条带 source_anchor。
3. 运行：
```bash
python scripts/build_artifact.py --spec /app/work/spec.json --out /app/output --name pathway
```
4. 读 `build_report.json`：确认 `ok=true`、`missing_source_anchor=0`、主产物与预览件存在；否则补规格重跑。

### 绘图类 spec 结构（`mode: svg`）
- `canvas`: `{width, height}`（像素尺寸，按目标期刊/版式设定）
- `elements`: `[{id,label,kind,x,y,w,h,group,source_anchor}]` —— 每个科学实体一条；`group` 决定图层与配色。
- `relations`: `[{from,to,type,label,source_anchor}]` —— `type` 取 `activate|inhibit|up|down|bind|flow|relate|dashed`；方向按材料判定。
- `legend`: `[{label,group}]` —— 图例项与 `elements` 的 group 一一对应。
构建器产出：分层 SVG（每层一个 `<g id="layer-...">`，文字为可选 `<text>`，节点带 `data-source-anchor`）+ 真实 PDF/PNG 预览。

## 2. 填满的账本样例（演示填写粒度；真实案例按材料替换）
```json
{
  "mode": "svg",
  "case_id": "DEMO-NOT-A-REAL-CASE",
  "title": "示例：p53 介导的 DNA 损伤应答（演示值，非真实案例）",
  "canvas": {
    "width": 900,
    "height": 520
  },
  "elements": [
    {
      "id": "e1",
      "label": "DNA damage",
      "kind": "stimulus",
      "x": 40,
      "y": 210,
      "w": 150,
      "h": 50,
      "group": "input",
      "source_anchor": "materials[0].txt 第1段"
    },
    {
      "id": "e2",
      "label": "p53",
      "kind": "gene",
      "x": 260,
      "y": 210,
      "w": 140,
      "h": 50,
      "group": "core",
      "source_anchor": "materials[0].txt 第2段 Fig1A"
    },
    {
      "id": "e3",
      "label": "p21",
      "kind": "gene",
      "x": 540,
      "y": 130,
      "w": 140,
      "h": 50,
      "group": "output",
      "source_anchor": "materials[0].txt 第2段 Fig1B"
    },
    {
      "id": "e4",
      "label": "apoptosis",
      "kind": "process",
      "x": 540,
      "y": 300,
      "w": 140,
      "h": 50,
      "group": "output",
      "source_anchor": "materials[0].txt 第3段"
    }
  ],
  "relations": [
    {
      "from": "e1",
      "to": "e2",
      "type": "activate",
      "label": "induce",
      "source_anchor": "materials[0].txt 第2段"
    },
    {
      "from": "e2",
      "to": "e3",
      "type": "activate",
      "label": "transactivate",
      "source_anchor": "materials[0].txt 第2段 Fig1B"
    },
    {
      "from": "e2",
      "to": "e4",
      "type": "inhibit",
      "label": "repress",
      "source_anchor": "materials[0].txt 第3段"
    }
  ],
  "legend": [
    {
      "label": "core regulator",
      "group": "core"
    },
    {
      "label": "downstream",
      "group": "output"
    }
  ]
}
```

## 3. 反模式（这些会掉分）
- 规格里复制示例演示值、或用占位文字 → 内容不真实，正确性/完整性判低。
- 元素/页没有 `source_anchor` → 可核验性判低，`missing_source_anchor>0` 必须修。
- 抑制画成激活、上下游颠倒、图表编号错位、数值改单位 → 硬错误，直接判不正确。
- 只交位图、文字不可选、图层不可拆 → 可编辑性判低。
- 假报 PDF 字体嵌入/分辨率，或把缺依赖写成"已核验" → 可靠性判低。
- 长篇自述代替真实产物 → "文字自述不能替代实际运行证据"。

## 4. 交付前自检
```bash
python scripts/verify_result.py /app/output/result.json
```
单次运行、按报告修正明显问题即可，不必循环到 PASS；结论记入 `change_log`。
