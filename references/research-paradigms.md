# Research paradigms and the disciplinary map: Paradigms, frameworks, workflows, data, methods, and metrics in research methodology

This is a methodological map for “how to do research,” not a theory of any single discipline: it answers “which research orientation does my question belong to,” “what framework do I use to build the argument,” “what steps run from question to reproduction,” and “how do data, methods, and metrics match the question.”
For a fuller treatment, see GIStudioNote's research-map-researcher note; this file gives only judgments and workable coordinates.

## Core claims

1. **The research question determines the research paradigm and design; the method toolbox does not determine the research.** Booth et al. (2016) narrow a study from a problem to an answerable research question; Edmondson & McManus (2007) require internal consistency among the question, prior research, design, and contribution; Kaplan (1998)'s “law of the instrument” warns that the tool decides what problems you see.
   **When you hear “I want to use method X,” ask first: what question does X answer, and could you answer it without X?** (Practitioner consensus)
2. **Quantitative, qualitative, mixed methods, design science, and critical/participatory approaches are research orientations, each carrying ontological and epistemological assumptions; they cannot be treated as mere technical options.** Kuhn (1996) shows that a community shares exemplars and vocabulary, and that “what counts as a question” varies with the paradigm; Lincoln & Guba (1986)'s naturalistic inquiry has its own standards of rigor; Hevner et al. (2004) place design science and behavioral science side by side as two paradigms.
   **Choosing an orientation means accepting its evidence standards and limits; you cannot borrow the method while disowning the assumptions.** (Methodological consensus)
3. **Whether an argument stands depends on whether claim–reason–evidence–qualification closes; one paper tells one story.** Booth et al. (2016) use this model to narrow a vague interest into a research design; Mensh & Kording (2017) require a single throughline, one function per paragraph, and a judgment in each paragraph's first sentence; Whitesides (2004)'s four questions are the compressed version of the same thing.
   **A qualification is not weakness; it marks the scope in which the conclusion applies.** (Practitioner consensus)
4. **Research design is a matching problem among question, prior research, design, and contribution, not a pile of methods.** Edmondson & McManus (2007)'s methodological fit requires all four to align; Whetten (1989) says the contribution lies in what changes relative to prior research in what/why/when/how; Shadish et al. (2002)'s causal inference requires an explicit comparison group, temporal structure, and ignorability assumptions.
   **A newer method does not mean a bigger contribution; if it does not fit, go back to the question.** (Practitioner consensus)
5. **Credibility comes from controls, preregistration, transparent reporting, and reproducibility—not from significant results or large data volumes.** Simmons et al. (2011) show that researcher degrees of freedom suffice to make any result “significant”; Nosek et al. (2018) keep confirmatory and exploratory research on separate books; Kass et al. (2016) require effect size, sample size, and uncertainty to be fixed from the design stage; Sandve et al. (2013) and Pineau et al. (2021) turn reproduction into a daily habit and a reporting checklist.
   **(Empirical evidence + practitioner consensus)**
6. **Metrics are proxies for evidence, not quality itself; before choosing a metric, state the construct validity and the threats to validity.** Internal validity, external validity, and reliability are the skeleton of evaluation (Shadish et al., 2002); qualitative research maps them to credibility, transferability, dependability, confirmability, and authenticity (Lincoln & Guba, 1986); effect sizes and confidence intervals carry more information than a single p value (Kass et al., 2016); citation metrics are shaped by the Matthew effect and by the time window (Merton, 1968; Hicks et al., 2015; Wang et al., 2017).
   **(Practitioner consensus)**
7. **The workflow is iterative: question, literature, design, analysis, and writing loop back, but every step must leave a checkable record.** Preregistration, lab notebooks, version control, and data management plans (FAIR) let later readers retrace the path (Nosek et al., 2018; Sandve et al., 2013; Goodman et al., 2014; Wilkinson et al., 2016); writing is not the last step either—state the claim and the evidence at design time (Zhang, 2014; Mensh & Kording, 2017).
   **(Practitioner consensus + [Experience])**

## The disciplinary map at a glance

