# Research framing: Turning “I am working on X” into an answerable, evaluable research question

Answers questions such as “How should I write my research question?”, “How do I structure a thesis proposal / research plan?”, “Why is my introduction always called illogical?”, and “What do I do when my idea is still vague?”.
Read it when writing a thesis proposal, a proposal, an introduction, or an abstract, or when stuck at “I don't know what to study.” Topic choice and taste are in `choosing-problems.md`; writing the sections after the introduction is in `paper-writing.md`; designing the study once the question is set is in `research-design.md`.

## Core claims

1. **Research starts from a question, not from a system, method, or dataset.** Booth et al. (2016) write the first step as “find a problem, then formulate it as an answerable research question”; Whitesides (2004) asks writers to answer four questions first: What is the problem? Why is it important? What is the solution? What is the evidence? The common belief it overturns is “I am building a platform/system/model, and research will follow once it is done”—the system is a means, the question is the entry point. When someone says “I am working on X, help me write the introduction,” ask first: which question does X answer, and on what grounds would you judge that it has been answered? Evidence strength: practitioner experience (consensus of classic writing guides, not an empirical finding).

2. **A research question has to pass the “so what” test.** Booth et al. (2016)'s test is simple: if this question is answered, whose judgment about what changes? Questions that fail are often just “I want to know” or “nobody has done this yet”—scarcity is not value. If you offer “nobody has done it” as the reason, the reviewer's next question is “why is it worth doing.”

3. **A good question can be stated as a one-sentence claim; if you cannot state it, you have not thought it through.** Mensh & Kording (2017) say that if you cannot state the paper's contribution in one sentence, the research is not thought through; Whitesides (2004)'s four questions and the three sentences “problem–insight–result” (Peyton Jones, 2016) are three ways of asking the same thing. Schimel (2012) calls it the “storyline”: fix the problem–result–significance throughline first, then write sentences.
   **Template for the one-sentence claim: In [setting], [approach] is [better / more stable / cheaper] than [baseline] on [metric], because [mechanism].**

4. **A research question must be falsifiable and able to state its boundaries.** A question that no result could refute (“How can we improve user satisfaction?”) is not a research question. A testable question states at least three things: the object and conditions, the comparison (baseline/control), and the criterion (metric or observation).
   In Booth et al. (2016)'s argument model “claim–reason–evidence–qualification,” the qualification is part of the question, not a patch added at discussion time. This is a basic requirement of research design; for the mechanism and practice, see `research-design.md`.

5. **The introduction is a narrowing funnel, not a literature review.** Glasman-Deal (2010) points out that each section has a fixed rhetorical function: the introduction establishes the “gap” and the “goal,” the methods establish credibility, the results report findings only, the discussion explains significance and limitations. The most common failure of an introduction is laying out the whole field without stating that gap and “so this is what we do”; writing the introduction and conclusion first, then the methods, makes the contribution fall out backwards (Peyton Jones, 2016). Four steps: field and consensus (one or two paragraphs) → the missing piece in what is known → what we do and what the contribution is → why it matters.

6. **A proposal is evaluated on whether idea–path–output closes.** Botham et al. (2017)'s rule is to state the field's gap and “why it must be done now” first, then align goals, hypotheses, experimental path, risk mitigation, and evaluation criteria with one another. Reviewers will not fill in the logic for you: goals must trace to a path, the path to evaluation, and evaluation to the gap. The common disease is three unrelated goals, a pile of techniques in the methods, and not one sentence saying what would count as success.

7. **Narrowing from an interest to a question happens on paper, one draft per step.** Booth et al. (2016)'s practice is to narrow a vague interest into a testable research design; Nielsen (2004) suggests rewriting the same question in several formulations to find a way in. The common belief it overturns is “think it through before you write”—writing it clearly and thinking it through are the same act, and failure on paper is cheaper than failure at the bench.

8. **The wording of the research question decides the design that follows.** “Can we do X” forces you to set feasibility criteria; “why does X work” forces you to find a mechanism and controls; “under what conditions does X fail” forces you to run boundary experiments. [Experience] Which question form to choose depends on the resources you hold and on whether the field currently lacks feasibility evidence or mechanism evidence. Once the wording is fixed, variables, controls, and metrics are fixed with it—which is why the wording is worth revising three times.

