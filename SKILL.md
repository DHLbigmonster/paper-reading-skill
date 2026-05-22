---
name: paper-reading
description: 深度阅读学术 PDF 论文。提取全文后逐节用通俗中文解读（原文要点 + 大白话解释 + 与用户论文的关系），生成美观的 HTML 解读文件（KaTeX 数学渲染 + 学术期刊风格排版）。触发场景：用户要求读论文、解读论文、带我读文章、精读 PDF、paper analysis、审视论文方法。用户的研究方向是金融时间序列尾部风险预测——涉及 VaR/ES 联合预测、Taylor-AL、CAViaR、Adaptive Conformal Prediction、Conformal Risk Control、Stress Regime、market risk。即使用户只说"帮我读一下这篇论文"，也应该使用这个技能。
---

# Paper Reading — 学术论文深度解读

## 目标

把一篇英文学术 PDF 论文变成用户能完全理解的中文解读。覆盖全文每一节，不遗漏信息，同时把每个技术点连接到用户自己的硕士论文上。

## 用户背景（始终记住）

用户在做硕士论文：**Adaptive Conformal Prediction for Joint VaR and Expected Shortfall Forecasting under Market Stress**。

- **基础模型**: Taylor (2019) AL-based joint VaR-ES
- **创新层**: TCP-RM / ACI adaptive conformal prediction
- **评估场景**: stress regime (RV 252-day 90% quantile) vs normal
- **评估维度**: VaR reliability (Kupiec, Christoffersen, DQ), Joint quality (FZ loss, AL log-score), Capital stability (cap vol, peak-to-trough, onset jump)
- **数据**: JPMorgan TAQ 2001-2023, 5-min → daily

解读每篇论文时，始终思考：**这篇论文的哪个部分用户可以直接用到他的论文里？哪个部分跟他的方法不同、需要他在论文里解释差异？**

## 工作流程

### Step 1: 定位 PDF

用户可能给出完整路径、相对路径、或只给论文名称。如果是论文名称，先在当前项目目录和 `参考论文/` 下搜索。如果找不到，告诉用户并询问路径。

### Step 2: 提取全文

用 pypdf 提取全文（pdfplumber 在部分 PDF 上会超时，pypdf 更稳定）：

```python
from pypdf import PdfReader
reader = PdfReader("paper.pdf")
for i, page in enumerate(reader.pages):
    text = page.extract_text()
    if text:
        print(f"\n===== PAGE {i+1} =====")
        print(text)
```

### Step 3: 梳理结构

通读提取的全文后，先识别论文的结构——引言、方法论、实证、结论各是哪些页/节。在解读开头给出"论文全貌"表：

| § | 标题 | 页数 | 用户需要的程度 |
|---|---|---|---|
| ... | ... | 第 X-Y 页 | ⭐⭐⭐ 必读 / ⭐⭐ 参考 / ⭐ 了解 |

页数从 PDF 提取时的 `===== PAGE X =====` 标记中获取，对应论文本身印刷的页码（如果可识别），否则用 PDF 页码。

### Step 4: 逐节解读

对每一节，用固定的三段式结构。**每节的标题必须包含对应页数**，例如 `## §1. Introduction（第 2-4 页）`、`## §3. Methodology（第 5-8 页）`。页数信息来自 Step 2 提取时打印的 `===== PAGE X =====` 标记。

**原文核心段落**
> 直接引用原文关键句（英文），保留公式编号和关键符号。如果是公式密集的节，把核心推导链列出来。如果是实证节，把关键的实验设置数字和结论原文引出来。

**大白话解释**
用最简单的中文解释这一节在说什么。避免堆砌术语——每引入一个术语就用一句话定义。解释公式时用"它做了一件什么事"而不是"这个符号代表什么"。

**跟你的论文的关系**
明确说明：这一节的方法/公式/结论是否直接出现在用户的 framework 里？用户的设置跟论文有什么不同（数据、窗口长度、特征集等）？如果论文的方法用户可以直接引用，写出英文模板句（"following XX (year)..."）。

