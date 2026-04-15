---
title: "ASR Post-Processing"
type: concept
created: 2026-04-14
updated: 2026-04-14
sources: [how-i-improved-speech-to-text-accuracy-w-3d6bb6c9.md]
tags: [asr, speech-to-text, nlp, post-processing]
---

# ASR Post-Processing

Techniques applied after automatic speech recognition to improve transcript quality without retraining the ASR model itself.

---

## Why It Matters

- ASR models still underperform on under-resourced languages even at the frontier
- Fine-tuning requires large labeled datasets that may not exist
- Post-processing is model-agnostic and can be applied to any ASR output

## Approaches

### LLM-Based 2-Pass Enhancement
- Pass 1: token-level spelling/consistency repair (no word additions or deletions)
- Pass 2: sentence-level context repair with strict insertion budget
- See [[speech-to-text-2pass-llm-pipeline]] for full details

### Evaluation Metrics
- **Word Error Rate (WER):** `(S + D + I) / N × 100%` — lower is better
- **Spelling error rate:** Levenshtein-based, normalized distance ≤ 0.4 = spelling-like substitution
- Tools: `jiwer` (WER), `rapidfuzz` (Levenshtein)

## Key Insight

Every spelling error is a substitution error, but not every substitution error is a spelling error. Separating these categories enables targeted repair strategies.

---

## Related Pages

- [[speech-to-text-2pass-llm-pipeline]] — source
- [[gaik-toolkit]] — product implementing this approach
- [[glossary]] — WER, ASR, Levenshtein distance
