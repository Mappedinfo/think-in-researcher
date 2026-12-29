# Figures and talks: Let readers see results in the shortest time, and let the audience take away one sentence

Answers questions such as “How should I draw this figure?”, “Which chart type should I use?”, “How should I lay out a table?”, “How do I give a group meeting, thesis defense, or academic talk?”, and “How do I design a poster?”.
Read it when making figures, slides, or posters. Organizing the text of a paper is in `paper-writing.md`; language style is in `plain-language.md`.

## Core claims

1. **Figures and tables are not decoration; they are what readers look at first and most often on their own, and they must be readable without the main text.** Rougier et al. (2014)'s starting point: a figure exists so the reader can see the data in the shortest time. Operationalized: every axis has a label and unit, every series can be matched to a name, and the first sentence of the caption is the figure's conclusion—understandable without the main text. Alley (2018) makes the division of labor between text and figure clear: the text says “what to see,” the figure gives the evidence. (Evidence strength: practitioner consensus shared by the Ten Simple Rules series and writing textbooks.)

2. **The criterion for a good figure is the data-ink ratio: every drop of ink presents data, not decoration.** Tufte (2001) argues for using fewer decorative grids, shadows, and 3D effects, so that ink serves the data; small multiples, scatter plots, and direct labeling reveal structure better than fancy charts. Rougier et al. (2014) likewise require removing decoration that carries no information and keeping font size and color readable. Test: delete an element; if no information is lost, delete it. Boundary: Tufte's extreme stance on minimal axes is contested; the starting point is “clean,” not “nothing at all.”

3. **Ask first “what relationship should the reader see,” then choose the chart type: distribution → points/box plots, relationship → scatter, trend → line, comparison → position.** Rougier et al. (2014) give exactly this mapping. Weissgerber et al. (2015) add the key point: bar charts of means with error bars alone hide the data distribution and outliers, and **small samples should show the individual data points directly** (scatter, box, violin, or dot plot), with the sample size and statistical method stated. So the mean bar chart is not the default; it is the option for “large samples where only the summary matters.”

4. **Design readability for the worst reading conditions: shrinking, grayscale printing, color-blind readers, the last row of the hall.** Rougier et al. (2014) require font size and color to be readable; use color with color-blindness in mind, do not rely on red–green alone, and encode key distinctions with shape or line style as well [Experience]. Slides especially must guard against “clear on the author's screen, invisible in the hall”: set font size by projection distance; the amount of information on a page is inversely proportional to the font size [Experience]. Alley (2018) reminds us that figures and tables must avoid ambiguity—miss a legend, tick, or unit, and the figure may be misread.

5. **One slide, one point; the audience takes away one sentence; a talk is not reading the paper aloud.** Bourne (2007)'s ten rules revolve around this: control pace and time, one point per slide, use figures not words, rehearse in advance and prepare to be questioned. Mensh & Kording (2017)'s “one paper, one thing” applies the same way: one talk, one thing. Test: after the talk, ask the audience “what do you remember?” If each person remembers something different, you did not give them that one sentence [Experience].

6. **The order of a talk follows “why the audience should care”: give the question and conclusion first, then the evidence—not the research timeline.** The researcher's default order is “what I did → how I did it → results,” but the audience's attention is at the beginning. State what the question is and what we found first, then expand the method (Peyton Jones, 2016); his three sentences are “problem–insight–result.” Run the talk through the 30-second five slots—background, input, method, output, evaluation; whichever slot you cannot state clearly is where the talk will stall [Experience]. Schimel (2012)'s “problem–result–significance” storyline applies to the script as well.

7. **A poster is “a research abstract readable in 30 seconds”: one core message, a clear title and figure, white space.** Erren & Bourne (2007) require the layout “objective—methods—results—conclusion,” and white space is more persuasive than filling every inch. Corollary: a poster is not each section of the paper shrunk onto one page; a person standing one or two meters away sees the title and one main figure first, and those decide whether they stop. If the content does not fit, cut it; do not shrink the font [Experience].

