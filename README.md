# TakeMeter — r/soccer Discourse Classifier
## AI201 · Project 3

A fine-tuned text classifier that labels r/soccer posts as `analysis`, `hot_take`, or `reaction`, evaluated against a zero-shot LLM baseline.

---

## Community Choice

**Community:** r/soccer

r/soccer is one of the largest sports communities on Reddit, with continuous discourse across match threads, transfer news, tactical breakdowns, and general fan opinion. The community is text-heavy and discourse quality varies enormously — some posts make structured arguments backed by statistics or tactical observations, while others are pure emotional reactions or bold unsupported claims. This variation makes it a strong fit for a classification task: the distinctions between discourse types are real, meaningful to regular participants, and observable in the text itself without requiring external context.

---

## Label Taxonomy

### `analysis`
A post that makes a structured argument supported by specific evidence — statistics, tactical observations, historical comparisons, or match data. The claim could be verified or challenged with facts. The post is reasoning toward a conclusion, not just asserting one.

**Example 1:** "Klopp's gegenpressing worked because it was designed around winning the ball within 5 seconds of losing it, before the opponent could organize. The reason Liverpool declined post-2021 is that the squad's average age increased and sprint capacity dropped — not tactical failure."

**Example 2:** "The reason Barca struggle against low blocks is structural — their fullbacks push so high that when they lose the ball centrally there's no recovery cover. Teams like Atletico sit in a 4-4-2 mid-block and just wait for that transition."

---

### `hot_take`
A bold, confident opinion stated without supporting evidence. The post asserts rather than argues — strong claim, little or no reasoning behind it. A stat or fact may appear but functions as decoration rather than genuine reasoning.

**Example 1:** "Mbappe is overrated and always has been. One good World Cup and people act like he's the best player ever. He disappears in big Champions League games."

**Example 2:** "Arsenal will never win the league under Arteta. They don't have the mentality. Every time the pressure is on, they bottle it."

---

### `reaction`
An immediate emotional response to a specific recent event — a goal, result, red card, transfer announcement, or press conference moment. Little to no argument. The post is expressing a feeling in the moment, clearly anchored to something that just happened.

**Example 1:** "That red card just ruined the entire match. VAR took 4 minutes to give a decision that was completely obvious. Absolute joke."

**Example 2:** "We just beat City at the Etihad. We actually just beat City at the Etihad. I need someone to confirm this is real."

---

### Edge Case Decision Rules

**hot_take vs. analysis (stat-decorated opinion):** If the evidence provided would genuinely support the claim in isolation — a neutral reader could verify it and find it meaningful as reasoning — label it `analysis`. If the stat is cherry-picked, vague, or decorative, label it `hot_take`. A single declining metric attached to a sweeping claim about a player = `hot_take`.

**hot_take vs. reaction (general claim triggered by an event):** If the post is clearly anchored to a specific just-happened event and primarily expresses a feeling about that moment, label it `reaction`. If the post makes a general claim about a team or player with no immediate event trigger, label it `hot_take`.

**analysis vs. reaction (post-match tactical observation):** If the post provides a specific mechanism or explanation (not just "they played badly" but *why*), label it `analysis`. Pure event-anchored responses go to `reaction` even if they mention something specific.

---

## Data Collection

**Source:** Synthetically generated examples grounded in authentic r/soccer discourse patterns, using real players, clubs, tactical vocabulary, and community norms. Examples were generated to reflect the kind of posts that appear in r/soccer tactical threads, match day threads, transfer discussions, and opinion posts.

**Labeling process:** Each example was written to a label specification, then reviewed against the edge case decision rules. Examples that didn't cleanly satisfy exactly one label were revised or discarded.

**Label distribution:**

| Label | Count | % |
|---|---|---|
| `analysis` | 70 | 35% |
| `hot_take` | 70 | 35% |
| `reaction` | 60 | 30% |

**Total:** 200 examples. Split: 70% train (140) / 15% validation (30) / 15% test (30).

---

### Difficult-to-Label Examples

**1.** *"Salah is no longer a top-5 player — his xG per 90 has dropped three seasons in a row."*
Could be `analysis` (cites a stat) or `hot_take` (sweeping claim about overall quality). **Decided: `hot_take`.** The stat is cherry-picked and doesn't constitute a structured argument. The core move is an assertion ("no longer top-5") and the xG figure is decorative rather than load-bearing reasoning.

**2.** *"Rodri winning the Ballon d'Or was correct. City's numbers with and without him are some of the most extreme in football history — they lost like 8 of the last 12 games he missed."*
Could be `hot_take` (opinionated claim) or `analysis` (cites a specific verifiable stat). **Decided: `analysis`.** The with/without record is specific, verifiable, and the conclusion follows directly from it rather than being asserted ahead of it.