| Dimension | At a glance |
|---|---|
| Dominant paradigms | Empirical/postpositivist (quantitative), interpretivist/constructivist (qualitative), pragmatist/mixed methods, design science/engineering research, critical/participatory |
| Research frameworks | Claim–reason–evidence–qualification; 30-second five-slot pitch; IMRaD and the rhetorical function of each section; question–prior research–design–contribution fit; preregistration/reproducibility; concept matrix |
| Typical workflow | Question → literature/gap → hypothesis/design → data/experiment → analysis → writing → presentation → review/publication → reproduction |
| Common data | Literature/databases, experimental observations, questionnaires/interviews/focus groups, archival/administrative data, public/replication data, simulation output |
| Common methods | Systematic/narrative review, experiment/quasi-experiment, questionnaire/survey, qualitative interviews/grounded theory/comparative case study, mixed methods, computation/simulation, meta-analysis, benchmark comparison |
| Data processing | Cleaning/coding and reliability, triangulation, preregistration/analysis plan, version control and replication package, data management plan (FAIR), missing-data and outlier handling |
| Evaluation metrics | Construct/internal/external validity, reliability, effect size and confidence intervals, statistical power/reproducibility, qualitative trustworthiness, citation/impact (use with care) |

## Paradigms and traditions

Choosing an orientation = choosing a set of commitments about what exists, how we know, and what counts as good; the five below are common coordinates, not mutually exclusive labels.

### 1. Positivism / postpositivism (quantitative orientation)

**Assumptions**: a reality exists independent of the researcher, but observation is theory-laden and conclusions are fallible and probabilistic; knowledge approaches truth through testable hypotheses, measurement, controls, and refutation (postpositivism stresses fallibility and theory-ladenness more than naive positivism does). **Typical questions**: How large is the effect of X on Y, under what conditions does it hold, can it be predicted? What is the mechanism?
**Data/methods**: experiments, quasi-experiments, surveys, archival/administrative data, simulation; statistical inference and causal identification. **Evaluation criteria**: construct/internal/external validity, reliability, effect size and uncertainty, reproducibility (Shadish et al., 2002; Kass et al., 2016; Montgomery, 2017). **Representative citation and limits**: Shadish et al. (2002) on randomized/quasi-experimental designs and generalizable causal inference; the limit is that meaning, power, and context beyond the “measurable and manipulable” are easily flattened; causal conclusions from observational data rest on assumptions such as ignorability and do not hold automatically.

### 2. Interpretivism / constructivism (qualitative orientation)

**Assumptions**: social reality is inseparable from actors' meanings, language, and practices (constructivism holds that reality is constructed in interaction); knowledge is an interpretation co-constructed by researcher and participants, context-dependent and revisable; the goal is understanding, not universal laws. **Typical questions**: What does this mean to those involved? How do locals understand and negotiate the rules? How are meanings and processes produced?
**Data/methods**: interviews, focus groups, ethnography/participant observation, texts and archives, case studies; coding, thematic analysis, grounded theory, hermeneutic/phenomenological analysis. **Evaluation criteria**: credibility, transferability, dependability, confirmability, plus authenticity and reflexivity (Lincoln & Guba, 1986). **Representative citation and limits**: Lincoln & Guba (1986)'s trustworthiness/authenticity criteria; the limits are small samples and contexts, difficulty of statistical generalization, and researcher influence on coding and interpretation; thick description is not the same as representativeness.

### 3. Pragmatism / mixed methods

**Assumptions**: knowledge is an action-oriented, revisable tool of inquiry that does not bet on a single metaphysical stance; the research question and its consequences determine the combination of evidence, and qualitative and quantitative approaches may complement each other within one study. **Typical questions**: Does the intervention improve outcomes in the target setting? Which combination of evidence best serves the decision? How do the qualitative and quantitative findings explain each other?
**Data/methods**: questionnaire + interview, experiment + process tracing, triangulation across sources; parallel/sequential mixed designs. **Evaluation criteria**: question–design–evidence fit and practical consequences (Edmondson & McManus, 2007); triangulation, interpretive consistency, reproducibility; **“mixed” is not automatically more credible**. **Representative citation and limits**: Edmondson & McManus (2007)'s methodological fit; this skill includes no dedicated philosophical literature on mixed methods, so this is summarized from general methodology knowledge [Experience]; mixing is not simply adding two methods—it requires stating the integration point, conflicts, and boundaries of inference.

