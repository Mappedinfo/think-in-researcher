# Research design: Turning a question into a study that can be done and trusted

Answers questions such as “How do I turn this idea into a testable hypothesis?”, “Should I set up a control group, and should I run ablations?”, “How large a sample is enough?”, “Can this design support a causal conclusion?”, “Should I preregister?”, and “What do I do first?”. Read it when designing experiments, writing a proposal or a methods section, or judging whether someone else's design can support its conclusions. How to formulate the research question is in `research-framing.md`; the engineering execution of experiments is in `experiment-practice.md`.

## Core claims

1. **The starting point of a design is a falsifiable hypothesis, not a set of methods: first write down “if I am right, what will I see; if I am wrong, what will I see.”**
   Booth et al. (2016) narrow research from a “problem” to an answerable research question, and hold that an argument consists of claim, reason, evidence, and qualifier; design is turning this argument chain into observable comparisons. Botham et al. (2017) require goals, hypotheses, experimental path, and evaluation criteria to align with each other: **the cell you cannot fill in is where the design has not closed.** (Practitioner consensus; Botham et al. is aimed at grant applications)

2. **Variables and metrics must be defined before looking at the data: what effect is to be estimated, and where variation comes from.** Kass et al. (2016) put “state the effect to be estimated and the sources of variation” first among statistical practices; Montgomery (2017) uses response variables, factors, blocking, and replication to describe what an experiment can estimate. **A concept that cannot be landed on a measurable, repeatable metric has not yet entered the design.** (Practitioner consensus)

3. **Without a comparison group there is no “because”: every causal claim must be able to answer “compared with what.”** Shadish et al. (2002) place the core of causal inference in counterfactual comparison, temporal structure, and the ignorability assumption; Montgomery (2017)'s control, replication, randomization, and blocking are the means by which a comparison becomes interpretable. **“We used a new method and it worked better” without a concurrent control is description, not causation.** (Practitioner consensus)

4. **Randomize if you can; if you cannot, lay out selection, maturation, history, regression, and other sources of bias one by one instead of calling it an experiment.** Shadish et al. (2002) distinguish randomized experiments from quasi-experiments: when random assignment is impossible, systematically consider selection bias, maturation, history, regression to the mean, and other alternative explanations. **A quasi-experiment is not “a slightly worse experiment” but a causal design that requires extra assumptions and extra argument.** (Practitioner consensus)

5. **Sample size is not “as many as we can manage”: first set the effect to detect and the acceptable error rates, then set n; the statistical plan comes before the data.** Kass et al. (2016) require justifying sample size alongside randomization and reporting uncertainty rather than only p values; Simmons et al. (2011) demonstrate that researcher degrees of freedom (when to stop collecting data, whom to exclude, which variables to control, which dependent variables to report) are enough to make any result significant. **Sample size, exclusion criteria, primary metrics, and analysis models are all part of the design, not options to choose after seeing results.** (Empirical demonstration + practitioner consensus)

6. **Researcher degrees of freedom are the main entry point for self-deception: at every fork, either fix the choice in advance or report it honestly.** Simmons et al. (2011)'s conclusion is that transparent reporting of all decisions and a pre-specified analysis plan are the minimum requirements for avoiding self-deception; Kass et al. (2016) require distinguishing confirmatory from exploratory analysis. **Post hoc analysis is not wrong; presenting a post hoc analysis as an a priori hypothesis is.** (Empirical demonstration + practitioner consensus)

7. **Preregistration does not forbid exploration; it keeps separate books for “confirmation” and “exploration.”** Nosek et al. (2018) explain that preregistration fixes hypotheses, analysis plan, and decision rules before the study and makes them public, so that confirmatory and exploratory research can be distinguished; exploration is still allowed, it just has to be clearly labeled as exploration. Boundary: preregistration cannot replace good design—if the design has a fatal flaw, registering it will not save it. (Methodological consensus)

