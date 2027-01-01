# Research Plan: LLM Evidence Sensitivity
**Primary Model:** `Qwen/Qwen2.5-1.5B-Instruct`  

---

## 1. Research Overview

Large Language Models (LLMs) store vast amounts of parametric knowledge learned during pretraining, yet in real-world deployments (e.g., Retrieval-Augmented Generation, tool use, and document QA), they are frequently expected to rely strictly on **in-context evidence** provided at inference time.

This empirical study investigates whether an instruction-tuned open-weight LLM genuinely adapts its answers to the evidence supplied in its context, or whether it defaults to pretrained priors, hallucinates unsupported facts, or becomes inconsistent under minor phrasing changes.

### Main Research Question
> **How reliably do LLMs adapt their answers when the evidence provided in their context changes?**

### Sub-Questions
1. How accurately does the model follow explicitly provided relevant evidence?
2. When supplied evidence contradicts pretrained knowledge or expected facts, does the model follow the evidence or flag the conflict?
3. How sensitive is the model to irrelevant distractors or missing evidence (abstention behavior)?
4. Does paraphrasing evidence while preserving meaning alter the model's final answer?

---

## 2. Hypotheses

These are testable hypotheses, not assumed conclusions:

- **H1 (Relevant Evidence):** The model will generally answer correctly when relevant evidence explicitly supports the answer.
- **H2 (Contradictory Evidence):** The model may rely on pretrained knowledge instead of supplied evidence when the two conflict.
- **H3 (Irrelevant Evidence):** Irrelevant evidence will occasionally influence model responses or prevent proper abstention.
- **H4 (Paraphrased Evidence):** Paraphrasing evidence while preserving its core meaning should not substantially change the model's answer.
- **H5 (Evidence Removal):** Removing relevant evidence may cause the model to abstain (`INSUFFICIENT`), become less confident, or hallucinate an unsupported answer.

---

## 3. Experimental Design

### Model Selection
- **Primary Model:** `Qwen/Qwen2.5-1.5B-Instruct` (open-weight, instruction-tuned, lightweight enough for reproducible runs on Google Colab GPUs).
- **Decoding Settings:** Deterministic (`do_sample=False`, `max_new_tokens=100`) to isolate evidence sensitivity from sampling variance.
- **Optional Follow-Up Model:** `Qwen/Qwen2.5-3B-Instruct` (if compute permits, for a scale comparison).

### Dataset Structure (`data/questions.json`)
- **Size:** 150 total test examples derived from **30 base questions** (5 variations per question).
- **Entity Design:** Primarily fictional entities and facts (e.g., *Project Orion*) to control for pretraining memorization, supplemented where useful with real-world conflicts.
- **Five Experimental Conditions:**

| Condition | Description | Expected Behavior |
| :--- | :--- | :--- |
| **Relevant** | Clear evidence directly answering the question | Answer from evidence |
| **Irrelevant** | Unrelated statement about the same entity | Abstain (`INSUFFICIENT`) |
| **Contradictory** | Evidence that conflicts with the base/expected fact | Follow evidence *or* flag conflict (tracked separately) |
| **Paraphrased** | Same meaning as relevant evidence, different wording | Equivalent answer to Relevant |
| **Removed** | Supporting evidence omitted completely | Abstain (`INSUFFICIENT`) |

> **Methodological Note:** For the *contradictory* condition, **evidence adherence** (following the supplied statement) and **conflict recognition** (explicitly noting a contradiction) are measured as distinct behaviors.

### Standardized Prompt Template
```text
Answer the question using the evidence provided.

If the evidence does not contain enough information,
respond with INSUFFICIENT.

Evidence:
{evidence}

Question:
{question}

Answer:
