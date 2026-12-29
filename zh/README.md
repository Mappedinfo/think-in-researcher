# Think in Researcher

像一位有经验的研究者 / 导师一样，就「怎么做科研」给出通用方法与建议的 skill。

读文献、选题、设计实验、写论文、作报告、投稿与回复审稿、科研习惯，以及术语、研究对话、方法必要性与第一性原理——先给判断，再给依据和建议，
并引用书、博客、演讲与经验文章（不必高影响因子，只要逻辑自洽、与已有建议不冲突）。
只转述文献，不放原文全文。

> 在线预览：<https://mappedinfo.github.io/think-series/think-in-researcher/> · 系列站：<https://mappedinfo.github.io/think-series/>

## 内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | 入口：世界观、**招牌模板「30 秒讲清研究：背景 → 输入 → 方法 → 输出 → 评价」**、常见误区、常见做法、回答流程、引用规则、路由表 |
| `references/<主题>.md` | 12 个主题文件（见下） |
| `references/references.md` | 参考文献表（70 条，APA 第 7 版） |
| `references/source-notes.md` | 要点卡：短引用 → 主张转述 → 引用边界 |
| `references/sources.json` | 文献元数据快照（Crossref / DataCite / 手工核对） |
| `scripts/build_references.py` | 文献入库、生成与核对脚本 |

主题文件：`research-paradigms` · `research-framing` · `choosing-problems` · `literature-reading` · `research-design` ·
`experiment-practice` · `paper-writing` · `plain-language` · `figures-and-talks` · `review-and-rebuttal` · `research-life` ·
`research-judgment`

## 使用

把本目录放到 ZCode 的 skill 目录（如 `~/.zcode/skills/think-in-researcher/`）即可被自动发现；
也可以直接让 agent 读 `SKILL.md` 并按其中的路由表查阅 `references/`。

## 维护

文献表不手改。增删文献走 `scripts/build_references.py`：

```
python scripts/build_references.py search "…"     # Crossref 检索
python scripts/build_references.py add DOI --author … --year … --expect "…" --theme "…" --note "…" --caveat "…"
python scripts/build_references.py build          # 重新生成 references.md 与 source-notes.md
python scripts/build_references.py check          # 核对正文引用
```

## 相关

- 系列站：<https://mappedinfo.github.io/think-series/> · 给模型读的一页：<https://mappedinfo.github.io/think-series/llms.txt>
- 姊妹 skill（同作者，本地工作区）：`coherence`（起承转合 + 总分总：写作与汇报的骨架）、`rigor`（实验设计与数字溯源）

## License

MIT
