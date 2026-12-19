<div align="center">

<a href="https://h9-tec.github.io/model-family-tree/galaxy.html"><img src="assets/galaxy.jpg" alt="The Model Galaxy: every Hugging Face model with an ancestor or a descendant, as one zoomable map. Families are clusters, base models are stars, derivatives are the dots around them." width="100%"/></a>

**[Fly through the Model Galaxy →](https://h9-tec.github.io/model-family-tree/galaxy.html)** · 1,036,777 models in one zoomable WebGL map · **[Explorer →](https://h9-tec.github.io/model-family-tree/)** · search any model, walk its pedigree, share a link.

# Open Model Family Tree

**Every model on the Hugging Face Hub, its ancestry, and a leaderboard of the base models the ecosystem actually builds on. Rebuilt nightly.**

![Models](https://img.shields.io/badge/models-3340k-0A7E8C)
![Links](https://img.shields.io/badge/parent%20links-1020k-0A7E8C)
![Updated](https://img.shields.io/badge/updated-2026--12--19-555)
[![Stars](https://img.shields.io/github/stars/h9-tec/model-family-tree?style=flat)](https://github.com/h9-tec/model-family-tree/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

**3,340,505** models · **986,958** declare a base model (30%) · **1,020,409** parent links · **98,797** models have descendants · **48,995** roots in **26,286** families

The most built-on model on the Hub is **[black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev)** with **43,673** descendants. In the last 90 days it is **[Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)** with **5,275** new ones. The biggest family is **Qwen2.5** (75,128).

## Install into your agent

```bash
claude plugin marketplace add h9-tec/model-family-tree
claude plugin install model-family-tree@model-family-tree
```

Requires [uv](https://docs.astral.sh/uv/) on PATH. Then ask Claude: *what is unsloth/Qwen2.5-7B-Instruct based on, and which Qwen base has the most finetunes?* It answers from the `lineage` and `leaderboard` MCP tools.

<details>
<summary>Any MCP client</summary>

```json
{"mcpServers": {"model-family-tree": {"command": "uv", "args": ["run", "--frozen", "--no-dev", "--directory", "/path/to/model-family-tree", "python", "mcp/server.py"]}}}
```

Tools: `lineage(id)`, `children(id)`, `leaderboard(kind)`, `family(name)`, `search(query)`.

</details>

## See it

| | |
|---|---|
| **[Galaxy](https://h9-tec.github.io/model-family-tree/galaxy.html)** | Every model that has an ancestor or a descendant (1,036,777 points) in one WebGL map. Families are circle-packed clusters, base models are stars, each derivative is a dot colored by relation and sized by downloads. Scroll to zoom from the whole Hub down to one model, click any dot. |
| **[Explorer](https://h9-tec.github.io/model-family-tree/)** | Type any model id. Its pedigree is drawn as a radial tree: every ancestor path fans out to the left (merges show all parents), the most downloaded descendants to the right, unfoldable level by level, live from the Hub. |
| **[Leaderboard](https://h9-tec.github.io/model-family-tree/#board:all)** | All 98,797 models with descendants, sortable and filterable, plus the curated views below. |

<a href="assets/families.svg"><img src="assets/families.svg" alt="Cumulative descendants per model family over the last 24 months" width="100%"/></a>

## Most-descended base models

Unique descendants of every kind: finetunes, adapters (LoRA), quantizations and merges, each counted once however many paths reach it. † marks a base that was deleted or made private but is still referenced. [Full top 500 →](docs/tables/models_all_time.md)

| # | Model | Descendants | Direct | Last 90d | Finetune / adapter / quantized / merge | Family |
|---:|---|---:|---:|---:|---|---|
| 1 | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) | 43,673 | 43,394 | 197 | 697 / 42,822 / 138 / 16 | FLUX.1 |
| 2 | [Qwen/Qwen1.5-0.5B](https://huggingface.co/Qwen/Qwen1.5-0.5B) | 32,560 | 32,532 | 0 | 39 / 32,474 / 45 / 2 | Qwen1.5 |
| 3 | [Qwen/Qwen1.5-1.8B](https://huggingface.co/Qwen/Qwen1.5-1.8B) | 30,657 | 30,627 | 2 | 36 / 30,590 / 29 / 2 | Qwen1.5 |
| 4 | [google/gemma-2b](https://huggingface.co/google/gemma-2b) | 24,122 | 24,042 | 10 | 312 / 23,706 / 93 / 11 | Gemma 1 |
| 5 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) | 24,097 | 2,038 | 2,844 | 12,811 / 7,204 / 3,588 / 492 | Qwen2.5 |
| 6 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) | 21,926 | 3,245 | 1,414 | 9,584 / 6,300 / 5,203 / 832 | Llama 3.1 |
| 7 | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 15,495 | 7,213 | 2,054 | 9,184 / 4,242 / 1,730 / 337 | Qwen2.5 |
| 8 | [meta-llama/Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | 15,484 | 7,596 | 1,133 | 6,920 / 4,222 / 3,637 / 698 | Llama 3.1 |
| 9 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) | 14,053 | 13,667 | 751 | 13,464 / 415 / 173 / 1 | DistilBERT |
| 10 | [Qwen/Qwen2.5-1.5B](https://huggingface.co/Qwen/Qwen2.5-1.5B) | 12,398 | 1,129 | 2,324 | 5,589 / 4,647 / 2,005 / 157 | Qwen2.5 |
| 11 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) | 12,017 | 9,557 | 1,820 | 3,760 / 6,779 / 1,248 / 86 | Qwen3 |
| 12 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | 11,665 | 11,179 | 293 | 1,433 / 10,119 / 59 / 54 | Stable Diffusion |
| 13 | [mistralai/Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) | 11,407 | 3,781 | 86 | 2,992 / 5,187 / 2,071 / 1,142 | Mistral |
| 14 | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | 10,955 | 978 | 2,302 | 5,472 / 3,320 / 2,054 / 78 | Qwen3 |
| 15 | [Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) | 10,528 | 1,563 | 1,467 | 6,313 / 2,656 / 1,492 / 59 | Qwen2.5 |
| 16 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) | 10,522 | 220 | 1,390 | 9,431 / 689 / 397 / 5 | SmolLM2 |
| 17 | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) | 10,235 | 1,734 | 90 | 4,209 / 2,078 / 2,974 / 974 | Llama 3 |
| 18 | [HuggingFaceTB/SmolLM2-360M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct) | 10,033 | 475 | 1,344 | 9,255 / 452 / 321 / 5 | SmolLM2 |
| 19 | [google/gemma-7b](https://huggingface.co/google/gemma-7b) | 9,863 | 9,589 | 10 | 461 / 9,296 / 98 / 8 | Gemma 1 |
| 20 | [HuggingFaceTB/SmolVLM-500M-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct) | 9,202 | 96 | 1,162 | 8,952 / 181 / 69 / 0 | SmolLM2 |
| 21 | [Qwen/Qwen2.5-3B](https://huggingface.co/Qwen/Qwen2.5-3B) | 9,184 | 1,170 | 1,225 | 4,127 / 3,374 / 1,620 / 62 | Qwen2.5 |
| 22 | [HuggingFaceTB/SmolVLM2-500M-Video-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM2-500M-Video-Instruct) | 9,097 | 150 | 1,144 | 8,917 / 148 / 32 / 0 | SmolLM2 |
| 23 | [Qwen/Qwen3.5-9B-Base](https://huggingface.co/Qwen/Qwen3.5-9B-Base) | 9,011 | 891 | 4,423 | 3,685 / 1,924 / 3,245 / 147 | Qwen3.5 |
| 24 | [lerobot/smolvla_base](https://huggingface.co/lerobot/smolvla_base) | 8,942 | 8,827 | 1,112 | 8,804 / 130 / 8 / 0 | SmolLM2 |
| 25 | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 8,868 | 5,825 | 1,604 | 3,992 / 3,059 / 1,712 / 74 | Qwen3 |

## Hot right now: new descendants in the last 90 days

[Full top 500 →](docs/tables/models_90d.md)

| # | Model | Descendants | Direct | Last 90d | Finetune / adapter / quantized / merge | Family |
|---:|---|---:|---:|---:|---|---|
| 1 | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | 8,156 | 4,005 | 5,275 | 1,920 / 797 / 5,306 / 99 | Qwen3.8 |
| 2 | [Qwen/Qwen3.5-4B-Base](https://huggingface.co/Qwen/Qwen3.5-4B-Base) | 8,461 | 754 | 5,179 | 3,526 / 2,286 / 2,567 / 70 | Qwen3.5 |
| 3 | [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | 4,486 | 2,631 | 4,486 | 892 / 311 / 3,208 / 71 | qwen4 |
| 4 | [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) | 7,389 | 4,580 | 4,434 | 2,877 / 2,064 / 2,371 / 65 | Qwen3.5 |
| 5 | [Qwen/Qwen3.5-9B-Base](https://huggingface.co/Qwen/Qwen3.5-9B-Base) | 9,011 | 891 | 4,423 | 3,685 / 1,924 / 3,245 / 147 | Qwen3.5 |
| 6 | [Qwen/Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B) | 7,709 | 4,167 | 4,090 | 2,790 / 1,791 / 2,975 / 143 | Qwen3.5 |
| 7 | [Qwen/Qwen3.5-0.8B-Base](https://huggingface.co/Qwen/Qwen3.5-0.8B-Base) | 4,797 | 391 | 3,148 | 2,082 / 1,246 / 1,453 / 14 | Qwen3.5 |
| 8 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) | 24,097 | 2,038 | 2,844 | 12,811 / 7,204 / 3,588 / 492 | Qwen2.5 |
| 9 | [Qwen/Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B) | 4,138 | 2,770 | 2,715 | 1,794 / 1,131 / 1,199 / 12 | Qwen3.5 |
| 10 | [Qwen/Qwen2.5-1.5B](https://huggingface.co/Qwen/Qwen2.5-1.5B) | 12,398 | 1,129 | 2,324 | 5,589 / 4,647 / 2,005 / 157 | Qwen2.5 |
| 11 | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | 10,955 | 978 | 2,302 | 5,472 / 3,320 / 2,054 / 78 | Qwen3 |
| 12 | [Qwen/Qwen3.5-2B-Base](https://huggingface.co/Qwen/Qwen3.5-2B-Base) | 3,798 | 263 | 2,190 | 1,610 / 1,043 / 1,132 / 10 | Qwen3.5 |
| 13 | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 15,495 | 7,213 | 2,054 | 9,184 / 4,242 / 1,730 / 337 | Qwen2.5 |
| 14 | [Qwen/Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B) | 3,389 | 2,215 | 1,934 | 1,395 / 969 / 1,013 / 9 | Qwen3.5 |
| 15 | [Qwen/Qwen3-0.6B-Base](https://huggingface.co/Qwen/Qwen3-0.6B-Base) | 7,579 | 1,082 | 1,836 | 4,141 / 1,311 / 2,061 / 56 | Qwen3 |
| 16 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) | 12,017 | 9,557 | 1,820 | 3,760 / 6,779 / 1,248 / 86 | Qwen3 |
| 17 | [Qwen/Qwen3-1.7B-Base](https://huggingface.co/Qwen/Qwen3-1.7B-Base) | 6,142 | 787 | 1,793 | 3,091 / 1,505 / 1,452 / 19 | Qwen3 |
| 18 | [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | 1,736 | 24 | 1,736 | 366 / 336 / 1,013 / 13 | inkling-2 |
| 19 | [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | 1,712 | 1,155 | 1,712 | 359 / 331 / 1,001 / 13 | inkling-2 |
| 20 | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 8,868 | 5,825 | 1,604 | 3,992 / 3,059 / 1,712 / 74 | Qwen3 |
| 21 | [Qwen/Qwen3-4B-Base](https://huggingface.co/Qwen/Qwen3-4B-Base) | 7,632 | 866 | 1,566 | 3,822 / 1,911 / 1,789 / 84 | Qwen3 |
| 22 | [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) | 6,872 | 4,815 | 1,527 | 3,115 / 2,617 / 1,031 / 109 | Qwen2.5 |
| 23 | [google/gemma-4-E4B](https://huggingface.co/google/gemma-4-E4B) | 3,513 | 282 | 1,493 | 1,189 / 908 / 1,399 / 16 | Gemma 4 |
| 24 | [Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) | 10,528 | 1,563 | 1,467 | 6,313 / 2,656 / 1,492 / 59 | Qwen2.5 |
| 25 | [Qwen/Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B) | 4,987 | 3,409 | 1,439 | 2,266 / 1,354 / 1,278 / 14 | Qwen3 |

## Finetunes only

Adapters and quantizations inflate the all-time table (tens of thousands of auto-generated LoRAs sit on a few small bases). This view counts descendants whose own relation to their parent is `finetune`. [Full top 500 →](docs/tables/models_finetune.md)

| # | Model | Descendants | Direct | Last 90d | Finetune / adapter / quantized / merge | Family |
|---:|---|---:|---:|---:|---|---|
| 1 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) | 14,053 | 13,667 | 751 | 13,464 / 415 / 173 / 1 | DistilBERT |
| 2 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) | 24,097 | 2,038 | 2,844 | 12,811 / 7,204 / 3,588 / 492 | Qwen2.5 |
| 3 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) | 21,926 | 3,245 | 1,414 | 9,584 / 6,300 / 5,203 / 832 | Llama 3.1 |
| 4 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) | 10,522 | 220 | 1,390 | 9,431 / 689 / 397 / 5 | SmolLM2 |
| 5 | [HuggingFaceTB/SmolLM2-360M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct) | 10,033 | 475 | 1,344 | 9,255 / 452 / 321 / 5 | SmolLM2 |
| 6 | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 15,495 | 7,213 | 2,054 | 9,184 / 4,242 / 1,730 / 337 | Qwen2.5 |
| 7 | [HuggingFaceTB/SmolVLM-500M-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct) | 9,202 | 96 | 1,162 | 8,952 / 181 / 69 / 0 | SmolLM2 |
| 8 | [HuggingFaceTB/SmolVLM2-500M-Video-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM2-500M-Video-Instruct) | 9,097 | 150 | 1,144 | 8,917 / 148 / 32 / 0 | SmolLM2 |
| 9 | [lerobot/smolvla_base](https://huggingface.co/lerobot/smolvla_base) | 8,942 | 8,827 | 1,112 | 8,804 / 130 / 8 / 0 | SmolLM2 |
| 10 | [google-bert/bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) | 7,781 | 7,537 | 425 | 7,534 / 151 / 89 / 7 | BERT |
| 11 | [meta-llama/Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | 15,484 | 7,596 | 1,133 | 6,920 / 4,222 / 3,637 / 698 | Llama 3.1 |
| 12 | [Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) | 10,528 | 1,563 | 1,467 | 6,313 / 2,656 / 1,492 / 59 | Qwen2.5 |
| 13 | [Qwen/Qwen2.5-1.5B](https://huggingface.co/Qwen/Qwen2.5-1.5B) | 12,398 | 1,129 | 2,324 | 5,589 / 4,647 / 2,005 / 157 | Qwen2.5 |
| 14 | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | 10,955 | 978 | 2,302 | 5,472 / 3,320 / 2,054 / 78 | Qwen3 |
| 15 | [unsloth/Qwen2.5-7B-Instruct](https://huggingface.co/unsloth/Qwen2.5-7B-Instruct) | 5,955 | 5,904 | 843 | 5,121 / 795 / 37 / 2 | Qwen2.5 |
| 16 | [FacebookAI/xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base) | 4,948 | 4,574 | 273 | 4,721 / 83 / 143 / 0 | XLM-RoBERTa |
| 17 | [meta-llama/Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) | 8,229 | 4,211 | 1,092 | 4,590 / 1,706 / 1,818 / 110 | Llama 3.2 |
| 18 | [google/gemma-3-4b-pt](https://huggingface.co/google/gemma-3-4b-pt) | 7,138 | 427 | 675 | 4,583 / 1,278 / 1,262 / 15 | Gemma 3 |
| 19 | [openai/whisper-small](https://huggingface.co/openai/whisper-small) | 4,998 | 4,604 | 435 | 4,221 / 384 / 393 / 0 | Whisper |
| 20 | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) | 10,235 | 1,734 | 90 | 4,209 / 2,078 / 2,974 / 974 | Llama 3 |
| 21 | [Qwen/Qwen3-0.6B-Base](https://huggingface.co/Qwen/Qwen3-0.6B-Base) | 7,579 | 1,082 | 1,836 | 4,141 / 1,311 / 2,061 / 56 | Qwen3 |
| 22 | [Qwen/Qwen2.5-3B](https://huggingface.co/Qwen/Qwen2.5-3B) | 9,184 | 1,170 | 1,225 | 4,127 / 3,374 / 1,620 / 62 | Qwen2.5 |
| 23 | [aubmindlab/bert-base-arabertv02](https://huggingface.co/aubmindlab/bert-base-arabertv02) | 4,126 | 4,069 | 22 | 4,113 / 5 / 8 / 0 | BERT |
| 24 | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 8,868 | 5,825 | 1,604 | 3,992 / 3,059 / 1,712 / 74 | Qwen3 |
| 25 | [Qwen/Qwen3-4B-Base](https://huggingface.co/Qwen/Qwen3-4B-Base) | 7,632 | 866 | 1,566 | 3,822 / 1,911 / 1,789 / 84 | Qwen3 |

## Families

Roots grouped by series name across organizations (so `unsloth/Llama-3.1-8B` re-uploads count toward Llama 3.1). Grouping is a heuristic with hand overrides in [`data/families.yaml`](data/families.yaml); PRs welcome. [Full table →](docs/tables/families.md)

<a href="assets/monthly.svg"><img src="assets/monthly.svg" alt="New derivatives per month for the top families" width="100%"/></a>

| # | Family | Descendants | Last 90d | Roots | Finetune / adapter / quantized / merge | Biggest root |
|---:|---|---:|---:|---:|---|---|
| 1 | **Qwen2.5** | 75,128 | 9,132 | 732 | 36,278 / 21,815 / 15,516 / 1,505 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) |
| 2 | **Qwen1.5** | 71,031 | 17 | 45 | 224 / 70,433 / 358 / 16 | [Qwen/Qwen1.5-0.5B](https://huggingface.co/Qwen/Qwen1.5-0.5B) |
| 3 | **Qwen3** | 61,493 | 11,954 | 692 | 26,888 / 19,281 / 14,561 / 450 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) |
| 4 | **FLUX.1** | 44,144 | 230 | 16 | 795 / 43,128 / 204 / 17 | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) |
| 5 | **Gemma 1** | 37,089 | 66 | 185 | 1,750 / 34,371 / 900 / 68 | [google/gemma-2b](https://huggingface.co/google/gemma-2b) |
| 6 | **Mistral** | 36,432 | 927 | 596 | 10,626 / 11,315 / 11,772 / 2,700 | [mistralai/Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) |
| 7 | **Qwen3.5** | 30,232 | 15,756 | 177 | 12,113 / 7,023 / 10,749 / 307 | [Qwen/Qwen3.5-9B-Base](https://huggingface.co/Qwen/Qwen3.5-9B-Base) |
| 8 | **Llama 3.1** | 28,558 | 1,535 | 237 | 11,112 / 7,195 / 8,323 / 1,920 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) |
| 9 | **Llama 3** | 24,231 | 395 | 547 | 8,134 / 5,884 / 7,766 / 2,447 | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) |
| 10 | **BERT** | 23,958 | 1,099 | 310 | 23,006 / 570 / 374 / 8 | [google-bert/bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) |
| 11 | **Llama 3.2** | 22,177 | 1,734 | 514 | 10,563 / 5,839 / 5,213 / 556 | [meta-llama/Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) |
| 12 | **Gemma 3** | 19,195 | 1,682 | 151 | 10,729 / 3,611 / 4,635 / 219 | [google/gemma-3-4b-pt](https://huggingface.co/google/gemma-3-4b-pt) |
| 13 | **Stable Diffusion** | 18,295 | 666 | 32 | 3,452 / 14,638 / 129 / 76 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) |
| 14 | **Whisper** | 16,748 | 1,998 | 216 | 12,207 / 2,428 / 2,104 / 7 | [openai/whisper-small](https://huggingface.co/openai/whisper-small) |
| 15 | **DistilBERT** | 15,695 | 842 | 81 | 14,855 / 515 / 324 / 1 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) |
| 16 | **Gemma 4** | 15,505 | 6,340 | 214 | 4,754 / 2,826 / 7,653 / 251 | [google/gemma-4-E4B](https://huggingface.co/google/gemma-4-E4B) |
| 17 | **SmolLM2** | 14,778 | 1,951 | 63 | 11,688 / 1,777 / 1,295 / 18 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) |
| 18 | **Gemma 2** | 12,530 | 362 | 230 | 5,176 / 3,287 / 3,133 / 934 | [google/gemma-2-9b](https://huggingface.co/google/gemma-2-9b) |
| 19 | **Llama 2** | 11,812 | 382 | 415 | 3,085 / 7,123 / 1,391 / 213 | [meta-llama/Llama-2-7b-hf](https://huggingface.co/meta-llama/Llama-2-7b-hf) |
| 20 | **Qwen2** | 10,896 | 182 | 165 | 3,210 / 6,078 / 1,520 / 88 | [Qwen/Qwen2-0.5B](https://huggingface.co/Qwen/Qwen2-0.5B) |
| 21 | **Qwen3.8** | 10,211 | 6,800 | 78 | 2,269 / 831 / 6,921 / 152 | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) |
| 22 | **DeepSeek-R1** | 9,327 | 798 | 134 | 3,000 / 1,729 / 3,743 / 851 | [deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) |
| 23 | **Qwen3.6** | 6,779 | 1,524 | 57 | 1,358 / 1,281 / 3,996 / 95 | [Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) |
| 24 | **XLM-RoBERTa** | 6,699 | 483 | 49 | 6,325 / 154 / 219 / 0 | [FacebookAI/xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base) |
| 25 | **ViT** | 6,237 | 195 | 89 | 5,311 / 754 / 172 / 0 | [google/vit-base-patch16-224-in21k](https://huggingface.co/google/vit-base-patch16-224-in21k) |

## Organizations

Descendants of every root owned by the organization, deduplicated. [Full table →](docs/tables/orgs.md)

| # | Organization | Descendants of its roots | Last 90d | Roots | Biggest root |
|---:|---|---:|---:|---:|---|
| 1 | [Qwen](https://huggingface.co/Qwen) | 268,906 | 51,549 | 151 | [Qwen/Qwen1.5-0.5B](https://huggingface.co/Qwen/Qwen1.5-0.5B) |
| 2 | [google](https://huggingface.co/google) | 98,714 | 10,605 | 342 | [google/gemma-2b](https://huggingface.co/google/gemma-2b) |
| 3 | [meta-llama](https://huggingface.co/meta-llama) | 70,377 | 3,902 | 51 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) |
| 4 | [black-forest-labs](https://huggingface.co/black-forest-labs) | 46,422 | 841 | 21 | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) |
| 5 | [mistralai](https://huggingface.co/mistralai) | 33,445 | 1,867 | 37 | [mistralai/Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) |
| 6 | [unsloth](https://huggingface.co/unsloth) | 24,153 | 209 | 273 | [unsloth/llama-3-8b-Instruct-bnb-4bit](https://huggingface.co/unsloth/llama-3-8b-Instruct-bnb-4bit) |
| 7 | [microsoft](https://huggingface.co/microsoft) | 23,099 | 1,339 | 261 | [microsoft/Phi-3-mini-4k-instruct](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct) |
| 8 | [openai](https://huggingface.co/openai) | 20,820 | 2,548 | 21 | [openai/whisper-small](https://huggingface.co/openai/whisper-small) |
| 9 | [facebook](https://huggingface.co/facebook) | 18,972 | 1,805 | 537 | [facebook/wav2vec2-base](https://huggingface.co/facebook/wav2vec2-base) |
| 10 | [distilbert](https://huggingface.co/distilbert) | 18,077 | 969 | 9 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) |
| 11 | [HuggingFaceTB](https://huggingface.co/HuggingFaceTB) | 17,560 | 2,187 | 29 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) |
| 12 | [deepseek-ai](https://huggingface.co/deepseek-ai) | 15,515 | 2,270 | 81 | [deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) |
| 13 | [stabilityai](https://huggingface.co/stabilityai) | 15,483 | 424 | 73 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) |
| 14 | [google-bert](https://huggingface.co/google-bert) | 15,131 | 584 | 12 | [google-bert/bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) |
| 15 | [FacebookAI](https://huggingface.co/FacebookAI) | 10,398 | 663 | 19 | [FacebookAI/xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base) |

## How it works

1. **Source.** The daily [`cfahlgren1/hub-stats`](https://huggingface.co/datasets/cfahlgren1/hub-stats) dump of the Hub's `/api/models` (Apache-2.0), which carries the `base_model` metadata model authors declare in their cards, plus the legacy `base_model:` tags as a fallback.
2. **Graph.** Child → parent edges with the declared relation (`finetune`, `adapter`, `quantized`, `merge`). Merges give a DAG, mis-tagged cards give the occasional cycle (78 nodes today); both are handled.
3. **Counts.** Descendant sets are built children-first and unioned, so every model is counted once per ancestor. `direct` is declared children; `total` is the whole subtree.
4. **Families.** Roots (models that declare no parent) are grouped by a series heuristic over the model name, with overrides in `data/families.yaml`.
5. **Galaxy layout.** Each root's subtree is a radial tree (depth rings sized by population, wedges by subtree size); roots are circle-packed inside their family and families into the galaxy, with a port of d3's front-chain packing. Positions ship as a 10 MB binary, ids load lazily in chunks.
6. **Refresh.** A GitHub Action rebuilds everything nightly, commits `dist/` and `README.md`, and attaches the full node and edge tables plus the galaxy data to the [`data-latest`](https://github.com/h9-tec/model-family-tree/releases/tag/data-latest) release, which the site reads.

### Caveats

- **Declared ancestry only.** 30% of models declare a base. Untagged re-uploads and GGUF conversions without metadata are invisible, so every number is a floor.
- **Activity, not quality.** A base with 30,000 adapters was mostly a tutorial default. Read the finetune-only and 90-day tables alongside the all-time one.
- **Ghost parents.** 5,300 referenced bases are no longer public. They stay in the tree, marked †.
- **Families are heuristic.** Series detection is a regex over names. Fix a wrong grouping by editing `data/families.yaml`.

## Data files

| File | What |
|---|---|
| [`dist/leaderboard.json`](dist/leaderboard.json) | Top 500 models (all time, 90 days, finetune-only), families, organizations |
| [`dist/parents.json`](dist/parents.json) | Every model with descendants, compact columns |
| [`dist/timeseries.json`](dist/timeseries.json) | Monthly new descendants for the top families and models |
| [`dist/children_top.json`](dist/children_top.json) | Top 25 children by downloads for the 3,000 most-descended parents |
| [`dist/llms.txt`](dist/llms.txt) | Plain-text summary for LLMs |
| `data-latest` release | `nodes.parquet` and `edges.parquet`, the full graph |

## Build it yourself

```bash
uv sync
uv run python scripts/build.py all        # downloads the dump (~1.6 GB), builds in about 15 seconds
uv run python scripts/build.py build      # rebuild from the cached dump
uv run pytest
```

## Related

- [Arabic AI Atlas](https://github.com/h9-tec/arabic-ai-atlas): the same idea for one language's ecosystem, with a map.
- Hugging Face shows the tree for one model on its page; this repo aggregates the whole Hub.

## License

Code MIT. Generated data CC BY 4.0, derived from Hub metadata via `cfahlgren1/hub-stats` (Apache-2.0).

*Generated 2026-12-19.*