### 4. Design science / engineering research

**Assumptions**: knowledge can be generated in the process of building and evaluating an artifact; the object of study is the fit between a problem domain and an artifact, not merely describing or explaining what has already happened. **Typical questions**: Can we design a method/system/process that solves this problem? Under what conditions is it better than a baseline? Why does it work, and at what cost?
**Data/methods**: problem/requirements analysis, design principles, prototype implementation, benchmarks and ablations, case/field evaluation, simulation. **Evaluation criteria**: problem relevance, rigor of design and evaluation, improvement over baselines or practice, reproducibility and maintainability (Hevner et al., 2004). **Representative citation and limits**: Hevner et al. (2004) place design science and behavioral science side by side as two paradigms; the limit is that it is framed for information systems—building a system does not automatically constitute a design science contribution; state the problem class, design knowledge, and evaluation criteria; engineering research prioritizes utility and constraints, which is not the same as explaining “why.”

### 5. Critical / participatory research

**Assumptions**: knowledge is embedded in power, interests, and institutions; research itself participates in reproducing or challenging inequality; participants are not objects of study but co-researchers or collaborators. **Typical questions**: Who benefits and who bears the costs? Which classifications and institutions make inequality appear natural? How can change be pursued together with the community?
**Data/methods**: critical discourse analysis, history/archives, participant observation, action research, community collaboration and co-design; mainly qualitative, possibly combined with quantitative. **Evaluation criteria**: critical awareness and reflexivity, participant empowerment, procedural ethics and accountability, whether power mechanisms are exposed; the researcher's position and interests must be stated. **Representative citation and limits**: this skill's reference list lacks a direct representative source, so the above is general methodology knowledge [Experience]; Kuhn (1996)'s paradigm communities and Star & Griesemer (1989)'s boundary objects help explain “whose terms count”; the limits are a strong normative stance and difficulty of comparison by a single metric, and one must avoid speaking for participants.

## Research frameworks

| Framework | In one sentence | How to use it, and basis |
|---|---|---|
| Claim–reason–evidence–qualification | A defensible judgment consists of a claim, a reason, evidence, and a qualifier | Write introductions, discussions, and reviews; the qualifier marks the scope; based on Booth et al. (2016)'s argument model (often called Toulmin-style) |
| 30-second five-slot pitch | Background → input → method → output → evaluation | For abstracts, proposals, and the opening of a group meeting; the slot you cannot fill is what you have not thought through—go back to the literature or run a minimal validation (Botham et al., 2017; Whitesides, 2004) |
| IMRaD and the rhetorical function of each section | The introduction establishes the gap and the goal, the methods establish credibility, the results report findings only, the discussion explains significance and limitations | Write each section's function sentence before filling in details (Glasman-Deal, 2010); the introduction positions the work in a conversation (Swales, 1990); a single throughline (Mensh & Kording, 2017) |
| Research design fit | Question, prior research, design, and contribution are internally consistent | The method follows from the question and the research stage; the contribution is the change in what/why/when/how (Edmondson & McManus, 2007; Whetten, 1989) |
| Preregistration and reproducibility | Fix hypotheses, primary outcomes, analysis plan, and decision rules before the study; code, data, environment, and seeds can be rerun | Keep confirmatory and exploratory work on separate books (Nosek et al., 2018); intermediate results are generated by scripts and raw data stay read-only (Sandve et al., 2013; Pineau et al., 2021) |
| Literature concept matrix | Define and classify concepts first, then build a “concept × literature” table | Gaps become visible naturally; avoids the one-paragraph-per-paper list (Webster & Watson, 2002; Pautasso, 2013; Bem, 1995) |

## Typical workflow

The workflow is not a straight line: you can loop back from analysis or writing to question, literature, or design; record the reason and evidence for every return [Experience].

