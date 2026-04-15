---
title: "Speech-to-Text 2-Pass LLM Pipeline"
type: source
created: 2026-04-14
updated: 2026-04-14
sources: [how-i-improved-speech-to-text-accuracy-w-3d6bb6c9.md]
tags: [asr, speech-to-text, llm, post-processing, finnish, nlp]
---

# Speech-to-Text 2-Pass LLM Pipeline

A two-pass LLM post-processing method to improve speech-to-text transcription accuracy, especially for under-resourced languages like Finnish.

---

## Key Ideas

- ASR models (even state-of-the-art like gpt-4o-transcribe, WhisperX) still produce significant errors for minority languages
- Common error types: insertion, deletion, substitution, and spelling errors
- Instead of fine-tuning ASR models (data-hungry), apply LLM-based post-processing to the transcript

## The 2-Pass Method

### Pass 1: Spelling and Consistency Repair
- Token-level corrections: spelling, capitalization, compound words, term normalization
- Strict rules: never delete words, preserve word order and punctuation, no reinterpretation of numbers
- Keeps edits small to avoid hallucination

### Pass 2: Context-Based Repair
- Sentence-level context: merging split compounds, fixing hyphenation, inserting missing function words
- Insertion budget: max 2 words per 100 words of transcript
- Preserves colloquial speech patterns — doesn't over-polish into written language

## Implementation

- Packaged as `TranscriptEnhancer` class in the GAIK toolkit (`pip install "gaik[enhance-transcript]"`)
- Uses OpenAI's gpt-5.4 but is model-agnostic
- Returns structured output: `TranscriptEnhancerResult` with original text, enhanced text, correction summary, and diff chunks
- Optional parameters: `generate_summary`, `diff_chunks`, `additional_instructions`

## Evaluation

- Tested on 15 Finnish audio recordings across multiple ASR models
- Metrics: [[glossary]] (WER), spelling error rate (Levenshtein-based), insertion/deletion/substitution rates
- Results: WER reduced across all models; largest gains on spelling and substitution errors
- Deletion/insertion rates mostly unchanged (by design — strict prompt constraints)
- Even gpt-4o-transcribe (lowest baseline WER) improved by ~1.33 percentage points

## Adaptability

- Language-agnostic architecture — only the two prompts need modification for a new language
- Prompts are exported from the package for easy customization

## Tools & Libraries

- `jiwer` — WER computation and word alignment
- `rapidfuzz` — Levenshtein distance for spelling error detection
- `FPDF`, `pandas`, `matplotlib` — reporting (in evaluation scripts)

---

## Source

- **Author:** Umair Ali Khan, Ph.D.
- **Publication:** AI Advances (Medium)
- **URL:** https://ai.gopubby.com/how-i-improved-speech-to-text-accuracy-42d4ce0d2c61
- **Fetched:** 2026-04-14

---

## Related Pages

- [[glossary]] — ASR, WER, Levenshtein distance terms
- [[asr-post-processing]] — concept page
- [[gaik-toolkit]] — product page
