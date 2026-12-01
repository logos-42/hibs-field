# HIBS FIELD 下游站点按 paper3 v1.9 重写 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 让 `hibs-field` 公开站点与 `ProjectionPhysics` 最新 Lean/paper3 v1.9 推导一致，把“只有 Hopf 纤维 + FORGE 两条线”改写为“理论侧格点间隙 + Hopf 纤维计算侧 + FORGE 设计侧”三条线，并完成图纸导入、门禁与 push。

**Architecture:** 静态站点直接改写四个 HTML 页面的双语文本（`data-zh` / `data-en`），保持 `style.css` / `app.js` 令牌体系不变；新增第 08 册文档面板，复用现有 `role=tablist` / `role=tabpanel` 逻辑。图纸由 `tools/import_figures.py` 从上游仓库按白名单导入，`assets/figures.manifest.json` 是唯一图像台账。最后按仓库规则回写 wiki、升五页 `?v=21`、跑门禁并提交 push。

**Tech Stack:** 原生 HTML/CSS/JS，Cloudflare Pages，Python 3 工具脚本，Chrome CDP 验证器 `scripts/verify-site.mjs`，Git。

---

### Task 1：核对基线并保存计划

**Files:**
- Read: `/Users/apple/Downloads/hibs-field/AGENTS.md`
- Read: `/Users/apple/Downloads/lean/ProjectionPhysics/paper3/README.md`
- Create: `docs/plans/2026-12-01-paper3-v19-downstream-refresh.md`

**Step 1:** 确认 `hibs-field` 在 `master` 且工作区干净，远端为 `git@github.com:logos-42/hibs-field.git`。

Run: `git status --porcelain=v1 && git branch --show-current && git remote -v`

Expected: 无未提交文件；分支 `master`；origin 如上。

**Step 2:** 保存本计划文件。

**Step 3:** 跑最小文档门禁后提交计划文档。

```bash
python3 scripts/wiki_check.py
python3 scripts/raw_manifest_check.py
git add docs/plans/2026-12-01-paper3-v19-downstream-refresh.md
git commit -m "docs(plan): paper3 v1.9 downstream refresh"
```

---

### Task 2：导入反引力场图纸并登记来源

**Files:**
- Modify: `tools/import_figures.py`
- Modify: `manifests/raw_sources.csv`
- Create: `assets/art/hopf-gravity-field.png`
- Modify: `assets/figures.manifest.json`

**Step 1:** 在 `FIGURES` 列表末尾加入第 10 张图：

```python
("artifacts/twoflowring_gravity/fig_gravity_field.png",
 "hopf-gravity-field.png",
 "Hopf 纤维反引力场：目标区 Q_A 起伏能量与抹平进展 η 的几何扫描",
 "Antigravity field from Hopf fibers: target-region Q_A and flattening progress η"),
```

**Step 2:** 先核对源图存在并运行导入：

```bash
python3 tools/import_figures.py --check || true
python3 tools/import_figures.py
python3 tools/import_figures.py --check
```

Expected: 最终 `--check` 全绿；manifest 中新增 `hopf-gravity-field.png` 的 source_commit / source_sha256 / sha256。

**Step 3:** 按 `manifests/raw_sources.meta.json` 的列格式，为这张图追加一条 `status=compiled` 的 raw 记录，`compiled_into` 指向 `docs.html#doc-hopf-fiber-gravity`。

---

### Task 3：重写 `docs.html`

**Files:**
- Modify: `docs.html:59-106`（tablist 新增第 08 册入口）
- Modify: `docs.html:1138-1267`（第 07 册配图与来源）
- Create: `docs.html` 中新增 `article#doc-lattice-gap`（第 08 册）

**Step 1:** 在 tablist 中追加：

```html
<button type="button" class="doc-tab" role="tab" id="tab-lattice-gap"
  aria-controls="doc-lattice-gap" aria-selected="false" data-doc="doc-lattice-gap"
  data-zh="08 · 格点质量间隙" data-en="08 · Lattice Mass Gap">08 · 格点质量间隙</button>
```

**Step 2:** 在第 07 册 `hopf-result` 表格后插入响应式图：