1. **Question**: narrow from a phenomenon/contradiction to an answerable research question; pass the “so what” test and the feasibility test (Booth et al., 2016).
2. **Literature/gap**: screen the literature with the three-pass approach, arrange it in a concept matrix, and organize the review around debates and gaps (Keshav, 2007; Webster & Watson, 2002; Pautasso, 2013).
3. **Hypothesis/design**: write falsifiable hypotheses, variables and metrics, comparison groups or ablations; run a minimal validation first (Edmondson & McManus, 2007; Shadish et al., 2002; Steinhardt, 2018).
4. **Data/experiment**: collect, experiment, or simulate as designed; keep raw data read-only and record exclusions and outlier handling (Sandve et al., 2013; Kass et al., 2016).
5. **Analysis**: run confirmatory analyses as planned and label unplanned analyses as exploratory; report effect sizes and uncertainty (Simmons et al., 2011; Nosek et al., 2018; Kass et al., 2016).
6. **Writing**: fix a one-sentence claim and storyline first; write the introduction and conclusion, then the methods; each section carries its rhetorical function (Mensh & Kording, 2017; Peyton Jones, 2016; Glasman-Deal, 2010).
7. **Presentation**: open with the 30-second five-slot pitch; one point per page, and figures must be readable without the main text (Bourne, 2007; Rougier et al., 2014).
8. **Review/publication**: respond point by point (thank—restate—what changed—where marked); remember that peer review has systematic biases (Noble, 2017; Lee et al., 2013; Bourne & Korngreen, 2006).
9. **Reproduction/archiving**: manage data and metadata according to FAIR; release code, environment, seeds, and reproduction instructions (Wilkinson et al., 2016; Goodman et al., 2014; Pineau et al., 2021).

## Common data

| Data type | Sources/examples | Typical uses | Main limitations |
|---|---|---|---|
| Literature/databases | Journal articles, reviews, preprints, citation and metadata databases | Finding gaps, concept matrix, secondary analysis/meta-analysis | Publication bias, search omissions, distortion in secondary accounts; an abstract does not necessarily support a citation |
| Experimental observations | Lab/field experiments, instrument measurements, randomized controlled trials | Causal effects, mechanism tests, parameter estimation | Limited external validity, measurement error and demand characteristics; ethical and cost constraints |
| Questionnaires/interviews/focus groups | Scales, open-ended items, transcripts, field notes | Self-reported attitudes/behavior, meaning and process, construct measurement | Self-report and common-method bias, sample representativeness; interviews generalize poorly |
| Archival/administrative data | Government statistics, registries, medical records, firm/platform logs | Large-sample trends, policy evaluation, quasi-experiments | Changes in definitions, selective recording, missing or misreported data; access and privacy restrictions |
| Public/replication data | Open platforms, benchmark datasets, authors' replication packages | Benchmark comparison, replication, cross-study comparison | Versions and licenses, leakage and contamination, distribution shift; public does not mean usable |
| Simulation output | ABM, Monte Carlo, climate/transport/economic models | Mechanism exploration, scenario analysis, extreme cases | Sensitive to assumptions and parameters, hard to validate; simulation is not observational evidence |

## Common methods

| Method family | When to use | Representative practice | Limitations |
|---|---|---|---|
| Systematic/narrative review | Mapping consensus, disagreement, and gaps | Pose the question, search and inclusion criteria, concept matrix; a systematic review requires a reproducible search | Narrative reviews are prone to selection; systematic reviews are limited by primary-study quality and publication bias (Pautasso, 2013; Bem, 1995) |
| Experiment/quasi-experiment | When estimating a causal effect | Randomization, controls, blocking, replication; when randomization is impossible, use a quasi-experiment and list the sources of bias | Limited external validity; quasi-experiments rely on assumptions such as ignorability (Shadish et al., 2002; Montgomery, 2017) |
| Questionnaire/survey | Measuring attitudes, behavior, distributions, and associations | Sampling, scales, pilot survey, weighting; cross-sectional or longitudinal | Self-report and common-method bias, representativeness and response rate, weak causal inference |
| Qualitative interviews/grounded theory/comparative case study | Understanding meaning, process, and mechanism | Purposive sampling, in-depth interviews/observation, open coding → themes/theory; multi-case comparison | Small samples, difficult statistical generalization; coding is researcher-dependent and needs reliability and reflexivity (Lincoln & Guba, 1986) |
| Mixed methods | When one method cannot answer fully and complementary explanation is needed | Parallel/sequential designs, quantitative + qualitative triangulation, joint displays | High integration cost; two papers stapled together are not mixed methods (Edmondson & McManus, 2007) |
| Computation/simulation | When mechanisms cannot be tested directly, or when scenarios/scale must be extrapolated | ABM, system dynamics, Monte Carlo, calibration and sensitivity analysis | Sensitive to assumptions and parameters, hard to validate; simulation results are not empirical evidence |
| Meta-analysis | When multiple studies estimate the same effect | Effect-size coding, fixed/random effects, heterogeneity, publication-bias tests | Depends on inclusion criteria and primary-study quality; pooling is of limited meaning when heterogeneity is high |
| Benchmark comparison | Comparing methods/models on a common task | Fixed splits, strong baselines, ablations, multiple runs and significance tests | Benchmark saturation and overfitting, data leakage, unequal tuning budgets; a leaderboard gain is not a contribution (Pineau et al., 2021; Karpathy, 2019) |

