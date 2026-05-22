# Paper Reading — 学术论文深度解读

把英文学术 PDF 论文变成逐节精读的中文解读，输出美观的学术期刊风格 HTML 文件（KaTeX 数学渲染）。

**三段式逐节解读**：原文核心 + 大白话解释 + 与你的研究的关联

**两套视觉风格**：V1 经典暖调学术排版 · V2 Editorial Forest 现代杂志风

## 预览

### V1 — 学术期刊风格（默认）

![V1 Academic Journal](images/v1-academic-journal.png)

### V2 — Editorial Forest 风格

![V2 Editorial Forest](images/v2-editorial-forest.png)

### 总结对照表 & 创新点定位

![Comparison Table](images/v1-comparison-table.png)

## 怎么用

把这个 skill 放到你的 AI 编码助手的 skills 目录下，直接用自然语言触发：

- **Claude Code / Anthropic Claude Agent SDK** — 放到 `~/.claude/skills/paper-reading/`
- **Codex (OpenAI)** / **Cursor** / **Windsurf** — 放到对应 agent 的 skills 或 rules 目录
- 任何支持 markdown skill 定义的 AI agent 都可以运行

触发一句话就够了：_"帮我读一下这篇论文"_，然后给 PDF 路径。

Skill 会自动提取全文、识别论文结构、逐节生成三段式解读（原文引用 + 白话解释 + 与你的研究的关联），最后输出一个浏览器打开即看的 HTML 文件，数学公式用 KaTeX 自动渲染。

## 安装

```bash
mkdir -p ~/.claude/skills/paper-reading
cp SKILL.md ~/.claude/skills/paper-reading/
```

## 适用场景

金融 / 经济 / 计量领域的学术论文，对时间序列分析与尾部风险建模有专门优化。解读时会自动关联用户的具体研究框架。
