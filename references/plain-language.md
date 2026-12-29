# Plain language: Cutting jargon and clichés out of the text you deliver

Answers questions such as “Why does my writing read more and more convoluted?”, “Why does AI writing look fake at a glance?”, “How do I make an abstract clear?”, and “Can code, papers, and everyday writing share one standard?”. Read it when writing a paper or abstract, writing code, writing documentation, or revising a student's draft. Paragraphs and structure of papers are in `paper-writing.md`; how to give talks is in `figures-and-talks.md`.

## Core claims

1. **Working drafts and final drafts are two different things: variable names can be short and drafts can be casual while you work, but the text you deliver must be rewritten for the reader.**
   A working draft is for your eyes only, and its goal is speed: variable names like x, tmp, df2, half-finished sentences, abbreviations only you understand—all fine. A final draft is for the reader: the reader has only the text, not the context in your head, and every piece of setup you leave out they have to supply themselves. Becker (2007) says the number-one obstacle to academic writing is the perfectionism of “having to get it right the first time”—pour the ideas out first; but what you pour out is a working draft, and before delivery you need a separate version rewritten for the reader. **There is only one test: can the reader understand it from the text alone?** Papers, abstracts, documents, shared code, and emails that leave your hands are all final drafts.

2. **Three kinds of text, three standards; mixing them is the source of many flaws: code is clean and clear, a paper is detailed where needed and brief elsewhere, language is plain, easy to understand, and as concise as possible.**
   Code should be short and exact: function names say “what it does”; the larger the scope, the more self-explanatory the name should be; clear structure matters more than many comments [Experience]. A paper is not better the shorter it is—it should be detailed where needed: method details, key results, and the difference from prior work must be written through, while background and repetition are written once (Mensh & Kording, 2017); **the abstract especially must make the paper's contribution clear**, because most readers read only the abstract (Schimel, 2012). Language (emails, documents, everyday writing) seeks to be plain, easy to understand, and as concise as possible: concrete verbs, concrete nouns, no pileup of jargon (Orwell, 1946; Strunk & White, 2000). Using code's “shortness” to cut details a paper needs, or using a paper's “detailed where needed” to write an email, is a mismatch.

3. **Jargon and clichés are not sophisticated vocabulary; they are a signal of thinking that is not finished.** Orwell (1946) points out that political and academic language is often occupied by ready-made phrases, dead metaphors, and empty clichés, which writers use in place of “what I actually want to say.” Pinker (2014) says clarity is not shallowness; Sword (2012)'s sample of academic prose also finds that well-received texts tend to use concrete verbs and clear narrative rather than abstract nouns and jargon. **The test: replace the word with “who + did what + with what result”; if the sentence becomes empty, the original word was empty to begin with.** Example: “empowering the business with data through a closed loop”—who, on what data, did what, with what result? If you cannot answer, the sentence carries no information.

4. **Verbs are the engine of the sentence; nominalization buries the verb and makes the reader take one more detour.** The typical Chinese symptom is a light-verb + noun construction (conduct / carry out / achieve / have / make + noun): “performed an analysis of the data” → “we analyzed the data”; “achieved an improvement in performance” → “performance improved by X%”. English nominalization works the same way: use of X → X uses, provide an explanation → explain (Pinker, 2014; Strunk & White, 2000). Once the shell verb is deleted, subject and action meet directly and the sentence immediately gets shorter.

5. **The information flow of the sentence determines how readable it is: old information first, new information last, subject and verb close together.** Gopen & Swan (1990)'s core observation: readers understand by sentence structure, not by author intent; put known information first and the new information you want to emphasize last, keep subject and verb close, and maintain the “topic–comment” progression. Pinker (2014) calls the same principle “the classic style.” The Chinese-language version of this rule: say first what the reader already knows (the model, data, or object in the preceding text), then give the action immediately, and put the conclusion you most want remembered at the end; do not stuff twenty characters of modifiers between subject and verb.

6. **Explain a term the first time it appears, and cutting half the adjectives and adverbs usually leaves the meaning unchanged.** A reader's first encounter with a term is where they pay: say in one sentence what it is, give an example or a citation, and only then can you safely use the abbreviation later (Glasman-Deal, 2010; Alley, 2018). Adjectives and adverbs often stand in for evidence: “very significantly and substantially improved performance”—by how much? Compared with what? If you cannot say, delete the adjectives and write the number (Strunk & White, 2000). Test: delete an adjective or adverb; does the truth of the sentence change? If not, cut it [Experience].

