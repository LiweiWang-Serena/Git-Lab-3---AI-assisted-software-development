# PromptOps: Comparing Prompt Styles for Software-Issue Triage

A small PromptOps application that loads lightweight Hugging Face causal language models, generates software-issue prompts, and compares three prompt styles: zero-shot, few-shot and chain-of-thought.

**Author:** Liwei Wang

## Repository contents

| File | Description |
| --- | --- |
| `promptops_colab.ipynb` | Colab notebook: issue generation, prompt styles, model loading, comparison runs, results and charts |
| `PromptOps_Report.pdf` | Report with the method, full results, findings and limitations |

## Task

Each model triages software issue reports by predicting:

- **Category:** bug, performance, security or ui
- **Severity:** low, medium, high or critical

The notebook generates 24 synthetic issues (6 per category) from components, symptoms and environments. Every issue has a known expected label, so each prompt style is scored automatically.

## Prompt styles

All three styles share the same role, task description and required output format (`Category:` and `Severity:` lines).

- **Zero-shot:** the task and the issue only
- **Few-shot:** four solved examples, one per category, before the issue
- **Chain-of-thought:** a short analysis of what is broken, who is affected and how serious it is, then the answer

## Models

- `Qwen/Qwen2.5-0.5B-Instruct`
- `Qwen/Qwen2.5-1.5B-Instruct`
- `HuggingFaceTB/SmolLM2-1.7B-Instruct`
- `microsoft/Phi-3.5-mini-instruct` (3.8B)

## How to run

1. Open `promptops_colab.ipynb` in [Google Colab](https://colab.research.google.com/) (File → Upload notebook).
2. Select **Runtime → Change runtime type → T4 GPU**.
3. Select **Runtime → Run all**.

Settings such as `MODEL_NAME`, `N_ISSUES`, `SEED` and `MAX_NEW_TOKENS` are in the Setup cell. Running all four models takes about 20–30 minutes, mostly for model downloads. Decoding is greedy, so results are reproducible.

## Results

Category accuracy on 24 issues (Colab T4 GPU):

| Model | Zero-shot | Few-shot | Chain-of-thought |
| --- | --- | --- | --- |
| Qwen2.5-0.5B-Instruct | 54% | 25% | 38% |
| Qwen2.5-1.5B-Instruct | 88% | 38% | 75% |
| SmolLM2-1.7B-Instruct | 79% | 38% | 62% |
| Phi-3.5-mini-instruct | 100% | 92% | 88% |

Format compliance, severity accuracy, latency and output length for every combination are in the report.

## Key findings

- **Model capability matters more than prompt style.** Phi-3.5-mini reached 88–100% category accuracy with every style.
- **Small models are very sensitive to prompt style.** Qwen2.5-1.5B ranged from 38% to 88% across styles.
- **Zero-shot gave the best category accuracy for every model.**
- **Few-shot hurt the small models but helped Phi-3.5-mini**, which reached the best severity accuracy (71%) and ran about 4x faster than with zero-shot because its answers were shorter.
- **Chain-of-thought was never the best style for category accuracy** and was 3–7x slower than zero-shot on the small models.
- **Small models show position bias.** With the original option order, Qwen2.5-0.5B answered `bug`, the first listed option, for every issue.

## Limitations

Synthetic issues, one fixed severity per category, 24 issues per configuration, one greedy run each, and one model per size.

## Tech stack

Python, PyTorch, Hugging Face Transformers, pandas, matplotlib, Google Colab