9. **When the question is unclear, it is fine to scale it down first.** Schwartz (2008) says that the “feeling stupid” of real research comes from knowing what you do not know, and is a normal sign of moving from solving problems to finding them; Steinhardt (2018) suggests splitting tasks into 20-minute to 2-hour blocks, sorted by “fastest reduction in uncertainty per unit time.” [Experience] When you hold several candidate questions and cannot tell which is doable, pick one by this rule and probe it first.

## How to use it when giving advice

### The 30-second five-slot pitch: fill the slots first, then write

| Slot | Ask yourself |
|---|---|
| Background | In what setting, in what real problem? How far have others got? What is the gap? |
| Input | What are you giving me (data / task / hypothesis / existing observations)? |
| Method | What did you do (idea / model / experimental design)? |
| Output | What do you produce (a model? a pipeline? a dataset? a conclusion?) |
| Evaluation | What counts as good—with what metric, compared with whom, under what conditions? |

Template sentence:

> In [background], we have [problem]. Given [input], we propose [method], output [output], and measure it with [evaluation].

**How to use it**: whenever you write a paper or proposal, or open a group meeting, fill in these five slots first; **the slot you cannot fill shows what you have not thought through**, and that slot is the next thing to solve. It is isomorphic to the alignment requirement in Botham et al. (2017), the four questions in Whitesides (2004), and the three sentences “problem–insight–result” (Peyton Jones, 2016)—five fillable slots are a 30-second statement of “what we did” that stands on its own.
Prescription when a slot is empty: [Experience] background empty → go back to the literature for the gap (`literature-reading.md`); input/method empty → run a minimal validation first (`research-design.md`); output empty → ask “what can others take away once this is done”; evaluation empty → go back and confirm the question and the baseline.

### Narrowing a broad interest into a concrete question

- First pass: write only “field + one fact that bothers you”—where current methods fail in what setting, which result conflicts with common sense [Experience]. No contradiction, no question; “I am very interested” is an interest, not a question.
- Second pass: add “so what”: answer it—who would be persuaded, and what practice would change (Booth et al., 2016); if you cannot answer, switch to another fact.
- Third pass: add “why can it be done now”: new data, methods, tools, or observations (Botham et al., 2017). This sentence decides the proposal's urgency.
- Fourth pass: add “what counts as answered”: comparison, metric, conditions under which it holds [Experience]. Without a criterion, the question is still a wish.
- If it fails any of the four passes, go back to the first; do not push it to the next stage by force; keep one main candidate at a time and note the rest as backups [Experience].

### Writing the research question (RQ)

- Form 1 (comparison): Under [conditions], is [method A] better than [baseline B] on [metric], and by how much?
- Form 2 (mechanism): Is [phenomenon] caused by [mechanism]? Under what conditions does it hold?
- Form 3 (boundary): Under what [conditions / distributions] does [method] fail, and what is the criterion?
- Self-check for a good question [Experience]: Can data refute it? Is there a comparison? Is the metric measurable? Can it be completed within the time and resources you can invest? “Can we build an X system” is an engineering question; “under what conditions does X save Z compared with Y” is a research question.
- Tell it to a layperson in one sentence (see `plain-language.md`); if you cannot, jargon is often covering for something you have not thought through.

### Writing a proposal

- Structure (general) [Experience]: problem and gap → goals (one to three, testable) → hypotheses / research questions → method path (one path per goal) → evaluation criteria and expected outputs → risks and alternatives → timeline.
- Every item points back to the gap (Botham et al., 2017); after writing, check whether “idea–path–output” closes.
- Risks need concrete alternatives like “if A does not hold, switch to B,” not a vague “we will work hard to solve it” [Experience].
- Write the abstract and conclusion first, then the methods (Peyton Jones, 2016); write the abstract with the five slots and make the contribution clear (see `paper-writing.md`).

### Writing the introduction

