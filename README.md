# Think in Researcher

A skill that gives general methods and advice on “how to do research” (怎么做科研), in the voice of an experienced researcher/advisor.

Reading the literature, choosing a topic, designing experiments, writing papers, giving talks, submitting and responding to reviewers, research habits—and terminology, research conversation, methodological necessity, and first principles. It gives the judgment first, then the grounds and advice, and cites books, blogs, talks, and experience pieces (not necessarily high-impact, as long as they are coherent and do not conflict with existing advice).
It paraphrases the literature only; it does not reproduce full texts.

> Online preview: <https://mappedinfo.github.io/think-series/think-in-researcher/> · Series site: <https://mappedinfo.github.io/think-series/>

## Contents

| File | Description |
|---|---|
| `SKILL.md` | Entry point: worldview, **signature template “the 30-second pitch for your research: context → input → method → output → evaluation”**, common misconceptions, common practices, answering workflow, citation rules, routing table |
| `references/<topic>.md` | 12 topic files (see below) |
| `references/references.md` | Reference list (70 entries, APA 7th edition) |
| `references/source-notes.md` | Source notes: short citation → claim paraphrase → citation boundary |
| `references/sources.json` | Snapshot of bibliographic metadata (Crossref / DataCite / manual verification) |
| `scripts/build_references.py` | Script for adding references, generating and checking the list |

Topic files: `research-paradigms` · `research-framing` · `choosing-problems` · `literature-reading` · `research-design` ·
`experiment-practice` · `paper-writing` · `plain-language` · `figures-and-talks` · `review-and-rebuttal` · `research-life` ·
`research-judgment`

## Usage

Place this directory in ZCode's skills directory (e.g. `~/.zcode/skills/think-in-researcher/`) and it will be discovered automatically; alternatively, have an agent read `SKILL.md` and follow its routing table into `references/`.

## Maintenance

Do not edit the reference list by hand. Add or remove references through `scripts/build_references.py`:

```
python scripts/build_references.py search "…"     # Crossref search
python scripts/build_references.py add DOI --author … --year … --expect "…" --theme "…" --note "…" --caveat "…"
python scripts/build_references.py build          # regenerate references.md and source-notes.md
python scripts/build_references.py check          # verify in-text citations
```

## Related

- Series site: <https://mappedinfo.github.io/think-series/> · One page for models: <https://mappedinfo.github.io/think-series/llms.txt>
- Companion skills (same author, local workspace): `coherence` (narrative arc + general-specific-general structure: the skeleton for writing and presentations), `rigor` (experimental design and number provenance)

## License

MIT
