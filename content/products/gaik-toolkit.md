---
title: "GAIK Toolkit"
type: product
created: 2026-04-14
updated: 2026-04-14
sources: [how-i-improved-speech-to-text-accuracy-w-3d6bb6c9.md]
tags: [gaik, toolkit, speech-to-text, transcript-enhancement, python]
---

# GAIK Toolkit

A Python toolkit providing components for building knowledge-centric GenAI solutions. Includes the TranscriptEnhancer for ASR post-processing.

---

## Installation

```
pip install "gaik[enhance-transcript]"
```

## Key Component: TranscriptEnhancer

- Wraps a 2-pass LLM enhancement pipeline into a reusable class
- `enhance_text()` — from string; `enhance_file()` — from file
- Returns `TranscriptEnhancerResult`: original text, enhanced text, correction summary, diff chunks
- Model-agnostic (tested with gpt-5.4)
- Prompts (`PASS1_SYSTEM_PROMPT`, `PASS2_SYSTEM_PROMPT`) are exported for language customization

## Configuration

- Uses `get_openai_config()` for OpenAI/Azure client setup
- `use_azure=False` for standard OpenAI API

---

## Related Pages

- [[speech-to-text-2pass-llm-pipeline]] — source
- [[asr-post-processing]] — concept