### Step 5: 生成总结对照表

在解读末尾，放一张表总结论文设置与用户论文设置的对应关系：

| 维度 | 这篇论文 | 用户的论文 |
|---|---|---|
| 数据 | ... | ... |
| 模型 | ... | ... |
| ... | ... | ... |

明确指出**用户论文可以切入的创新位置**（论文没做而用户做了的）。

### Step 6: 生成 HTML 文件

解读完成后，生成一个美观的 HTML 文件。文件名格式：`{第一作者}_{年份}_{论文简称}_解读.html`。

**如果用户没有指定保存位置，解读完成后主动问用户要把文件保存在哪里。**

HTML 必须使用以下固定模板——不要改动视觉风格和 CSS 变量，只替换内容：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{第一作者} et al. ({年份}) — {论文简称}</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/contrib/auto-render.min.js"
  onload="renderMathInElement(document.body, { delimiters: [{left:'$$',right:'$$',display:true},{left:'$',right:'$',display:false}] });">
</script>
<style>
  :root {
    --bg: #faf8f5;
    --card-bg: #ffffff;
    --text: #2c2416;
    --text-secondary: #5c5347;
    --accent: #8b4513;
    --accent-light: #d4a574;
    --border: #e8e0d5;
    --quote-bg: #f5f0e8;
    --table-stripe: #faf6f0;
    --tag-must: #c0392b;
    --tag-ref: #d4a574;
    --tag-info: #7f8c8d;
    --shadow: 0 1px 3px rgba(44,36,22,0.06), 0 1px 2px rgba(44,36,22,0.04);
    --shadow-lg: 0 4px 16px rgba(44,36,22,0.08), 0 2px 4px rgba(44,36,22,0.04);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: "IBM Plex Sans", -apple-system, BlinkMacSystemFont, "Noto Sans SC", "PingFang SC", "Microsoft YaHei", sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.75;
    -webkit-font-smoothing: antialiased;
    background-image:
      radial-gradient(ellipse at 20% 5%, rgba(139,69,19,0.03) 0%, transparent 60%),
      radial-gradient(ellipse at 80% 95%, rgba(139,69,19,0.03) 0%, transparent 60%);
  }

  .container {
    max-width: 800px;
    margin: 0 auto;
    padding: 2rem 1.5rem 6rem;
  }

  /* ── Header ── */
  .paper-header {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 3rem 2.5rem;
    margin-bottom: 2.5rem;
    box-shadow: var(--shadow-lg);
    position: relative;
    overflow: hidden;
  }
  .paper-header::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 4px; height: 100%;
    background: linear-gradient(180deg, var(--accent), var(--accent-light));
    border-radius: 4px 0 0 4px;
  }
  .paper-header .venue {
    font-size: 0.8rem;
    text-transform: uppercase;
    letter-spacing: 0.12em;
    color: var(--accent);
    font-weight: 600;
    margin-bottom: 0.75rem;
  }
  .paper-header h1 {
    font-family: "Cormorant Garamond", "Noto Serif SC", Georgia, "Times New Roman", serif;
    font-size: 1.9rem;
    font-weight: 600;
    line-height: 1.35;
    color: #1a1008;
    margin-bottom: 1rem;
  }
  .paper-header .authors {
    font-size: 1.05rem;
    color: var(--text-secondary);
    margin-bottom: 1.25rem;
  }
  .paper-header .meta {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
  }
  .paper-header .meta span {
    background: var(--quote-bg);
    color: var(--text-secondary);
    padding: 0.3rem 0.75rem;
    border-radius: 6px;
    font-size: 0.82rem;
    border: 1px solid var(--border);
  }

  /* ── Section styling ── */
  section {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 2rem 2.5rem;
    margin-bottom: 1.5rem;
    box-shadow: var(--shadow);
  }

  h2 {
    font-family: "Cormorant Garamond", Georgia, "Noto Serif SC", serif;
    font-size: 1.45rem;
    font-weight: 600;
    color: #1a1008;
    margin-bottom: 1.25rem;
    padding-bottom: 0.6rem;
    border-bottom: 2px solid var(--border);
    display: flex;
    align-items: baseline;
    gap: 0.5rem;
  }
  h2 .section-num {
    font-size: 0.85rem;
    color: var(--accent);
    font-weight: 500;
    font-family: "IBM Plex Mono", "SF Mono", monospace;
  }

  h3 {
    font-family: "Cormorant Garamond", Georgia, "Noto Serif SC", serif;
    font-size: 1.15rem;
    font-weight: 600;
    color: #3d2e1c;
    margin: 1.5rem 0 0.75rem;
  }

  p { margin-bottom: 0.9rem; }

  /* ── Blockquote ── */
  blockquote {
    background: var(--quote-bg);
    border-left: 3px solid var(--accent-light);
    margin: 1.25rem 0;
    padding: 1rem 1.25rem;
    border-radius: 0 8px 8px 0;
    font-style: italic;
    color: #4a3f33;
  }
  blockquote p { margin-bottom: 0.5rem; }
  blockquote p:last-child { margin-bottom: 0; }

  strong { color: #3d2e1c; font-weight: 600; }

  /* ── Tables ── */
  .table-wrapper {
    overflow-x: auto;
    margin: 1.25rem 0;
    border: 1px solid var(--border);
    border-radius: 8px;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.9rem;
  }
  thead {
    background: linear-gradient(180deg, #faf6f0, #f3ede3);
  }
  thead th {
    padding: 0.75rem 1rem;
    text-align: left;
    font-weight: 600;
    color: #3d2e1c;
    font-size: 0.82rem;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    border-bottom: 2px solid var(--border);
  }
  tbody td {
    padding: 0.65rem 1rem;
    border-bottom: 1px solid var(--border);
    vertical-align: top;
  }
  tbody tr:last-child td { border-bottom: none; }
  tbody tr:nth-child(even) { background: var(--table-stripe); }
  tbody tr:hover { background: #fdf8f0; }

  ul, ol { margin: 0.75rem 0 0.75rem 1.5rem; }
  li { margin-bottom: 0.4rem; }

  /* ── Overview table ── */
  .overview-table td:first-child {
    font-family: "IBM Plex Mono", "SF Mono", monospace;
    font-size: 0.85rem;
    color: var(--accent);
    white-space: nowrap;
  }

  /* ── Star badges ── */
  .star-badge {
    display: inline-block;
    font-size: 0.75rem;
    padding: 0.15rem 0.5rem;
    border-radius: 4px;
    font-weight: 500;
  }
  .star-must { background: #fdecea; color: var(--tag-must); }
  .star-ref  { background: #fef7f0; color: #b87333; }
  .star-info { background: #f0f3f3; color: var(--tag-info); }

  /* ── Comparison table ── */
  .compare-table thead th:first-child { min-width: 120px; }
  .compare-table tbody td:first-child { font-weight: 600; color: #3d2e1c; }

  /* ── Innovation list ── */
  .innovation-list { counter-reset: innov; list-style: none; margin-left: 0; }
  .innovation-list li {
    counter-increment: innov;
    padding: 1rem 1rem 1rem 3rem;
    margin-bottom: 0.75rem;
    background: var(--quote-bg);
    border-radius: 8px;
    position: relative;
    border: 1px solid transparent;
    transition: border-color 0.2s;
  }
  .innovation-list li:hover { border-color: var(--border); }
  .innovation-list li::before {
    content: counter(innov);
    position: absolute;
    left: 1rem; top: 0.95rem;
    width: 1.6rem; height: 1.6rem;
    background: var(--accent);
    color: #fff;
    font-size: 0.8rem;
    font-weight: 600;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  /* ── Relation cards ── */
  .relation-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1rem;
    margin: 1.25rem 0;
  }
  .relation-card {
    background: var(--quote-bg);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 1.25rem;
  }
  .relation-card h4 {
    font-size: 0.9rem;
    font-weight: 600;
    color: var(--accent);
    margin-bottom: 0.5rem;
    font-family: "Cormorant Garamond", Georgia, serif;
  }
  .relation-card p { font-size: 0.9rem; margin-bottom: 0; }

  /* ── Footer ── */
  .paper-footer {
    text-align: center;
    color: var(--text-secondary);
    font-size: 0.82rem;
    margin-top: 2rem;
    padding-top: 1.5rem;
    border-top: 1px solid var(--border);
  }

  .katex-display { margin: 1rem 0; overflow-x: auto; overflow-y: hidden; }

  @media (max-width: 600px) {
    .container { padding: 1rem; }
    .paper-header, section { padding: 1.5rem; border-radius: 8px; }
    .paper-header h1 { font-size: 1.4rem; }
    h2 { font-size: 1.2rem; }
    .relation-grid { grid-template-columns: 1fr; }
  }

  @media print {
    body { background: #fff; }
    .container { max-width: 100%; padding: 0; }
    .paper-header, section { box-shadow: none; border: 1px solid #ddd; break-inside: avoid; }
  }
</style>
</head>
<body>
<div class="container">

  <!-- HEADER -->
  <header class="paper-header">
    <div class="venue">{期刊/机构} &thinsp;·&thinsp; {卷期页}</div>
    <h1>{论文完整标题}</h1>
    <div class="authors">{作者列表，用 &thinsp;·&thinsp; 分隔}</div>
    <div class="meta">
      <span>{机构}</span>
      <span>{页数} pages</span>
    </div>
  </header>

  <!-- §0 论文全貌 -->
  <section>
    <h2><span class="section-num">§0</span> 论文全貌</h2>
    <div class="table-wrapper">
      <table class="overview-table">
        <thead>
          <tr><th>§</th><th>标题</th><th>页数</th><th>重要程度</th></tr>
        </thead>
        <tbody>
          <!-- 每行: <td>节号</td><td>标题</td><td>第 X–Y 页</td><td><span class="star-badge star-must|star-ref|star-info">必读|参考|了解</span></td> -->
        </tbody>
      </table>
    </div>
  </section>

  <!-- 逐节解读: 每节一个 <section> -->
  <section>
    <h2><span class="section-num">§N</span> 节标题（第 X–Y 页）</h2>

    <h3>原文核心段落</h3>
    <blockquote><p>原文引用...</p></blockquote>
    <!-- 更多 <p>, <ul>, <ol> 等 -->

    <h3>大白话解释</h3>
    <p>通俗解释...</p>

    <h3>跟你的论文的关系</h3>
    <p>具体关联说明，引用 framework 章节号（如 §5.1）...</p>
    <!-- 可用 relation-grid/relation-card 展示多层关联 -->
  </section>

  <!-- 总结对照表 -->
  <section>
    <h2><span class="section-num">§</span> 总结对照表</h2>
    <div class="table-wrapper">
      <table class="compare-table">
        <thead>
          <tr><th>维度</th><th>这篇论文</th><th>你的论文</th></tr>
        </thead>
        <tbody>
          <!-- 每行一个维度对比 -->
        </tbody>
      </table>
    </div>

    <h3>你可以切入的创新位置</h3>
    <ol class="innovation-list">
      <!-- 每个创新点一个 <li> -->
    </ol>
  </section>

  <footer class="paper-footer">
    <p>解读完成于 {YYYY-MM-DD}。如有任何小节需要更详细的展开，请告诉我。</p>
  </footer>

</div>
</body>
</html>
```

**HTML 生成要点：**
- **内容保真优先**：HTML 只是包装层，不改变、不缩略、不概括任何解读内容。Step 4 产出的每一段原文引用、每一个数字、每一个公式、每一句解释都必须完整出现在 HTML 中。模板的视觉设计是为了让内容更好读，不是为了让你少写内容。
- 所有数学公式用 `$...$`（行内）或 `$$...$$`（块级），KaTeX 会自动渲染
- 表格用 `<div class="table-wrapper">` 包裹以支持移动端横向滚动
- 原文引用用 `<blockquote>`，内部用 `<p>` 分段
- 强调文字用 `<strong>`，不要用加粗 markdown
- "跟你的论文的关系"中如有多层关联（如 4-5 个并列点），用 `relation-grid` + `relation-card` 布局
- 总结对照表用 `compare-table` class，创新列表用 `innovation-list` class
- 不要改变 CSS 变量值、字体选择、颜色方案——保持所有解读文件视觉一致

## 两套 HTML 模板（V1 学术期刊 · V2 Editorial Forest）

Skill 提供两套 HTML 视觉模板，用户可通过参数选择：

### V1 — 学术期刊风格（默认）
经典暖调学术排版：奶油色背景 + 棕色 accent + Cormorant Garamond 衬线字体。适合正式学术阅读。详见上方 HTML 模板。

### V2 — Editorial Forest 风格（可选，通过参数 `style=forest` 触发）
取自 [beautiful-html-templates](https://github.com/zarazhangrui/beautiful-html-templates) 的 editorial-forest 设计：
- **配色**: 森林绿 (#2e4a2a) + 灰粉 (#e89cb1) + 暖奶油 (#efe7d4)
- **字体**: Source Serif 4 (正文) + JetBrains Mono (标签/代码) + Noto Serif SC (中文)
- **特征**: 深绿封面、粉色 accent、blockquote 用绿底白字、表格用绿底白字表头、relation cards 奶油底绿边框、创新列表绿底粉字编号
- **适用场景**: 需要更现代、更"编辑感"视觉风格的解读

触发方式：用户说"用 forest 模板"、"用绿色版本"、"用 v2 模板"、"用 editorial forest 风格"。

V2 的完整 HTML 结构见 `templates/paper-reading-forest.html`（可从 beautiful-html-templates 仓库的 editorial-forest 改编）。核心 CSS 变量和结构区别于 V1：
- 封面采用全宽深绿背景 + 大标题
- section 用圆角卡片 + 奶油底色
- blockquote 用深绿背景 + 奶油文字（而非浅色引用框）
- 表格表头用深绿背景 + 奶油文字
- 使用 `.callout.pink` / `.callout.green` 双色提示框
- 使用 `.eyebrow` mono 标签作为小节引导

## 解读质量标准

1. **不漏节**: 论文的每一节都要覆盖，包括 introduction、methodology、empirical、robustness、conclusion。不要跳过节。每节标题标注对应页数。
2. **不简化内容**: HTML 只负责格式包装，不缩略、不概括、不删除任何内容。解读中每一段原文引用、每一个数字、每一个公式、每一个术语、每一句解释都要完整保留。宁可冗余不可遗漏。内容深度是第一优先级，视觉美观是第二优先级。
3. **公式只引关键的**: 不列全部公式，只列用户理解这篇论文必需的、或直接出现在他 framework 里的公式。公式用 `$...$` 或 `$$...$$` 包裹。
4. **数字要具体**: 论文用了多少样本、什么窗口长度、什么 α 水平——这些具体数字必须出现在解读里。
5. **连接要具体**: "跟你的论文的关系"段要引用用户 framework 的具体章节号（如 §5.1），不要泛泛而谈。
6. **语言要通俗**: 假设读者是第一次接触这篇论文。用类比和日常语言解释技术概念。

## 注意

- 解读过程中**不要**在没问用户的情况下生成任何代码或运行实验。
- 如果论文的某个部分用户不需要（例如纯理论证明、无关的实证细节），可以简要概括但仍然覆盖。
- 解读完成后，主动问用户有没有哪个小节需要更详细的展开。