8. **Order figures by the argument: first make a list of “what each figure should make the reader believe,” then draw.** Each main figure corresponds to one claim in the text; the text follows the order in which the figures appear, so the reader can match them up when turning to a figure (Rougier et al., 2014; Alley, 2018). Reviewers and readers often scan the figures and tables before reading the text; if the order is chaotic and captions are not self-contained, good writing still loses [Experience]. So while the figures are unsettled, do not finalize the results section.

## How to use it when giving advice

**Drawing figures: from claim to figure**
- Write one sentence: “what should this figure let the reader see,” then choose the chart type (Rougier et al., 2014). One figure carries one claim [Experience].
- Raw observations/small samples: plot the points directly (jittered scatter, box, violin, dot plot), not a bar chart of mean ± standard error alone; state n and the statistical method (Weissgerber et al., 2015).
- Remove decoration: delete grids, borders, 3D, shadows, and gradients item by item until deleting another would lose information (Tufte, 2001).
- Direct labeling: put names next to the curve or point; use legends that require back-and-forth lookup sparingly (Tufte, 2001).
- Compare multiple groups with small multiples, on the same scale and with the same palette (Tufte, 2001).
- Three checks: shrink to single-column width, convert to grayscale, squint from afar—can the information still be read? Do red–green pairs remain distinguishable under a color-blindness simulation? (Rougier et al., 2014)
- Caption in four points: what is drawn, how it was produced (n, meaning of error bars), the conclusion in one sentence, and the necessary statistics (Rougier et al., 2014; Weissgerber et al., 2015).
- Axes: bar charts start at zero; line charts do not use truncated axes to manufacture a trend [Experience]; error bars state whether they are standard deviation, standard error, or confidence interval [Experience].
- Reproducible: figures are generated by scripts from raw data; to change a figure, change only the code (Sandve et al., 2013).

**Tables**
- Figures show patterns; tables let people look up exact values; do not present the same data once as a figure and once as a table [Experience].
- Three-line tables, few vertical rules; column headings carry units; decimal places consistent, keeping only meaningful digits [Experience].
- The first sentence of the table title/note also states the conclusion, not “Table 1: Experimental data” (Alley, 2018).

**Slides: group meetings, thesis defenses, academic talks**
- One point per slide: the title states the conclusion (“Method B is 2× faster than the baseline on X”), not a label (“Results”) (Bourne, 2007; Mensh & Kording, 2017).
- Figures, not words: the script is in your mouth, not on the screen (Bourne, 2007).
- The first two slides cover the five slots: the problem, why it matters, what we did, what we found (Peyton Jones, 2016).
- Rehearse and time yourself; prepare 1-minute, 5-minute, and 15-minute versions; for each slide, think of one question you might be asked (Bourne, 2007).
- Backup slides: put method details and extra results at the end and turn to them if asked [Experience].
- Stumped: say you do not know, write it down and follow up after the talk; do not argue with the questioner [Experience].
- Group meeting vs thesis defense: a group meeting reports progress and aims for feedback; a defense presents completed work and aims to show that it holds [Experience].

**Posters**
- One core message; the title states the conclusion; one main figure; layout “objective—methods—results—conclusion” (Erren & Bourne, 2007).
- White space: if it does not fit, cut it; do not shrink the font (Erren & Bourne, 2007).
- Prepare 30-second and 2-minute spoken versions; a QR code to the full text is a supplement, not the main body [Experience].

**The storytelling order (opening to close)**
- Opening (1–2 slides): what the problem is, why it matters, what our conclusion is (Peyton Jones, 2016; Schimel, 2012).
- Background (1–2 slides): how far others have got, where the gap is; stop where it leads into your question (Glasman-Deal, 2010).
- Method (1–2 slides): explain the core insight with one figure; put details on backup slides (Peyton Jones, 2016).
- Results (the body): one claim per slide along the evidence chain, figure first and text after (Bourne, 2007; Mensh & Kording, 2017).
- Closing: significance, limitations, next steps; return to the opening question so the ends meet [Experience].

