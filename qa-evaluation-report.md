# QA Evaluation Report — Module 7 Week B

## 1. Dataset Description

The evaluation set is `tech_news_qa.csv`, a curated slice of approximately 1,000 extractive QA pairs derived from the `glnmario/news-qa-summarization` dataset (CNN tech and entertainment news articles). Every gold answer is a literal substring of its context, enforced as an extractive QA constraint during curation.

## 2. Model

- **Name:** `distilbert-base-cased-distilled-squad`
- **Hugging Face Hub:** https://huggingface.co/distilbert-base-cased-distilled-squad

A distilled version of BERT fine-tuned on SQuAD, optimized for fast extractive span prediction.

## 3. Aggregate Metrics

| Metric | Score |
|--------|-------|
| Exact Match (EM) | **0.34** |
| Token-F1 | **0.46** |
| n | 1,000 |

The gap between EM (0.34) and F1 (0.46) is notable — roughly 12 points. This pattern suggests the model frequently finds the correct span region but returns a slightly longer or shorter span than the gold answer (e.g., including an extra article, trailing punctuation, or missing a qualifying word). The model is directionally correct more often than it is perfectly correct.

## 4. Failure-Mode Taxonomy

After sorting `qa_predictions.csv` by `f1` ascending and inspecting the lowest-scoring examples, three distinct failure modes emerge:

---

### Failure Mode 1: Distractor Entity Selection

The model picks a plausible named entity from the context that is near the question's subject but is not the answer.

**Example (qid: NEWS_0916_Q3)**
- Question: *What did the Los Angeles Times music critic call Dudamel?*
- Gold: `a phenomenon,`
- Predicted: `Mark Swed`
- F1: 0.0

The model latches onto the critic's name (a salient named entity in the passage) rather than the quoted description the critic used. This is a classic distractor-entity failure: the model anchors on the nearest prominent noun instead of reading the relational structure of the sentence.

---

### Failure Mode 2: Span Boundary Over-Extension or Under-Extraction

The model identifies the correct region but returns a span that is too long, too short, or offset by a few tokens — often missing or including a trailing punctuation mark, article, or prepositional phrase.

**Example (qid: NEWS_0970_Q3)**
- Question: *In which category did Malden win Oscar?*
- Gold: `best supporting actor`
- Predicted: `supporting actor`
- F1: 0.80 (not 1.0 because "best" is missing)

**Example (qid: NEWS_0803_Q4)**
- Question: *What was the reason he checked himself into rehab?*
- Gold: `"to regain control of`
- Predicted: `to regain control of his life`
- F1: 0.80 (model extends the span one phrase beyond the gold boundary)

This boundary mismatch is the dominant source of the EM–F1 gap: the model is semantically right but not character-perfect, costing every EM point while preserving most F1.

---

### Failure Mode 3: Answer Type Mismatch (Wrong Semantic Category)

The question asks for one semantic type (e.g., a title, a quote, a date) but the model returns a span of a different type that is topically adjacent in the context.

**Example (qid: NEWS_0221_Q5)**
- Question: *Who is fast-tracking to get married?*
- Gold: `Jade Goody`
- Predicted: `Tweed`
- F1: 0.0

The model returns a surname fragment instead of the full person name. The context mentions both Jade Goody and her partner Jack Tweed; the model selects the wrong referent entirely.

**Example (qid: NEWS_0836_Q3)**
- Question: *What is Sicko?*
- Gold: `documentary`
- Predicted: `who we put in power`
- F1: 0.0

The question asks for a genre/type label, but the model returns a nearby quoted phrase, confusing a definitional answer type with a quotation type.

---

## 5. Domain Judgment

**Selected domain:** Customer-facing product documentation and support (e.g., software help centers, warranty FAQs).

I would **not** ship this model as-is for this domain. At EM = 0.34 and F1 = 0.46, roughly two-thirds of predictions are imprecise or wrong — unacceptable when users expect reliable factual answers to questions like "What is the return window?" or "Which operating systems are supported?". The boundary-mismatch failure mode is especially dangerous here: a span that includes or excludes a single qualifier (e.g., "up to 30 days" vs. "30 days", or "Windows 10 only" vs. "Windows 10") can produce factually incorrect support guidance. Before deployment, the model would need fine-tuning on domain-specific QA pairs and a confidence-threshold filter that routes low-confidence predictions to a human agent.