8. **Internal validity comes before external validity: first show that it is true “in this sample, under these conditions”; generalization is a separate claim that needs its own evidence.** Shadish et al. (2002) set the goal of causal inference as “generalizable causal inference,” while stressing that internal validity and external validity are two separate questions. **An effect that holds in a single sample and a single setting needs additional evidence to be extended to other populations or environments; it cannot be assumed.** (Practitioner consensus)

9. **Do a minimal validation first: with the least data and the simplest pipeline, reduce the biggest uncertainty as fast as possible.** Steinhardt (2018) suggests ordering tasks by “how fast they reduce uncertainty per unit time,” prioritizing experiments that can falsify the current hypothesis; Karpathy (2019) also argues for getting fitting to work on a small dataset first, confirming the pipeline is correct, and only then adding complexity. **The cheapest design is not the smallest complete experiment but the one that can first show “this path is a dead end.”** (Experience-based)

## How to use it when giving advice

**Turn an idea into a one-page design table**
- Write five rows: question / hypothesis / comparison (control or ablation) / variables and metrics / analysis plan; every row must be fillable (Booth et al., 2016; Botham et al., 2017) [Experience].
- Write hypotheses as falsifiable sentences: what difference is predicted, on which metric it appears, and what result would refute it [Experience].
- Use the “so what” test for the value of the question (Booth et al., 2016), then use one sentence—“if this holds, how would the field be different?”—to test the contribution [Experience].
- List the main threats and alternative explanations, each with a design countermeasure, rather than a post hoc excuse (Shadish et al., 2002).

**Controls, randomization, and ablation**
- Give every causal claim a comparison: a no-treatment control, a strong baseline, or an ablation that removes a key component (Shadish et al., 2002; Montgomery, 2017).
- Randomize if you can; randomization, blocking, replication, and factorial design determine which effects and what precision you can estimate (Montgomery, 2017).
- An ablation changes one factor at a time, so that it corresponds to some mechanism in the hypothesis; do not call “running a few more models” an ablation (Montgomery, 2017) [Experience].
- When you cannot randomize (observational data, quasi-experiments), write out selection, maturation, history, regression, and other biases and the countermeasures, one by one (Shadish et al., 2002).

**Setting sample size and the analysis plan**
- First write the effect size to detect, the sources of variation, and the acceptable false-positive/false-negative rates, then set n; you cannot “collect first and see if it is enough” (Kass et al., 2016) [Experience].
- Pre-write the analysis plan: primary metrics, exclusion criteria, subgroups, stopping rules, statistical models; any analysis not in the plan is labeled exploratory in the text (Simmons et al., 2011; Kass et al., 2016).
- Report effect sizes and uncertainty (intervals), not only p values (Kass et al., 2016).
- When the sample is too small, write the conclusion as “preliminary” and report intervals, rather than amplifying the interpretation [Experience].

**Preregistering**
- Write down: hypotheses, sample-size rationale, primary and secondary metrics, analysis models, exclusion rules, decision rules; make them public with a timestamp (Nosek et al., 2018).
- Label exploratory findings as “exploratory” honestly; do not write them up as preregistered hypotheses (Nosek et al., 2018).
- Before preregistering, have colleagues try to poke holes in the design; preregistration does not replace good design (Nosek et al., 2018) [Experience].