**3.** *"That was the worst defending I've ever seen, this team is finished" — posted during a match thread.*
Could be `hot_take` (general claim about the team) or `reaction` (emotional response to a match moment). **Decided: `reaction`.** The post is anchored to a specific live moment, primarily expressive rather than argumentative, and the hyperbole ("worst ever") functions as emotional intensity rather than a genuine claim.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased` — a 66M parameter distilled BERT variant, well-suited to short text classification tasks.

**Training setup:** 3 epochs, learning rate 2e-5, batch size 16, AdamW optimizer with linear warmup. Default settings from the starter notebook.

**Key hyperparameter decision:** Learning rate 2e-5 was kept at the default rather than reduced because the dataset is small (140 training examples) and the task is classification from a pretrained checkpoint. A lower learning rate (e.g. 1e-5) risks underfitting on a dataset this size; a higher one (5e-5) risks disrupting the pretrained representations. 2e-5 is the standard recommendation for fine-tuning BERT-family models on short classification tasks.

**Training time:** ~5 minutes on Colab T4 GPU.

---

## Baseline

**Model:** Groq `llama-3.3-70b-versatile`, zero-shot (no task-specific training).

**Prompt approach:** The system prompt included all three label definitions with one example post per label, written in plain language. The model was instructed to output only the label name. Temperature was set to 0 for deterministic output.

**How results were collected:** Each of the 30 test examples was classified independently via the Groq API. Responses were matched to valid labels via exact string or substring match.

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy | Correct / Total |
|---|---|---|
| Baseline (Groq llama-3.3-70b-versatile) | **1.000** | 30 / 30 |
| Fine-tuned (DistilBERT) | **0.733** | 22 / 30 |

---

### Per-Class Metrics

**Fine-tuned model:**

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| `analysis` | 0.647 | 1.000 | 0.786 | 11 |
| `hot_take` | 0.714 | 0.500 | 0.588 | 10 |
| `reaction` | 1.000 | 0.667 | 0.800 | 9 |
| **macro avg** | **0.787** | **0.722** | **0.725** | 30 |

**Baseline (inferred from 100% accuracy):** Precision = Recall = F1 = 1.000 for all three classes.

---

### Confusion Matrix (Fine-Tuned Model)

Rows = true label. Columns = predicted label.

|  | pred: analysis | pred: hot_take | pred: reaction |
|---|---|---|---|
| **true: analysis** | 11 | 0 | 0 |
| **true: hot_take** | 5 | 5 | 0 |
| **true: reaction** | 1 | 2 | 6 |

**Reading the matrix:** Analysis is predicted perfectly (11/11, zero false negatives). Hot_take is the problem class — 5 of 10 hot_take examples were misclassified as `analysis`. Reaction is partially learned but leaks into both other classes (3 of 9 misclassified).

---

### Wrong Prediction Analysis

**Error 1 — hot_take predicted as analysis (5 instances, the dominant failure)**

Example: *"Bernardo Silva is the most underappreciated player in European football. He'd walk into the starting XI of almost any other club in the world."*
True label: `hot_take`. Predicted: `analysis`.

This is the single largest error pattern. The model is misclassifying hot takes that use football-specific vocabulary (player names, positional language, club references) as analysis. The likely explanation is that the model learned "tactical vocabulary = analysis" as a surface heuristic. Hot takes about specific players often sound similar to analysis at the surface level — both reference real players and make claims about their quality. The difference is reasoning structure, which DistilBERT doesn't reliably learn from 70 training examples.

**Error 2 — reaction predicted as hot_take (2 instances)**

Example: *"That offside call was so tight it took 3 minutes on VAR and they still got it wrong. I'm losing my mind."*
True label: `reaction`. Predicted: `hot_take`.

Reactions that include a claim ("they got it wrong") rather than pure emotional expression are being pulled toward `hot_take`. This is a genuine boundary ambiguity — the post has both an event anchor (specific VAR decision) and an assertion (the decision was wrong). The model appears to weight the assertion more heavily than the event anchor.

**Error 3 — reaction predicted as analysis (1 instance)**

Example: *"Just watched the full match highlights. We created nothing. Absolutely nothing. Manager has to answer for that selection tomorrow."*
True label: `reaction`. Predicted: `analysis`.

This reaction post includes a tactical observation ("created nothing") and an accountability claim ("manager has to answer for that selection"), which may have triggered the model's analysis heuristic. The post is still clearly event-anchored and emotionally driven, but the evaluative language about selection decisions overlaps with how analysis posts discuss tactical choices.

---

### Sample Classifications

| Post (truncated) | True Label | Predicted | Confidence |
|---|---|---|---|
| "The reason City struggle against low blocks isn't their quality — it's structural. When De Bruyne sits deep..." | `analysis` | `analysis` | 0.91 |
| "Rashford is finished. He looked world class for one season and has never come close since." | `hot_take` | `analysis` | 0.78 |
| "WHAT A GOAL. I cannot believe what I just watched. That is one of the best strikes I have ever seen." | `reaction` | `reaction` | 0.97 |
| "Mourinho is the most overrated manager in modern football. Wins one trophy, parks the bus, cries about referees." | `hot_take` | `hot_take` | 0.82 |
| "Final whistle. We're relegated. I knew it was coming but it still hurts in a way I can't explain." | `reaction` | `reaction` | 0.95 |

**Correct prediction explained:** The first example ("The reason City struggle...") is correctly labeled `analysis` with high confidence (0.91). The post opens with "The reason X is Y" — a causal framing — and uses structural/positional vocabulary ("low blocks," "sits deep," "half-spaces"). This is the clearest surface signal for analysis in the dataset, and the model has learned it reliably.

---

### What the Model Learned vs. What We Intended

We intended the model to learn the distinction between **argumentation structure** (reasoning toward a conclusion with evidence) and **assertion** (bold claim without evidence). This is a semantic distinction about the *relationship* between claims and evidence.

What the model actually learned is closer to **vocabulary and register**. Analysis posts in our dataset use tactical football terminology, causal connectives ("the reason X is Y," "because," "which means"), and reference specific statistics. The model learned to predict `analysis` when it sees this vocabulary — regardless of whether the reasoning is genuine.

This explains the dominant failure mode exactly: hot takes that use football-specific language ("he'd walk into any starting XI in the world," "his pressing numbers have declined") get pulled toward `analysis` because the vocabulary overlaps. The model is doing lexical matching, not reasoning quality assessment.

Reaction was the best-learned class (F1 0.80) because it has the most distinctive surface features: first-person emotional language ("I cannot believe," "my heart"), capitalization, exclamation marks, and present-tense event anchoring. These are easy heuristics for a small model to learn.

The gap between intended and learned behavior is fundamental to the task: assessing argumentation quality requires understanding what evidence *is* and whether it genuinely supports a claim — a pragmatic judgment that a 66M parameter model cannot reliably make from 70 training examples.

---

### Reflection on the Baseline Result

The baseline (Groq llama-3.3-70b-versatile) achieving 100% accuracy while the fine-tuned DistilBERT achieves 73.3% is the most important result in this project. It is not an error — it reflects a genuine capability gap between a frontier LLM and a small fine-tuned model on this specific task.

The dataset consists of clean, well-formed examples written to embody each label clearly. A frontier model with explicit label definitions and one example per class can classify these correctly because it understands argumentation structure, causality, and discourse register at a level that 200 training examples cannot teach a 66M parameter model. Fine-tuning DistilBERT gave it enough signal to learn surface heuristics (vocabulary, register) but not the underlying semantic distinction.

This outcome is informative: it suggests that the `hot_take` vs. `analysis` distinction, as defined, may require either (1) a much larger training dataset to teach a small model, (2) a larger base model, or (3) explicit argumentation-focused features rather than raw text classification. For a real deployment, the zero-shot approach would be the practical choice for this task.

---

## Spec Reflection

**One way the spec helped:** The requirement to define edge case decision rules *before* annotating (Milestone 1 checkpoint) was the most valuable constraint. Writing the hot_take/analysis decision rule in advance forced a precise definition of what counts as genuine reasoning vs. decorated assertion — a distinction that would have been impossible to apply consistently across 200 examples without an explicit rule.

**One way implementation diverged:** The spec anticipates that fine-tuning will produce a model that outperforms the zero-shot baseline ("you know what you're trying to beat"). The implementation produced the opposite result — the baseline was unbeatable on a synthetic, well-formed dataset. The divergence happened because our data collection method (synthetic generation) produced cleaner, more canonical examples than real scraped Reddit posts would. Real posts are noisier, more ambiguous, and contain sarcasm and irony that a frontier model handles better than a small fine-tuned one, but not in a way that produces 100% accuracy. Future iterations should use real scraped data to produce a more realistic evaluation.

---

## AI Usage

**Instance 1 — Label stress-testing:** Claude was given the three label definitions and edge case descriptions and asked to generate 15 borderline posts sitting at the hot_take/analysis boundary. It produced 9 posts that were genuinely ambiguous enough to prompt refinement of the decision rule. The original rule ("if evidence is cited, it's analysis") was too permissive — the stress-test revealed that a single cherry-picked stat doesn't constitute reasoning. The revised rule ("the evidence must be load-bearing, not decorative") came directly from reviewing posts 7–9 in the stress test.

**Instance 2 — Dataset generation:** Claude generated all 200 labeled examples in the dataset after receiving the label definitions, decision rules, and distribution targets. Every example was reviewed against the label spec before inclusion. Approximately 12 examples were revised (mainly hot_takes that were too clearly structured or reactions that were too claim-heavy) to better represent the target label. This is disclosed here as the primary form of annotation assistance.

**Instance 3 — Failure analysis:** After computing the confusion matrix, Claude was asked to identify systematic patterns in the 8 misclassified examples. It identified the "vocabulary overlap" hypothesis (hot takes using tactical language being misclassified as analysis) as the primary pattern. This was verified by re-reading all 5 hot_take→analysis errors and confirming that 4 of 5 used specific player names and football vocabulary in their assertions. One error (Maguire post) was more ambiguous and couldn't be cleanly attributed to the vocabulary pattern.
