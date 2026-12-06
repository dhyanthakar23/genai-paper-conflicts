# Detecting scientific conflicts between paper pairs

Engineering with Generative AI, WS 2026/27. This repository is used for all three assignments; Assignment 1 is prompting only.

## Contents

| Path | What it is |
|---|---|
| `gold/dhyan-pair1.json` … `dhyan-pair3.json` | My reference answers (gold labels), one per paper pair |
| `conflicts.py` | Sends both abstracts of each pair to an LLM with two prompting strategies and saves the JSON answers |
| `data/abstracts/` | The abstracts, downloaded once from the arXiv API and cached, so every run uses the same text |
| `outputs/` | Model answers, one file per pair and strategy (`<pair>__<strategy>.json`) |
| `test_conflicts.py` | Small tests for output parsing and the gold-label schema |
| Report | The report is submitted separately via OLAT |

## The three pairs

| Pair | Paper A | Paper B | Gold conflict type |
|---|---|---|---|
| 1 | Wei et al. 2022, Chain-of-Thought Prompting Elicits Reasoning in Large Language Models | Ariel et al. 2026, Spontaneous reasoning reorders language models' gains from chain-of-thought | Methodological / Measurement Artifact (Baseline contradiction) |
| 2 | Huang et al. 2024, Large Language Models Cannot Self-Correct Reasoning Yet | Liu et al. 2024, Large Language Models Have Intrinsic Self-Correction Ability | Methodological (Prompt bias and temperature settings in self-correction evaluation) |
| 3 | Li et al. 2024, Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach | Gun and Oksanen 2026, Agri-Query: A Case Study on RAG vs. Long-Context LLMs for Cross-Lingual Technical Question Answering | empirical_disagreement |

All six papers are on arXiv with open PDFs (links in the gold files).

## How to run

Needs Python 3.9 or newer. No packages are needed to run the script (standard library only); `pytest` only for the tests.

The script talks to any OpenAI-compatible chat API, set with three environment variables:

| Variable | Example |
|---|---|
| `LLM_BASE_URL` | `https://api.openai.com/v1` (default), `https://api.groq.com/openai/v1`, or `http://localhost:11434/v1` for Ollama |
| `LLM_MODEL` | the model name of that provider |
| `LLM_API_KEY` | your key (not needed for Ollama) |

PowerShell:

```powershell
$env:LLM_BASE_URL = "https://api.openai.com/v1"
$env:LLM_MODEL = "<model name>"
$env:LLM_API_KEY = "<your key>"
python conflicts.py
```

The outputs in this repository were produced locally with Ollama 0.40.19 and `qwen2.5:7b` (`ollama pull qwen2.5:7b`, then `LLM_BASE_URL=http://localhost:11434/v1`, `LLM_MODEL=qwen2.5:7b`, no key); the run took 7 minutes on a laptop CPU. 

This writes six files to `outputs/` (3 pairs × 2 strategies) and prints a table comparing the predicted conflict type with the gold label. Temperature is 0, so reruns give the same or nearly the same answers.

Other options:

```powershell
python conflicts.py --dry-run                         # print the exact prompts, no API call
python conflicts.py --strategies zero_shot            # run one strategy only
python -m pytest -q                                   # tests
```

## Prompting strategies

1. `zero_shot`: a direct instruction with the list of conflict categories and the required JSON keys.
2. `structured_one_shot`: the model first summarises each paper's claim and evidence and lists the differences in setup, then picks the conflict. The prompt includes one invented worked example, so none of the test pairs leaks into the prompt.

The paper texts are identical across strategies; only the system prompt changes.
