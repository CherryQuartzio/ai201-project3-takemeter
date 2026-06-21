# TakeMeter — r/notion Post Classifier

AI201 · Project 3

---

## Community

**r/notion** is the official Reddit community for the Notion productivity app (~700k members). Posts span how-to questions, user-built template showcases, and frustrations with product decisions. These distinctions matter to community members: the subreddit has a recurring "Weekly Help" megathread specifically to separate troubleshooting questions from general discussion, and moderators frequently redirect posts that belong in a different category. Classifying post type is therefore a real moderation-support task, not an artificial exercise.

---

## Labels

| Label | Definition |
|---|---|
| `question` | The post primarily seeks information or advice — including how-to help, use case evaluation, troubleshooting requests, or comparisons to other tools. |
| `showcase` | The post shares something the author built in Notion (a template, dashboard, page, or workflow), with the primary intent being to present it rather than to ask. |
| `complaint` | The post expresses dissatisfaction with a Notion feature, design decision, pricing, or missing functionality — the dominant tone is frustration or criticism directed at Notion as a product. |

**Why these distinctions matter:** Community members treat these three post types differently. Showcases get engagement ("can you share the template?"). Questions get answers. Complaints get sympathy or workarounds. Routing a complaint to the help thread, or a showcase to the complaint thread, breaks the community's social contract.

**Decision rules for ambiguous cases:**
- Showcase + feedback ask → `showcase` (sharing is the primary act)
- Complaint phrased as a question ("why did they remove this?") → `complaint` (apply the sentiment test, not the grammatical form)
- Bug report that asks for a fix → `question` (seeking help is the intent, even if frustration is present)

---

## Data Collection

**Source:** Public posts collected manually from r/notion via the Reddit web interface, sampling across Hot, New, and Top (past month) to capture variety in both topic and post quality.

**What was collected:** Post title + body text concatenated into a single `text` field. Posts with no body (image or link-only posts) use the title alone; these are flagged in the `notes` column.

**CSV columns:** `text`, `label`, `notes`

**Labeling process:** All 200 examples were labeled by the author using the definitions and decision rules above. An LLM was used to pre-label a subset of examples as a first pass; every LLM-assigned label was reviewed and overridden where the author disagreed. The `notes` column records hard cases and title-only posts.

**Label distribution:**

| Label | Count | % |
|---|---|---|
| `showcase` | 79 | 39.5% |
| `complaint` | 67 | 33.5% |
| `question` | 54 | 27.0% |
| **Total** | **200** | |

All labels fall within the required 20–70% range. `question` is the smallest class at 27%, which turned out to be meaningful — see the evaluation report.

---

## Hard Cases

**1. Bug report that sounds like a complaint**
> *"I just updated Notion today and now my JIRA connector to my work cloud based atlassian workspace doesn't work anymore... I deleted the connector and tried to re-add it but now I get an error message."*

Labeled `question`. The post describes something broken (complaint signal) but the entire intent is to find a fix. Decision rule applied: seeking help is the primary act.

**2. Complaint phrased as a question**
> *"Why Notion Calendar still doesn't support Natural Language in 2026? I'm relying solely on Notion Calendar since it came up. But the most frustrating issue I face is..."*

Labeled `complaint`. The grammatical form is a question but the dominant emotion is frustration at a missing feature with no ask for help. Sentiment test applied.

**3. Showcase with a feedback ask**
> *"Rate My Notion Setup! What's your opinion on my simple setup for tasks, planning, projects & habits."*

Labeled `showcase`. The post asks for ratings but the primary act is sharing a setup. The feedback ask is secondary; sharing is dominant.

---

## Fine-Tuning Pipeline

**Base model:** `distilbert-base-uncased` (HuggingFace)

**Training approach:** Fine-tuned with a sequence classification head using the HuggingFace `Trainer` API. Dataset split 70/15/15 (train/val/test), stratified by label. Text truncated to 256 tokens.

**Key hyperparameter decision — epochs:** Increased `num_train_epochs` from the notebook default of 3 to **5**. With only 140 training examples and a batch size of 16, 3 epochs yields roughly 27 gradient steps — insufficient for the classification head to converge. Increasing to 5 gives more passes through the data. `load_best_model_at_end=True` guards against overfitting by restoring the best validation checkpoint regardless of final epoch.

All other hyperparameters were kept at defaults: `learning_rate=2e-5`, `per_device_train_batch_size=16`, `weight_decay=0.01`, `warmup_steps=50`.

---

## Evaluation Report

### Model Comparison

| Model | Accuracy | Test Set |
|---|---|---|
| Zero-shot baseline (Groq `llama-3.3-70b-versatile`) | **0.967** | 30 examples |
| Fine-tuned `distilbert-base-uncased` | **0.600** | 30 examples |
| Delta | **−0.367** | |

Fine-tuning produced a significant regression of 36.7 percentage points.

### Per-Class Metrics

**Zero-shot baseline:**

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| `question` | 1.00 | 0.88 | 0.93 | 8 |
| `showcase` | 1.00 | 1.00 | 1.00 | 12 |
| `complaint` | 0.91 | 1.00 | 0.95 | 10 |
| **macro avg** | **0.97** | **0.96** | **0.96** | 30 |

**Fine-tuned DistilBERT** (derived from 12 wrong predictions against known class sizes):

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| `question` | 0.33 | 0.25 | 0.28 | 8 |
| `showcase` | 0.80 | 0.67 | 0.73 | 12 |
| `complaint` | 0.57 | 0.80 | 0.67 | 10 |
| **macro avg** | **0.57** | **0.57** | **0.56** | 30 |

