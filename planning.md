# TakeMeter — Planning Document
## AI201 · Project 3

---

## Community

**Chosen community:** r/soccer

r/soccer is one of the largest sports communities on Reddit, with discourse spanning match reactions, tactical analysis, transfer news, and general fan opinions about players, clubs, and leagues. The community is text-heavy and discourse quality varies enormously — some posts make structured arguments backed by statistics or tactical observations, while others are pure emotional venting or bold unsupported claims. This variation makes it a strong fit for a classification task: the distinctions between discourse types are real, meaningful to regular participants, and observable in the text itself without requiring external context.

---

## Label Taxonomy

### Labels

**`analysis`**
A post that makes a structured argument supported by specific evidence — statistics, tactical observations, historical comparisons, or match data. The claim could be verified or challenged with facts. The post is reasoning toward a conclusion, not just asserting one.

Example 1: "City's high line has been exploited three times this season by balls played in behind — their defensive shape hasn't adjusted since Stones started dropping into midfield. They're going to struggle against any side with a quick striker."

Example 2: "Bellingham's progressive carries per 90 (8.3) put him in the top 2% of midfielders in Europe's top five leagues this season. That's not just hype — his underlying numbers back up the highlights."

---

**`hot_take`**
A bold, confident opinion stated without supporting evidence. The post asserts rather than argues — strong claim, little or no reasoning behind it. The framing is emphatic or provocative. A stat or fact may appear but functions as decoration rather than genuine reasoning.

Example 1: "Mbappe is overrated and always has been. One good World Cup and people act like he's the best player ever. He disappears in big Champions League games."

Example 2: "Arsenal will never win the league under Arteta. They don't have the mentality. You can see it every time the pressure is on."

---

**`reaction`**
An immediate emotional response to a specific recent event — a goal, result, red card, transfer announcement, or press conference moment. Little to no argument. The post is expressing a feeling in the moment, clearly anchored to something that just happened.

Example 1: "I CANNOT BELIEVE THAT RED CARD. Absolutely ruined the match. VAR is a complete joke."

Example 2: "That Vinicius goal just now was one of the best I've ever seen. No words."

---

### Label Distribution Target

| Label | Target count (of 200) |
|---|---|
| analysis | 70 (35%) |
| hot_take | 70 (35%) |
| reaction | 60 (30%) |

Reaction content is most abundant on Reddit, so I will deliberately under-sample it and over-sample analysis and hot_take posts to keep the distribution balanced.

---

## Hard Edge Cases

### Case 1: hot_take vs. analysis (stat-decorated opinion)

**Example:** *"Salah is no longer a top-5 player — his xG per 90 has dropped three seasons in a row."*

This looks like analysis because it cites a statistic, but the stat is cherry-picked and doesn't constitute a structured argument about overall player quality.

**Decision rule:** If the evidence provided would genuinely support the claim in isolation — a neutral reader could verify it and find it meaningful as reasoning — label it `analysis`. If the stat is selective, vague, or decorative (just enough to sound credible), label it `hot_take`. A single declining metric attached to a sweeping claim about a player = `hot_take`.

---

### Case 2: hot_take vs. reaction (general claim triggered by an event)

**Example:** *"That was the worst defending I've ever seen, this team is finished"* — posted during a match thread.

**Decision rule:** If the post is clearly anchored to a specific just-happened event and is primarily expressing a feeling about that moment, label it `reaction`. If the post makes a general claim about a team or player with no immediate event trigger, or if the general claim goes well beyond what the event would warrant, label it `hot_take`. The above example: anchored to a specific match moment, primarily emotional → `reaction`.

---

### Case 3: analysis vs. reaction (post-match tactical observation)

**Example:** *"Their pressing was completely ineffective today — they were giving Villa too much time on the ball in the final third."*

This is a tactical observation about a specific match. Is it `analysis` (structured argument) or `reaction` (event-anchored response)?

**Decision rule:** If the post provides a specific mechanism or explanation — not just "they played badly" but *why* — label it `analysis`. Pure event-anchored emotional responses go to `reaction` even if they mention something specific. The above example has a specific tactical claim with a causal explanation → `analysis`.

---

## Data Collection Plan

**Source:** r/soccer posts and comments collected manually from Reddit.