7. **Read it aloud, look at it the next day, have a peer read it—the three cheapest and most effective checks.** Reading aloud exposes what is convoluted: a sentence you cannot get through in one breath or have to reread, the reader cannot get through either [Experience]. Looking at it again after a night thins the author's “I know what I meant” filter, and you see the redundancy and jumps you could not see yesterday (Becker, 2007). Have a peer read it and restate your contribution; if they restate it wrongly, it is not their comprehension that is weak, it is the text that is not clear (Pinker, 2014's reader's perspective). The three moves catch sentences, structure, and information respectively.

8. **AI-generated prose has fingerprints: symmetrical parallelism, empty grand words, the rule of three, a sentence of elevation at the end of every paragraph.** Common features: everything is “not only… but also…,” “both… and…”; a three-part structure padded to three when there are only two; openings wrapped in grand words (deep, comprehensive, empower, paradigm); a closing sentence “this offers new possibilities for….” Kobak et al. (2025) found in the biomedical literature that after ChatGPT appeared the frequency of words such as delve and underscore rose abnormally—words the model loves and people rarely use left an “excess vocabulary” fingerprint. For how to cut them, see the table below.

9. **Plain language is neither colloquialism nor a lowering of rigor: explaining a complex thing clearly is the higher skill.** Pinker (2014) says clarity is not shallowness; Sword (2012) says good academic writing often carries a personal voice. Concretely: keep the terms you need (they bring precision), explain them at first appearance, and use verbs and concrete nouns in the remaining sentences; what you cut is decoration that carries no information, not qualifiers or evidence strength. The criterion is not “does it sound conversational” but “can a first-time reader get exactly the information you meant them to get.”

## How to use it when giving advice

**Split the drafts first: two columns, not repeated edits on one file**
- Working draft: variable names, abbreviations, arrows, half-finished sentences—anything goes; the only purpose is to pour the ideas out (Becker, 2007; Silvia, 2018). The same goes for code prototypes: x, tmp, df2 are fine in a scratch script [Experience].
- Final draft: start a separate version, rewrite it from the reader's perspective, and restore background, definitions, units, and “why we did it this way” [Experience].
- Test: only you can understand it → working draft; the reader can understand it from the text alone → final draft. Reviewers, collaborators, users, and you three months from now will only ever read the final draft [Experience].
- Put the two columns in different files or branches; do not do a bulk find-and-replace of the short names from the working draft at midnight before submission and hand that in [Experience].

**Three kinds of text, three standards (keep this table within reach)**

| Text | Standard | Do | Don't |
|---|---|---|---|
| Code | Clean and clear | Function names say “what it does”; the larger the scope, the more readable the name; comments explain “why” | Do not sacrifice clarity for shortness; no paper-style preamble |
| Paper | Detailed where needed, brief elsewhere | Write through method details, key results, and differences from prior work; background written once; **the abstract states the contribution** | Do not cut details needed for reproduction for the sake of brevity; no information-free preamble |
| Language | Plain and as concise as possible | Short sentences, verbs, concrete nouns; conclusion before reasons | Do not pile up jargon; no filler such as “it is worth noting” |

**The abstract: it must make the paper's contribution clear**
- Answer four questions first, one sentence each at minimum: What problem was solved? By what method? What was found? So what? (Mensh & Kording, 2017; Schimel, 2012)
- Contribution sentences should be specific about action and object: “We propose X and show on Y that Z”; avoid sentences that report only the action, such as “This paper studies…” or “We conducted an in-depth exploration” [Experience].
- Give each result “direction + magnitude + comparison”: on what metric, compared with what, by how much; the numbers must be findable in the body (Alley, 2018).
- Do not write “has important theoretical and practical significance”; stating the conditions of applicability and the boundaries is more credible [Experience].
- Delete-adjectives test: delete all adjectives and adverbs from the abstract; if it still reads and reads more clearly, those words were clichés (Strunk & White, 2000).
- Have someone in the same field who does not know your work read it and restate “what was done, what was found, why it matters” [Experience].

**Jargon and clichés: spotting and replacing**