## Common misconceptions

| Common claim | How the field sees it | Basis |
|---|---|---|
| The fancier the figure, the more attention it draws | Every drop of ink should present data; deleting decoration loses no information | (Tufte, 2001; Rougier et al., 2014) |
| Mean bar chart + error bars is the standard way | With small samples it hides the distribution and outliers; show the individual data points | (Weissgerber et al., 2015) |
| Readers will figure the figure out on their own; no explanation needed | Figures must be readable without the main text, and the caption's first sentence is the conclusion | (Rougier et al., 2014; Alley, 2018) |
| A talk is reading each section of the paper aloud | A talk centers on the one message the audience takes away; figures, not words | (Bourne, 2007) |
| More text on the slide is safer | One point per slide; the script is in your mouth | (Bourne, 2007) |
| Telling it in the chronological order of the research is most natural | Give the question and conclusion first, then the evidence | (Peyton Jones, 2016) |
| A poster is the paper shrunk onto one page | A poster is a 30-second version: one core message, clear title and figure, white space | (Erren & Bourne, 2007) |
| Covering more shows more work | Cut details unrelated to the throughline; the audience takes away one message | (Peyton Jones, 2016; Bourne, 2007) |
| Red–green contrast is clearest | Red–green is unfriendly to color-blind readers; do not rely on color alone | (Rougier et al., 2014) |
| Unfinished work cannot go to a group meeting | The point of a group meeting is feedback; unfinished work is exactly when to ask about direction | [Experience] |
| A caption of “Figure 1: Experimental results” is enough | Captions must be self-contained: what is drawn, how it was produced, the conclusion | (Rougier et al., 2014) |

## Controversies and frontier

- **Is Tufte's minimalism too much?** (contested): Tufte (2001) argues for minimal axes and a high data-ink ratio; critics hold that over-minimalism sacrifices first-glance comprehensibility; modern practice leans toward “clean without sacrificing labels and axes” (Rougier et al., 2014).
- **Should mean bar charts be banned?** (contested): Weissgerber et al. (2015) argue for showing individual data points directly with small samples; with large samples or limited space, summary-statistic charts still have a place. The difference lies in the sample size and the question the reader needs to answer.
- **Should talks follow a template?** (practical dispute): Bourne (2007)'s rules of thumb fit most talks; when the audience is the same small circle (a group meeting), background can be skipped and the talk can go straight to results [Experience].
- **Reproducible figures and interactive figures** (frontier): reproducible figure pipelines (scripts/environment/data) are already customary in computing (Sandve et al., 2013), but unified journal and conference requirements have not yet formed [Experience]; interactive visualization is outside Rougier et al. (2014)'s scope.

## Citation boundaries

- Tufte (2001): a classic visual-design work; some extreme claims (such as minimal axes) are contested; does not cover interactive visualization.
- Rougier et al. (2014): experience-based Ten Simple Rules for scientific figures; does not cover interactive visualization.
- Weissgerber et al. (2015): a figure audit of biomedical journals, aimed at small-sample experiments; summary values still have a place for large samples.
- Erren & Bourne (2007): experience-based Ten Simple Rules; size rules differ by conference.
- Bourne (2007): experience-based Ten Simple Rules.
- Alley (2018): uses engineering and technical writing as examples; covers papers, reports, proposals, and other genres.
- Mensh & Kording (2017): paper-structure advice for experimental/computational science, not a slide standard.
- Peyton Jones (2016): a talk aimed at computer science papers.
- Schimel (2012): aimed at ecology/natural sciences; “story” does not mean fabricating narrative.
- Sandve et al. (2013): aimed at computational science, focused on technical practice; does not cover all experimental records.
