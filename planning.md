# TakeMeter: Planning Document

## Community

**r/notion** — the official subreddit for the Notion productivity app, with ~700k+ members.

This community was chosen because its posts are consistently text-heavy, the discourse varies meaningfully in type and intent, and the distinctions between post types are ones that community members themselves recognize and care about (e.g., "this belongs in the weekly help thread" vs. "cool showcase"). The community is active enough to supply 200+ labeled examples without scraping very old content.

---

## Labels

Three labels covering the dominant post types in r/notion:

| Label | Definition |
|---|---|
| `question` | The post primarily seeks information, advice, or discussion — including how-to help, use case evaluation, and comparisons to other tools. |
| `showcase` | The post shares something the author built in Notion (a page, template, dashboard, or workflow) with the community, with the primary intent being to present rather than to ask. |
| `complaint` | The post expresses dissatisfaction with a Notion feature, design decision, pricing, or missing functionality — the primary sentiment is frustration or criticism directed at Notion as a product. |

**Decision rules for ambiguous cases:**

- **Showcase + feedback ask** ("here's my setup, how would you improve it?"): label `showcase` — the primary act is sharing something the author made; the feedback ask is secondary.
- **Complaint phrased as a question** ("why did they remove this feature?"): label `complaint` — apply the sentiment test, not the grammatical form. If the underlying emotion is frustration at Notion as a product, it's a complaint.
- **Neutral comparison/meta post** ("Notion vs. Obsidian — which should I use?"): label `question` — no original creation shared, no clear negative sentiment toward Notion.

---

## Hard Edge Cases

The most genuinely ambiguous boundary is between `showcase` and `question` when a post shares a Notion page *and* prominently asks for community input. The tiebreaker is the post's primary act: if significant content was shared (screenshots, template links, a walkthrough), label it `showcase`. If the post is one or two sentences framing a link with "what do you think?" and the meat of the post is the question, label it `question`.

A secondary edge case is between `complaint` and `question` for posts about missing features that are phrased neutrally ("Does Notion have X? If not, why not?"). Apply the sentiment test: neutral curiosity → `question`; visible frustration or a call to action against Notion → `complaint`.

---

## Data Collection Plan

- **Source:** Public posts from r/notion via the Reddit web interface or the Pushshift/PRAW Reddit API.
- **Scope:** Top posts, new posts, and hot posts across different time windows to get variety in both topic and post quality.
- **Volume target:** ~230–250 posts collected before labeling (buffer for examples that don't fit any label cleanly, e.g., memes or mod announcements), targeting 200 labeled examples.
- **Balance target:** Roughly 33% per label. Adjust collection (e.g., specifically seek complaint posts if underrepresented) before labeling begins.
- **What to collect:** Post title + post body text. If the body is empty (link-only posts), use the title only and note this in the `notes` column.
- **CSV columns:** `text` (title + body concatenated), `label`, `notes` (edge case observations, confidence flags).

---

## Evaluation Metrics

**Primary metric: macro-averaged F1**

Because the three classes are roughly balanced by design, macro F1 treats each class equally and is appropriate here. It catches cases where the model trades accuracy on one class for gains on another.

**Also reported:**
- Overall accuracy (for easy comparison with the zero-shot baseline)
- Per-class precision and recall, to identify which label the model finds hardest
- Confusion matrix, to see which label pairs are most often confused

**Why not just accuracy?** Even with balanced classes, a confusion matrix can reveal systematic label-pair confusion (e.g., `complaint` always mistaken for `question`) that accuracy alone hides.

---

## Definition of Success

A classifier is **genuinely useful** for this community if it can correctly sort posts with enough reliability to support downstream tasks — for example, auto-routing posts to the right weekly megathread or flagging complaint spikes for mod attention.

**Concrete threshold:** macro F1 ≥ 0.75 on the held-out test set, with no single class falling below F1 = 0.65.

**Meaningful improvement bar:** The fine-tuned model should outperform the zero-shot Llama baseline by at least 5 percentage points in macro F1. If fine-tuning doesn't clear that bar, it's worth examining whether the labels are too easy for a general LLM or whether the dataset is too small.

---

## AI Tool Plan

### Label stress-testing
Before labeling any data, use an LLM (Claude or ChatGPT) to generate 10–15 synthetic edge-case posts for each label boundary (showcase/question, complaint/question). Check whether the generated examples expose decision rules I haven't written yet, and refine definitions in this document before committing to annotation.

### Annotation assistance
After manually labeling the first 50 examples (to calibrate my own judgment), use an LLM to pre-label the remaining ~150 in batches. Review every LLM-assigned label rather than accepting them blindly — treat LLM labels as a first pass and override where disagreement reveals an ambiguity worth documenting. Disclose this process in the README's AI usage section.

### Failure analysis
After fine-tuning, feed all wrong predictions to an LLM with the prompt: "Given this post, the true label, and the predicted label, identify the surface feature most likely responsible for the misclassification." Verify the LLM-identified patterns against the raw wrong predictions myself before including any pattern in the evaluation report.