**Where to find each label:**
- `analysis` — top posts in r/soccer sorted by Top (past year), tactical threads, "why X will/won't win" posts, player comparison threads
- `hot_take` — "unpopular opinion" threads, flair-tagged opinion posts, comment sections on controversial transfer/selection news
- `reaction` — match threads (sorted by New during/after matches), transfer announcement threads, post-match discussion threads

**Collection method:** Manual copy-paste into a CSV spreadsheet. Collect raw text first (without labeling) to avoid anchoring bias, then annotate in a separate pass.

**Per-label collection target:** ~80 candidates per label (giving buffer to discard ambiguous cases and still hit 70 per label after annotation).

**If a label is underrepresented after 200 examples:** Return to Reddit and specifically seek out posts of that type. For `analysis`, search for tactical breakdown posts or look at communities like r/footballtactics and r/soccer combined. For `hot_take`, browse controversial comment sections.

**CSV columns:**
- `text` — the post or comment text
- `label` — one of: `analysis`, `hot_take`, `reaction`
- `notes` — any annotation difficulty or edge case reasoning (optional)

---

## Evaluation Metrics

**Primary metric: per-class F1 score**

Accuracy alone is insufficient for this task because even a balanced 3-class dataset can mask a model that's learned one class well and fails on the others. F1 is the harmonic mean of precision and recall per class — it penalizes both missing true examples and over-predicting a label.

**Secondary metrics:**
- Overall accuracy (for comparison with baseline and quick sanity check)
- Confusion matrix (to identify which specific label pairs are being confused and in which direction)
- Per-class precision and recall separately (to distinguish "conservative but correct" from "over-predicts but catches most")

**Why confusion matrix specifically:** The hot_take/analysis boundary is the hardest in this taxonomy. The confusion matrix will show whether errors are symmetric (model is genuinely confused) or directional (model systematically predicts one over the other), which tells me whether the problem is label definition, data distribution, or training signal.

---

## Definition of Success

A classifier is "good enough for deployment in a real community tool" if:

- Overall accuracy ≥ 0.72 on the held-out test set
- Per-class F1 ≥ 0.65 for all three labels (no label is completely missed)
- Fine-tuned model meaningfully outperforms the zero-shot baseline (Δ accuracy ≥ 0.08)

The hot_take/analysis boundary is expected to be the weakest. If the model achieves F1 ≥ 0.60 on both of those classes while hitting F1 ≥ 0.80 on reaction (the most structurally distinct), I would consider the task learned at a usable level.

If the fine-tuned model does not meaningfully beat the baseline, I will investigate: (1) label leakage, (2) class imbalance, (3) annotation inconsistency in the hard edge cases.

---

## AI Tool Plan

### Label stress-testing
Before annotating 200 examples, I will give Claude my label definitions and edge case descriptions and ask it to generate 10–15 posts that sit at the boundary between `hot_take` and `analysis`. If it produces posts I cannot classify cleanly with my decision rules, I will tighten the definitions before starting annotation. This is the most valuable pre-annotation design check.

### Annotation assistance
I will use an LLM (Groq llama-3.3-70b-versatile or Claude) to pre-label batches of raw collected posts using my label definitions. Workflow: collect ~240 raw posts → batch-submit with label definitions → review and correct every pre-assigned label before finalizing the CSV. I will track which examples were pre-labeled with an optional `prelabeled` column in my working spreadsheet (stripped before the final CSV). This will be disclosed in the AI usage section of the README.

### Failure analysis
After fine-tuning, I will paste my full list of misclassified test examples into Claude and ask it to identify any systematic patterns — common post length, sarcasm, specific label pair confusion, topic clustering. I will then verify each suggested pattern by re-reading the examples myself before including it in my evaluation report. Patterns I cannot independently verify will be noted as "suggested by AI, not confirmed."

---

## Hard Annotation Decisions (to be filled in during M3)

*Document at least 3 specific examples that were genuinely difficult to label and what you decided. Fill this section in as you annotate.*

1. [Example text] → Decided: [label] — [reasoning]
2. [Example text] → Decided: [label] — [reasoning]
3. [Example text] → Decided: [label] — [reasoning]

---

## Stretch Features (update before starting any)

*None planned at project start. Will update if time permits after M6.*