## Data processing

- **Cleaning and coding**: define and record missing-data, outlier, and exclusion rules first; define the codebook before coding, have two coders check agreement on a sample, and document disagreements [Practitioner consensus].
- **Triangulation**: cross-validate across sources, methods, and researchers; when qualitative and quantitative conclusions conflict, report the conflict rather than smoothing it over (Lincoln & Guba, 1986) [Practitioner consensus].
- **Preregistration/analysis plan**: write hypotheses, primary outcomes, sample-size rationale, exclusion and stopping rules in advance; label unplanned analyses as exploratory (Nosek et al., 2018; Simmons et al., 2011).
- **Version control and replication package**: raw data are read-only and intermediate results are generated by scripts; archive code, environment, random seeds, parameters, and run instructions together (Sandve et al., 2013; Pineau et al., 2021; Perez-Riverol et al., 2016).
- **Data management plan (FAIR)**: decide naming, metadata, backups, archiving, access, and citation at project start (Wilkinson et al., 2016; Goodman et al., 2014).
- **Missing data and outliers**: report the proportion and the mechanism (MCAR/MAR/MNAR), run sensitivity analyses; do not silently delete or impute [Practitioner consensus].

## Evaluation metrics

| Metric | What it measures | Caveats |
|---|---|---|
| Construct validity | Whether the measurement really captures the construct under study | Define and operationalize the construct first to prevent concept stretching (Sartori, 1970); corroborate with multiple indicators and methods |
| Internal validity | Whether the causal inference holds within this study | Controls, randomization, measurement, and attrition; observational data depend on assumptions (Shadish et al., 2002) |
| External validity | Whether the result generalizes to other populations, settings, or times | It is an additional claim requiring additional evidence; often traded off against internal validity (Shadish et al., 2002) |
| Reliability | Consistency of repeated measurement/coding | Distinguish measurement reliability from coding reliability; report the method (inter-rater agreement, etc.) [Practitioner consensus] |
| Effect size and confidence intervals | How large the effect is and how uncertain the estimate is | More informative than a single p value; report uncertainty (Kass et al., 2016) |
| Statistical power/reproducibility | Whether the design can detect the target effect; whether others can rerun it | Sample size before data; preregistration; open code/data/environment (Kass et al., 2016; Nosek et al., 2018; Pineau et al., 2021) |
| Qualitative trustworthiness | Credibility, transferability, dependability, confirmability, and authenticity | Parallel to conventional criteria, not a relaxation of them; requires an evidence trail and reflexivity (Lincoln & Guba, 1986) |
| Citations/impact | Citations, downloads, policy/practice impact | Shaped by the Matthew effect, field, and time window; cannot substitute for quality judgment (Merton, 1968; Hicks et al., 2015; Wang et al., 2017) |

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| Build the system first and the research question will follow | The question is the entry point; design science research also has to state the problem class and evaluation criteria | (Booth et al., 2016; Hevner et al., 2004) |
| Qualitative research is not rigorous; it just tells stories | Qualitative research has its own rigor standards and evidence trail; trustworthiness is not the absence of standards | (Lincoln & Guba, 1986) |
| Mixed methods just means doing a bit of qualitative and a bit of quantitative | There must be an integration point and complementary questions, or it is just a platter | (Edmondson & McManus, 2007) [Experience] |
| Using the latest method is a contribution | The method is decided by the question; the contribution is what it answers beyond prior research | (Edmondson & McManus, 2007; Whetten, 1989) |
| Significant results/high metrics mean the research is good | Report uncertainty, separate confirmatory from exploratory work, and watch for metric bias | (Simmons et al., 2011; Kass et al., 2016; Hicks et al., 2015) |
| Preregistration limits exploration | Preregistration does not forbid exploration; it only keeps confirmatory and exploratory work on separate books | (Nosek et al., 2018) |
| Many citations/a high impact factor means high quality | Metrics are proxies, shaped by the Matthew effect and the time window | (Merton, 1968; Wang et al., 2017; Hicks et al., 2015) |
| Write the paper only after the workflow has run once | Writing is part of the design; fix the claim and evidence first and write while you work | (Zhang, 2014; Mensh & Kording, 2017) |