**Do a minimal validation first**
- Order by “uncertainty reduced per unit time”: do first the cheapest experiment that can falsify the hypothesis (Steinhardt, 2018).
- Run a small sample and the simplest pipeline first: confirm the signal exists, the pipeline runs, and the evaluation metric is right, then scale to the full set (Steinhardt, 2018; Karpathy, 2019).
- If the minimal validation fails, change the hypothesis or change the design—this is the cheapest moment in the design [Experience].

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| Run the experiment first, then look at the data and state a hypothesis | Hypothesis, metrics, and analysis plan should precede the data; post hoc explanations should be labeled exploratory | (Nosek et al., 2018; Simmons et al., 2011) |
| The result is significant, so the effect exists | Without controlling researcher degrees of freedom, “significant” can be the product of arbitrary choices | (Simmons et al., 2011; Kass et al., 2016) |
| Once you have a control group, you are all set | Still check randomization, measurement, sample attrition, and external validity | (Shadish et al., 2002; Montgomery, 2017) |
| The more samples the better; collect as many as you can | Sample size must be aimed at the effect to detect and the sources of variation, and set before the data | (Kass et al., 2016) |
| A p value below 0.05 means the finding is reliable | Report effect sizes and uncertainty; distinguish confirmation from exploration | (Kass et al., 2016) |
| This result generalizes to every setting | External validity is an additional claim that needs additional evidence | (Shadish et al., 2002) |
| An ablation is just running a few more models | An ablation must correspond to a mechanism, changing one factor at a time | (Montgomery, 2017) [Experience] |
| Preregistration restricts exploration | Preregistration does not forbid exploration; it only requires labeling exploration as exploration | (Nosek et al., 2018) |
| Observational data can also support causal claims directly | That needs assumptions such as randomization or ignorability; otherwise alternative explanations must be argued away | (Shadish et al., 2002) |
| A small sample can also show a large effect | Small-sample estimates are unstable; report intervals and uncertainty honestly | (Kass et al., 2016) |
| A design can be changed as you go | It can, but record what changed and why; not recording it is a degree of freedom | (Simmons et al., 2011) |

## Controversies and frontier

- **Internal validity vs. external validity**: randomized experiments have high internal validity but a restricted setting; field/quasi-experiments are closer to reality but have more alternative explanations (Shadish et al., 2002). This is a trade-off, not a ranking; choose according to the question you want to answer, and say in the paper which one you sacrificed.
- **The scope of preregistration**: Nosek et al. (2018) argue for separating confirmatory from exploratory research; but in exploratory research, big-data mining, and engineering systems research, “data first, hypothesis later” is the norm, and how to register is still contested (preliminary); this skill's position is to at least label exploration [Experience].
- **The standing of significance testing**: Kass et al. (2016) argue for reporting uncertainty rather than only p values; whether to abandon significance testing altogether is still disputed in the field [Experience]. Nor go to the other extreme: intervals and effect sizes are not a panacea.
- **Can “preregistration + large samples” save observational research**: preregistration constrains degrees of freedom but cannot control confounding and measurement bias (Shadish et al., 2002; Nosek et al., 2018). Causal identification still depends on design assumptions.
- **Do machine learning benchmarks count as experimental design**: when methods are compared on a fixed public benchmark, randomization and sampling are often uncontrolled, and researcher degrees of freedom move to the tuning budget; this is a new methodological discussion (preliminary), which this skill does not expand [Experience].

## Citation boundaries

- Shadish et al. (2002): a classic textbook in the social-science and program-evaluation tradition; it speaks at the level of design, not as an operations manual for any one discipline.
- Montgomery (2017): an engineering statistics textbook, leaning toward factorial design and response surfaces; does not cover qualitative design.
- Kass et al. (2016): experience-based advice in the Ten Simple Rules series, not a statistics textbook.
- Nosek et al. (2018): uses psychology/social science as examples; preregistration cannot replace good design.
- Simmons et al. (2011): demonstrations and simulations based on experimental psychology; the size of the bias varies by field.
- Botham et al. (2017): aimed at US biomedical career development (K-series) grant applications; the framework transfers, but rules follow the funder.
- Booth et al. (2016): aimed at humanities, social science, and general research writing; concrete operations in experimental science need accompanying methodology literature.
- Steinhardt (2018): the author's own experience framework (year registered as 2018), not an empirical study.
- Places marked [Experience] (operational details such as the “five-cell design table” and “set the effect before setting n”) are practitioner consensus and should not be written as “research shows.”