- Four-step funnel: field and consensus → gap → our approach and contribution → significance (Glasman-Deal, 2010; Schimel, 2012).
- The gap must be specific: insufficient evidence, inadequate methods, or unexplored boundaries; do not write “research is not deep enough” [Experience].
- Every paragraph of related work serves the gap; it is not a literature list (see `literature-reading.md`).
- Write the claim in one sentence first, then check whether every paragraph makes way for it (Mensh & Kording, 2017; Zhang, 2014).

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| I am building a system/platform; a research question will follow once it is done | The system is a means; the question is the entry point | (Booth et al., 2016; Whitesides, 2004) |
| Nobody has worked in this direction, so it is worth doing | Scarcity is not value; it has to pass the “so what” test | (Booth et al., 2016) |
| The newer and bigger the idea, the better | A “big” idea that cannot state the gap, path, and evaluation is not a research question | (Botham et al., 2017) |
| Write the research question broadly so there is room to narrow later | A broad question has no criterion; an answerable question always carries conditions and boundaries | (Booth et al., 2016) |
| The introduction is a tour of the field's background | The introduction establishes the gap and the goal; it is not an encyclopedia | (Glasman-Deal, 2010; Schimel, 2012) |
| Wait until you have thought it through before writing | Writing it clearly and thinking it through are the same thing; failure on paper is cheaper than failure in the lab | (Booth et al., 2016; Nielsen, 2004) |
| A proposal is strong if the methods are new and the techniques pile up | Reviewers look at whether idea–path–output closes | (Botham et al., 2017) |
| If one sentence cannot explain it, leave it to the body of the paper | Not explainable in one sentence = not yet thought through | (Mensh & Kording, 2017) |
| A research question can only be asked as “How…?” | The comparison / mechanism / boundary forms are more testable; “How” questions often lack a criterion | [Experience] |
| It is fine to add the introduction after the paper is written | The contribution is derived backwards; write the introduction and conclusion before the methods | (Peyton Jones, 2016) |

## Controversies and frontier

- **Question-driven or method-driven?**: Steinhardt (2018) argues for sorting by “reducing uncertainty,” Nielsen (2004) distinguishes “problem solvers” from “problem finders.” This is not an empirical dispute but a difference in practitioner preference [Experience]. Practical advice: method-oriented early, question-oriented in the middle, but at any point you should be able to describe method work in the language of a question.
- **Should you write a proposal before starting?**: Botham et al. (2017)'s alignment requirements serve external applications; Steinhardt (2018)'s quick scouting serves finding a question before committing, and the two do not conflict. If you cannot fill the five slots, run a small experiment to reduce uncertainty, then come back and fill them.
- **The boundary for AI-assisted proposal writing**: using a model to compress length or fix sentence structure is fine; the claim, gap, and evaluation criteria must come from the researcher [Experience]. There is no empirical research on proposal writing to cite—this is a gap; do not make up “studies show.”
- **How to judge “importance”**: Hamming (1986) says to ask what the most important questions in the field are; this may be too heavy for junior graduate students—[Experience] do small contributions that can be adopted first, then move to bigger questions.

## Citation boundaries

- Booth et al. (2016): for humanities, social sciences, and general research writing; specific design practice in experimental science needs methodological literature alongside.
- Whitesides (2004): the author's personal experience, with examples from chemistry/materials; the four questions are a starting point for writing, not a method for choosing topics.
- Botham et al. (2017): aimed at U.S. biomedical career-development grants (K series); “idea–path–output” transfers, but adapt the specifics to the funder—do not treat it as a scoring rubric for every grant.
- Mensh & Kording (2017): paper-structure advice, not a journal formatting guide; “one paper, one thing” is a principle of writing organization, not a denial that one project can produce several papers.
- Glasman-Deal (2010): a textbook for non-native English speakers with examples mainly from STEM; the “function” of each section is a rhetorical description, not a fixed template.
- Schimel (2012): oriented toward ecology/natural sciences; “story” does not mean fabricating narrative—the throughline must be supported by data.
- Peyton Jones (2016): a talk aimed at computer science papers; “write the introduction and conclusion first” is a sequencing suggestion, not a demand that the introduction be final in one pass.
- Zhang (2014): experience-based advice in the Ten Simple Rules series, not a systematic review.
- Steinhardt (2018): the author's self-described framework, not empirical research; the 20-minute to 2-hour task blocks are his own practice.
- Nielsen (2004): a long 2004 blog post, the original site currently inaccessible (per the Wayback archive); “problem solver / problem finder” is the author's classification, not an empirical typology.
- Schwartz (2008): a one-page essay meant to encourage students, not methodology; do not cite it as a “research finding.”
- Hamming (1986): the transcript of a 1986 talk aimed at computer science/mathematics researchers; experience-based talk, not empirical research.