## Controversies and frontier

- **Are paradigms incommensurable?** Kuhn (1996) stresses the differences among communities; many methodologists hold that different orientations can be combined under pragmatism (mixed methods, design science). This skill treats “paradigm” as an analytical coordinate, not an impassable wall [Experience].
- **The boundaries of preregistration and open science**: it constrains researcher degrees of freedom (Simmons et al., 2011; Nosek et al., 2018), but exploratory research, big data, and engineering systems research often start with data in hand; how to register is still unsettled [Experience].
- **Mapping qualitative criteria onto conventional ones**: Lincoln & Guba (1986) propose credibility, transferability, dependability, confirmability, and authenticity; whether these should run fully parallel to validity/reliability is still debated [Experience].
- **Metrics and evaluation**: the Leiden Manifesto argues for multiple indicators and expert judgment (Hicks et al., 2015); citation metrics suffer from time-window and novelty bias (Wang et al., 2017); newer metrics such as altmetrics are still immature [Experience].
- **LLMs entering the workflow**: the boundaries of writing, coding, retrieval, and reproduction are shifting; boilerplate detection shows only abnormal word frequencies and cannot judge research quality (Kobak et al., 2025) [Preliminary evidence].

## Citation boundaries

- Booth et al. (2016): humanities, social sciences, and general research writing; the original Toulmin book is not in this table, and the text uses Booth's restatement; experimental-science practice needs methodological literature alongside.
- Kuhn (1996): “paradigm” is an analytical concept, not a precise operational definition; it cannot be used to prove that paradigms are incommensurable.
- Kaplan (1998): first published 1964, reprinted 1998; the “law of the instrument” is a metaphor, not an empirical finding.
- Shadish et al. (2002): the classic causal-design text for social science/program evaluation; does not cover qualitative designs; quasi-experiments require additional assumptions.
- Montgomery (2017): an engineering statistics textbook leaning toward factorial/response-surface designs; does not cover qualitative designs.
- Hevner et al. (2004): design science research in information systems; no system implementation should be automatically called a design science contribution; key points come from the abstract and general knowledge, full text not checked.
- Lincoln & Guba (1986): a program-evaluation journal article in the naturalistic/constructivist orientation; the four trustworthiness criteria are alternative standards, not a relaxation of evidence requirements; full text not checked.
- Edmondson & McManus (2007): a management field-research framework; full text not checked; the table lacks dedicated literature for critical/participatory approaches.
- Nosek et al. (2018): examples from psychology/social science; preregistration cannot replace good design.
- Sandve et al. (2013), Pineau et al. (2021): aimed at computing/machine learning; reproducibility checklists do not cover all experimental records.
- Wilkinson et al. (2016): FAIR is a set of data-management principles, not “data must be made public.”
- Hicks et al. (2015), Merton (1968), Wang et al. (2017): critique of metrics does not reject quantification; citation metrics serve only as an aid.
- Places marked [Experience] (mixed-methods integration, the description of critical/participatory research, coding-reliability practice, etc.) are general methodology knowledge, not empirical findings.
