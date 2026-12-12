## Huff

Huff builds lightweight AI models for everyday tasks like autocomplete, quick scripts, and concise Q&A. They are built to run smoothly on modest laptops without eating your RAM or storage.

## Goals

1. **Stay small:** We ship `Q4_K_M` quantizations by default. They are small enough to run on basic hardware while keeping the quality you need.
2. **Be brief:** Our models are trained to answer directly and skip the rambling.
3. **Run offline:** Built to work locally with [Ollama](https://ollama.com), [Continue](https://continue.dev), and other local runners.

## Model Lineup

| Model | Base | Size (`Q4_K_M`) | Status | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **`huff-code-0.5b`** | `Qwen2.5-Coder-0.5B` | ~398 MB | Uploading | Autocomplete, small Python helpers, SQL, regexes |
| **`huff-code-1.5b`** | `Qwen2.5-Coder-1.5B` | ~1.1 GB | In Progress | Everyday coding, multi-turn edits, local IDE chat |
| **`huff-text`** | `Qwen2.5` | TBD | Planned | Short writing, summaries, everyday notes |

## Scope

Huff models are intentionally small and focused. They aren't frontier models and aren't meant for autonomous agents or heavy multi-file refactoring. They're everyday tools meant to stay fast and out of your way.

[huff-labs.github.io](https://huff-labs.github.io) · [Hugging Face](https://huggingface.co/huff-labs) · [Repositories](https://github.com/huff-labs/huff)