The `question` class collapsed almost entirely — recall of 0.25 means the model correctly identified only 2 of 8 question posts.

### Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

### Wrong Predictions — 3 Cases Analyzed

**Case 1: Bug report labeled `question`, predicted `complaint` (confidence 0.67)**
> *"I just updated Notion today and now my JIRA connector to my work cloud based atlassian workspace doesn't work anymore. I only use it to see status on my ticket previews. I deleted the connector and tried to re-add it..."*

This is the clearest example of the dominant error pattern. The post describes something broken and asks for a fix. The author labeled it `question` because the intent is to find a solution. The model predicted `complaint` because the surface text — "doesn't work anymore," "I deleted the connector," "I get an error message" — reads as a litany of problems. The distinction the labels encode (intent, not sentiment) is invisible at the token level.

**Case 2: Showcase with problem-framing opener labeled `showcase`, predicted `question` (confidence 0.56)**
> *"Hi everyone, Like many of you, I love Notion's interface, but the thought of having all knowledge, documentation, and databases sitting entirely on cloud only always gave me a bit of anxiety. What if Notion goes down..."*

This post spends its first paragraph describing an anxiety about Notion's cloud dependency before revealing it's sharing a local backup solution. The model read the setup (anxiety, uncertainty) and classified it as a question. The structural pattern — problem description → solution share — is a common showcase format in r/notion, but it's indistinguishable from a question during the first half of the post. With a 256-token truncation limit and a small training set, the model never learned to weight the resolution.

**Case 3: Title-only post labeled `question`, predicted `showcase` (confidence 0.84)**
> *"is notion down today??"*

Eleven characters. No body text. The model makes a high-confidence wrong prediction on a post that provides almost no signal — and the signal it picks up (brevity, no punctuation, casual register) apparently matched the showcase pattern in training. This exposes a coverage gap: 29 of 200 examples in the dataset are title-only posts, and the model has not learned a reliable signal for them. The high confidence (0.84) despite minimal input is a calibration failure.

### Sample Classifications

Examples the fine-tuned model classified correctly:

> *"Been working on a Notion tracker that needed to automatically flag entries as overdue but only when the deadline has actually passed..."* → **showcase** ✓

> *"It's been driving me crazy for ages that the buttons in databases on private pages simply don't work..."* → **complaint** ✓

> *"I'm a heavy Notion user and kept running into the same friction: you set up a beautiful dashboard but these elements..."* → **showcase** ✓

---

## Reflection: What the Model Learned vs. What Was Intended

**What was intended:** The three labels were designed to separate post *intent* — seeking help, sharing work, expressing frustration — even when posts superficially describe similar content (all three can involve something going wrong with Notion).

**What the model actually learned:** A surface-level proxy. Posts that contain problem descriptions ("doesn't work," "broken," "frustrated," bug language) were mapped to `complaint`. Posts with richer, longer text and structural markers of explanation were mapped to `showcase`. The `question` label — the hardest, most pragmatically defined one — was nearly abandoned, with the model defaulting to `complaint` for any post describing a problem.

**Why the baseline demolished fine-tuning:** The zero-shot 70B model achieved 96.7% accuracy with no task-specific training. This reveals that the labels are not a fine-grained or community-specific distinction — a general-purpose language model already understands the semantic difference between seeking help, sharing work, and complaining. The distinction only required world knowledge and common sense, not community-specific pattern recognition. Fine-tuning DistilBERT on 140 examples taught it a weaker approximation of something the 70B model already knew perfectly well.

**The lesson:** Fine-tuning adds value when the task requires knowledge the base model lacks — specialized jargon, community-specific in-jokes, novel label definitions that don't map to existing concepts. This task had none of those properties. The labels were too semantically transparent. A more interesting label taxonomy for r/notion — one where fine-tuning could plausibly help — might classify by *tone* (earnest vs. ironic) or *specificity* (vague vs. concrete feature request), where a general LLM has less advantage.

---

## Spec Reflection

`planning.md` set two success bars: macro F1 ≥ 0.75 and a 5-point improvement over the zero-shot baseline. The fine-tuned model achieved macro F1 ≈ 0.56 and fell 36.7 points *below* the baseline — missing both targets by a wide margin.

The planning document anticipated that `question` and `complaint` would be the hardest boundary, and that prediction was correct. What the spec did not anticipate was that the baseline would already perform at 96.7%, making any improvement by a small fine-tuned model essentially impossible. In retrospect, the label design was the wrong variable to optimize. The labels were clear and mutually exclusive — which made them easy for a 70B LLM and not learnable from 140 examples by a 66M parameter model.

If redoing the project, the label design would prioritize distinctions that a small model has a reasonable chance of learning: structural features (post length, link presence, list formatting) rather than pragmatic intent.

---

## AI Usage

**Example 1**
- What I asked it to do: Look through the manually filled CSV file to fill in the notes column if necessary for
- What it produced: Modified CSV file with the notes column for more conflating text
- Changes I made: Some minor adjustments to the notes to make it more concise


**Example 2**
- What I asked it to do: Look at my fine-tuned model wrong prediction to make note of some example patterns on why the classification is wrong
- What it produced: A list of example text where the predicted label is not the same as expected and a brief reason why
- Changes I made: None