| Jargon / cliché | What it pretends to say | Replace with |
|---|---|---|
| empower / lever / closed loop / underlying logic / paradigm | who exactly did what and changed what | “We added Y to X, moving Z from A to B” |
| brand-new / first of its kind / fills a gap | the difference from prior work | State the difference directly: “Compared with A, we did C on B” |
| significantly improved / works well / achieved good results | direction and magnitude | “N percentage points above baseline on metric X” |
| in-depth exploration / systematic study / comprehensive analysis | no information | “We tested the relationship between A and B” |
| it is worth noting / in summary / overall | no information | Delete; if you truly need emphasis, put that thing at the end of the sentence (Gopen & Swan, 1990) |
| it is well known / it is easy to see | the author may not have thought it through | Give a citation or a derivation; if it is basic enough to need no proof, delete |
| has important theoretical and practical significance | no information | State the specific use and the conditions of applicability |
| leverage | use, draw on | use / build on / apply |
| delve (into) | study, analyze | examine / study / analyze |
| robust | stable under what perturbation | “still holds X under noise / a new batch of data / missing samples” |
| novel | it is new | State clearly what differs from what; leave “new” for the reader to judge |
| state-of-the-art | better than what, by how much | “N above Y on benchmark X” (state the conditions) |
| significantly | statistically significant, or “a lot”? | Give the statistic or effect size; if not significant, do not say it |
| underscore / highlight | emphasize | show / confirm; or state the concrete fact |

**Turn nominalizations back into verbs**
- On seeing “conduct / carry out / achieve / have / make / perform + noun,” restore the noun to a verb first: “performed an analysis of…” → “analyzed…”; “achieved an improvement in…” → “…improved…”; “has the characteristic of…” → state the characteristic directly (Strunk & White, 2000; Orwell, 1946).
- English: “We performed an analysis of X” → “We analyzed X”; “the utilization of X enables a reduction in Y” → “using X reduces Y” (Pinker, 2014).
- After rewriting, check the subject: if it is a “-ness,” “-tion,” or “situation” word, it probably needs another pass [Experience].

**Subject next to verb, old before new**
- Four rewriting steps: ① circle the subject and the predicate verb; ② move the long modifier between them to the end or split it into a second sentence; ③ move what was mentioned earlier to the front; ④ put the word you most want remembered at the end (Gopen & Swan, 1990; Pinker, 2014).
- Example: “For the patient data collected under strong noise from three hospitals, we adopted a graph-neural-network-based model to clean it.” → “We cleaned the patient data with a graph neural network; the data came from three hospitals and was very noisy.” [Experience]
- At the paragraph level: the first sentence gives the judgment, the last sentence places the landing point; the next paragraph opens by picking up the concept that ended the previous one (Gopen & Swan, 1990; Mensh & Kording, 2017).

**Terms and adjectives**
- At a term's first appearance: full English name + abbreviation + one sentence on “what it is”; use the abbreviation consistently afterwards (Glasman-Deal, 2010; Alley, 2018).
- When a new symbol appears, define its meaning, unit, and range [Experience].
- Delete adjectives and adverbs: “very significantly and greatly improved” → “improved by N on X”; “a novel, pioneering method” → “method” + the concrete difference (Strunk & White, 2000).
- Keep one most important number per paragraph; send the rest to a figure or an appendix table [Experience].

**AI-generated prose: four fingerprints and how to cut them**

| Fingerprint | What it looks like | How to cut it |
|---|---|---|
| Symmetrical parallelism | “not only… but also…”, “both… and…”; two clauses of equal length | Keep only the half that carries information, or split into two factual sentences |
| Empty grand words | “deeply empower”, “comprehensively improve”, “paradigm reconstruction” | Replace with action + object + number (Orwell, 1946) |
| Rule of three | Everything comes in “three points,” “first—second—finally”; padding two into three | Write as many as there are; delete the extra one |
| Elevating close | “This offers new possibilities for…” at the end of every paragraph | Delete the whole sentence; end the paragraph on a fact or a judgment (Gopen & Swan, 1990) |

- Bottom line on using models: let them fix grammar, compress redundancy, check consistency—fine; **do not let a model decide “what the contribution is”**, that is the author's job; a model-generated sentence that reads smoothly does not mean it carries information (Kobak et al., 2025).
- Self-check: read a paragraph to a peer and ask “which sentence do you remember?” If the answer is “every sentence read smoothly, but I cannot say the point,” it is generated prose [Experience].