```html
<figure class="doc-figure reveal" style="margin-top:clamp(24px,3.4vw,38px)">
  <img src="assets/art/hopf-gravity-field.png?v=21" alt="Hopf 纤维反引力场的 Q_A 与 η 扫描图" loading="lazy" style="width:100%;height:auto;display:block">
  <figcaption data-zh="图：目标区起伏能量与抹平进展的几何扫描。来源：Hibs-Physics 归档数值，已导入站点图像台账。" data-en="Figure: geometric sweep of target-region fluctuation energy and flattening progress. Source: archived Hibs-Physics numerics, recorded in the site figure manifest.">图：目标区起伏能量与抹平进展的几何扫描。来源：Hibs-Physics 归档数值，已导入站点图像台账。</figcaption>
</figure>
```

**Step 3:** 新增第 08 册，内容用双语 `data-zh` / `data-en`，关键点：
- 标题：格点质量间隙（paper3 v1.9）
- 链条：流动空间 + 散度 ⇒ 高斯定律 + 整数通量 ⇒ 无散度构型能量 ∈ {0,4,6,…} ⇒ Δ = 2g²/a
- 弦定理 HC1–HC2、GP1–GP4；SpiralLattice 20 jobs 零 sorry，13 条主定理只依赖 `propext / Classical.choice / Quot.sound`
- MG1 降级；`m∝N` 与 `m²∝N` 不可同真
- 不给 1.6 GeV；紧致角⟹整数通量未形式化；格点是正则化，与 LHAASO 差约 10^11.5
- 链接 aiXiv `aixiv.261008.000006` v1.9

**Step 4:** 资源引用从 `?v=20` 改为 `?v=21`。

---

### Task 4：重写 `progress.html` / `index.html` / `about.html`

**Files:**
- Modify: `progress.html:45-59,98-166`
- Modify: `index.html:7,112-114`
- Modify: `about.html:99-139`

**Step 1:** `progress.html` 新增 `section#gap`，位置在 `#ring` 之后、`#forge` 之前；文案沿用第 08 册但压缩为进展页口径。将“计算与设计侧已经有**两套**可复核的结果”改为“三套”，并在指标口径中增加第三组理论侧数字。

**Step 2:** `progress.html#ring` 加一张缩略图与到 `docs.html#doc-hopf-fiber-gravity` 的链接；不显示 world_feed 的 `null` 缺口，只列已给数值，并写“只列已给数值，未给数不推断”。

**Step 3:** `index.html` 的 meta description 与当前阶段段补第三侧，并链接 `progress.html#gap`。

**Step 4:** `about.html` 论文与引用区新增 paper3 v1.9 条目；时间线新增 2026-11-30 节点；保留 v1.0 条目但补一句后续间隙证明已不依赖计数公设。

**Step 5:** 三页资源版本统一 `?v=21`。

---

### Task 5：Wiki writeback

**Files:**
- Modify: `docs/wiki/current-status.md`
- Modify: `docs/wiki/log.md`

**Step 1:** `current-status.md` 的 `last_confirmed` 改为 `2026-12-01`，顶部新增「paper3 v1.9 接入站点」条目，写清四页改动、第 08 册、图纸、版本号与门禁结果。

**Step 2:** `log.md` 追加 `## [2026-12-01] docs | paper3 v1.9 接入下游站点` 与一行表格记录（标题含 `|`）。

---

### Task 6：门禁与验收

**Files:**
- Test: `scripts/wiki_check.py`
- Test: `scripts/wiki_lint.py --strict=v2`（若存在）
- Test: `scripts/raw_manifest_check.py`
- Test: `scripts/untracked_raw_check.py`
- Test: `scripts/provenance_check.py`
- Test: `scripts/verify-site.mjs`

**Commands:**

```bash
python3 scripts/wiki_check.py
python3 scripts/wiki_lint.py --strict=v2
python3 scripts/raw_manifest_check.py
python3 scripts/untracked_raw_check.py
python3 scripts/provenance_check.py
python3 tools/import_figures.py --check
python3 -m http.server 8898
node scripts/verify-site.mjs http://127.0.0.1:8898
```

Expected: 全绿；站点断言不低于 227 项；新增第 08 册后按实际断言数记录。

---

### Task 7：提交并推送

**Files:** 本次涉及的全部 HTML / 图像 / manifest / wiki / plan 文件。

```bash
git status --short
git add <本次涉及的明确文件>
git commit -m "docs(site): sync downstream site with paper3 v1.9"
git push origin master
```

**Constraint:** 禁 `git add -A`；push 前确认门禁全绿；push 后报告 commit hash 与远端结果。