**Three checks**
- Read aloud: mark anything where you stumble, run out of breath, or have to reread, and fix it [Experience].
- Look again the next day: let it sit overnight; the next day do one thing only—cut one sentence per paragraph and one word per sentence (Strunk & White, 2000; Becker, 2007).
- Have a peer read it: find someone in the same field but not your subfield and ask them to restate “what was done, what was found, why it matters”; wherever they restate it wrongly is where it was not made clear [Experience].

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| Variable names and drafts made while working should also follow publication standards | Working drafts aim at speed, final drafts are rewritten; keep the two columns separate | (Becker, 2007; Silvia, 2018) |
| Concise means the shorter the better | Three kinds of text, three standards; a paper is detailed where needed, and the abstract states the contribution clearly | (Mensh & Kording, 2017; Schimel, 2012) |
| Grand words and jargon look professional | Jargon often signals unfinished thinking; well-received academic texts use concrete verbs | (Orwell, 1946; Sword, 2012) |
| Lots of nouns and long sentences are what a paper looks like | Nominalization buries the verb and makes the reader take one more detour | (Pinker, 2014; Strunk & White, 2000) |
| Passive voice must never be used | Look at information flow, not voice; old information first, new information at the end | (Gopen & Swan, 1990) |
| Keep the abstract modest; the body will explain it | The abstract must state the contribution independently; most people read only the abstract | (Mensh & Kording, 2017) |
| Readers will look up terms themselves | Explain at first appearance; the reader will not fill in the background for you | (Glasman-Deal, 2010; Alley, 2018) |
| Many adjectives make the prose sound commanding | Delete the adjectives and the meaning of the sentence usually does not change | (Strunk & White, 2000) |
| “In summary” helps the reader transition | It carries no information; transitions come from old information pointing back to the previous sentence | (Gopen & Swan, 1990) |
| If AI-polished prose reads smoothly, it is good | Smooth does not mean informative; stock phrases and parallelism are fingerprints of generated prose | (Kobak et al., 2025) |
| Plain language means no jargon at all | Clarity is not shallowness; keep necessary terms, delete decorative words | (Pinker, 2014; Sword, 2012) |
| Shorter variable names are always better in code | The larger the scope, the more readable the name must be; names say “what it does” | [Experience] |
| Not writing good sentences means not enough talent | Writing depends on schedule, rewriting, and revision | (Silvia, 2018; Becker, 2007) |

## Controversies and frontier

- **How far should “conciseness” go**: Strunk & White (2000)'s “omit needless words” is consensus, but specific rules such as “ban the passive voice” and “use short sentences” have been revised by modern stylistics; Chinese has no corresponding unified standard, and what transfers are the principles (verbs first, information flow), while specific rules have to be tried in your own field [Experience].
- **Should academic writing have a personal style**: Sword (2012) holds that well-received academic texts often carry a personal voice; the other camp asks for academic papers to be anonymous and depersonalized. Each has a point: methods and results are depersonalized, while discussions and opinion pieces can carry the author's stance [Experience].
- **The tension between clarity and precision**: Pinker (2014) takes clarity as the highest standard; but some terms lose precision when put into plain words. The common compromise is “keep the term + explain it at first appearance + plain words elsewhere” [Experience].
- **The boundary of AI-assisted writing** (frontier, preliminary): Kobak et al. (2025) use word-frequency shifts to show that LLM-assisted writing leaves detectable cliché fingerprints; but word frequency cannot determine whether a single paper was written by a model, nor prove that using a model to fix grammar is always harmful. Journal disclosure norms are still forming [Experience].

## Citation boundaries

- Orwell (1946): a 1946 essay, not an academic writing standard; its rules carry the flavor of their time and are better treated as principles than as dogma.
- Pinker (2014): aimed at general-interest nonfiction writing; academic paper conventions (terms, passive voice) do not fully apply.
- Strunk & White (2000): a 20th-century American English traditional norm; some rules (such as banning the passive voice) have been revised by modern stylistics.
- Gopen & Swan (1990): based on English rhetorical experience; the rules are tendencies, not absolute grammar; what transfers to Chinese is the “information flow” principle.
- Sword (2012): based on sampling and genre analysis of academic texts; standards of “good” vary by discipline.
- Kobak et al. (2025): word-frequency analysis of the biomedical literature; it cannot be used to judge whether a single paper was written by an LLM.
- Becker (2007): aimed at sociologists/humanists; personal, essayistic advice.
- Silvia (2018): aimed at psychology/social science writers; some advice leans on personal experience.
- Glasman-Deal (2010): a textbook for non-native English speakers, with examples mainly from STEM.
- Alley (2018): uses engineering and technical writing as examples; covers papers, reports, proposals, and other genres.
- Mensh & Kording (2017): paper-structure advice for experimental/computational science, not a formatting guide.
- Schimel (2012): aimed at ecology/natural sciences; “story” does not mean fabricating narrative.
