<div align="center">

<a href="https://h9-tec.github.io/model-family-tree/galaxy.html"><img src="assets/galaxy.jpg" alt="The Model Galaxy: every Hugging Face model with an ancestor or a descendant, as one zoomable map. Families are clusters, base models are stars, derivatives are the dots around them." width="100%"/></a>

**[Fly through the Model Galaxy →](https://h9-tec.github.io/model-family-tree/galaxy.html)** · 1,050,541 models in one zoomable WebGL map · **[Explorer →](https://h9-tec.github.io/model-family-tree/)** · search any model, walk its pedigree, share a link.

# Open Model Family Tree

**Every model on the Hugging Face Hub, its ancestry, and a leaderboard of the base models the ecosystem actually builds on. Rebuilt nightly.**

![Models](https://img.shields.io/badge/models-3360k-0A7E8C)
![Links](https://img.shields.io/badge/parent%20links-1033k-0A7E8C)
![Updated](https://img.shields.io/badge/updated-2026--12--26-555)
[![Stars](https://img.shields.io/github/stars/h9-tec/model-family-tree?style=flat)](https://github.com/h9-tec/model-family-tree/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

**3,360,541** models · **1,000,074** declare a base model (30%) · **1,033,641** parent links · **100,182** models have descendants · **49,487** roots in **26,592** families

The most built-on model on the Hub is **[black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev)** with **43,653** descendants. In the last 90 days it is **[Qwen/Qwen3.5-4B-Base](https://huggingface.co/Qwen/Qwen3.5-4B-Base)** with **5,459** new ones. The biggest family is **Qwen2.5** (75,825).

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
| **[Galaxy](https://h9-tec.github.io/model-family-tree/galaxy.html)** | Every model that has an ancestor or a descendant (1,050,541 points) in one WebGL map. Families are circle-packed clusters, base models are stars, each derivative is a dot colored by relation and sized by downloads. Scroll to zoom from the whole Hub down to one model, click any dot. |
| **[Explorer](https://h9-tec.github.io/model-family-tree/)** | Type any model id. Its pedigree is drawn as a radial tree: every ancestor path fans out to the left (merges show all parents), the most downloaded descendants to the right, unfoldable level by level, live from the Hub. |
| **[Leaderboard](https://h9-tec.github.io/model-family-tree/#board:all)** | All 100,182 models with descendants, sortable and filterable, plus the curated views below. |

<a href="assets/families.svg"><img src="assets/families.svg" alt="Cumulative descendants per model family over the last 24 months" width="100%"/></a>

## Most-descended base models

Unique descendants of every kind: finetunes, adapters (LoRA), quantizations and merges, each counted once however many paths reach it. † marks a base that was deleted or made private but is still referenced. [Full top 500 →](docs/tables/models_all_time.md)

| # | Model | Descendants | Direct | Last 90d | Finetune / adapter / quantized / merge | Family |
|---:|---|---:|---:|---:|---|---|
| 1 | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) | 43,653 | 43,367 | 195 | 704 / 42,794 / 139 / 16 | FLUX.1 |
| 2 | [Qwen/Qwen1.5-0.5B](https://huggingface.co/Qwen/Qwen1.5-0.5B) | 32,560 | 32,532 | 0 | 39 / 32,474 / 45 / 2 | Qwen1.5 |
| 3 | [Qwen/Qwen1.5-1.8B](https://huggingface.co/Qwen/Qwen1.5-1.8B) | 30,657 | 30,627 | 2 | 36 / 30,590 / 29 / 2 | Qwen1.5 |
| 4 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) | 24,249 | 2,051 | 2,796 | 12,872 / 7,260 / 3,622 / 493 | Qwen2.5 |
| 5 | [google/gemma-2b](https://huggingface.co/google/gemma-2b) | 24,118 | 24,040 | 9 | 312 / 23,704 / 92 / 10 | Gemma 1 |
| 6 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) | 21,998 | 3,256 | 1,260 | 9,649 / 6,303 / 5,208 / 831 | Llama 3.1 |
| 7 | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 15,565 | 7,260 | 1,961 | 9,209 / 4,282 / 1,734 / 338 | Qwen2.5 |
| 8 | [meta-llama/Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | 15,539 | 7,648 | 1,075 | 6,978 / 4,224 / 3,633 / 697 | Llama 3.1 |
| 9 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) | 14,696 | 14,309 | 693 | 14,105 / 415 / 175 / 1 | DistilBERT |
| 10 | [Qwen/Qwen2.5-1.5B](https://huggingface.co/Qwen/Qwen2.5-1.5B) | 12,569 | 1,136 | 2,394 | 5,642 / 4,712 / 2,058 / 157 | Qwen2.5 |
| 11 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) | 12,121 | 9,633 | 1,823 | 3,794 / 6,812 / 1,285 / 86 | Qwen3 |
| 12 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | 11,676 | 11,186 | 279 | 1,436 / 10,124 / 61 / 55 | Stable Diffusion |
| 13 | [mistralai/Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) | 11,309 | 3,780 | 87 | 2,989 / 5,182 / 2,021 / 1,102 | Mistral |
| 14 | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | 11,119 | 990 | 2,322 | 5,546 / 3,392 / 2,065 / 78 | Qwen3 |
| 15 | [Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) | 10,660 | 1,603 | 1,523 | 6,366 / 2,697 / 1,530 / 59 | Qwen2.5 |
| 16 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) | 10,563 | 224 | 1,310 | 9,464 / 690 / 404 / 5 | SmolLM2 |
| 17 | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) | 10,149 | 1,737 | 93 | 4,215 / 2,075 / 2,913 / 946 | Llama 3 |
| 18 | [HuggingFaceTB/SmolLM2-360M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct) | 10,070 | 479 | 1,261 | 9,286 / 453 / 326 / 5 | SmolLM2 |
| 19 | [google/gemma-7b](https://huggingface.co/google/gemma-7b) | 9,863 | 9,589 | 9 | 461 / 9,296 / 98 / 8 | Gemma 1 |
| 20 | [Qwen/Qwen3.5-9B-Base](https://huggingface.co/Qwen/Qwen3.5-9B-Base) | 9,473 | 903 | 4,519 | 3,833 / 2,048 / 3,416 / 160 | Qwen3.5 |
| 21 | [Qwen/Qwen2.5-3B](https://huggingface.co/Qwen/Qwen2.5-3B) | 9,273 | 1,174 | 1,185 | 4,163 / 3,406 / 1,640 / 63 | Qwen2.5 |
| 22 | [HuggingFaceTB/SmolVLM-500M-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct) | 9,234 | 96 | 1,084 | 8,983 / 181 / 70 / 0 | SmolLM2 |
| 23 | [HuggingFaceTB/SmolVLM2-500M-Video-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM2-500M-Video-Instruct) | 9,129 | 152 | 1,068 | 8,948 / 148 / 33 / 0 | SmolLM2 |
| 24 | [Qwen/Qwen3.5-4B-Base](https://huggingface.co/Qwen/Qwen3.5-4B-Base) | 9,041 | 798 | 5,459 | 3,709 / 2,467 / 2,772 / 76 | Qwen3.5 |
| 25 | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 9,022 | 5,971 | 1,692 | 4,062 / 3,129 / 1,719 / 74 | Qwen3 |

## Hot right now: new descendants in the last 90 days

[Full top 500 →](docs/tables/models_90d.md)

| # | Model | Descendants | Direct | Last 90d | Finetune / adapter / quantized / merge | Family |
|---:|---|---:|---:|---:|---|---|
| 1 | [Qwen/Qwen3.5-4B-Base](https://huggingface.co/Qwen/Qwen3.5-4B-Base) | 9,041 | 798 | 5,459 | 3,709 / 2,467 / 2,772 / 76 | Qwen3.5 |
| 2 | [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | 5,339 | 3,067 | 5,339 | 1,081 / 412 / 3,751 / 85 | qwen4 |
| 3 | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | 8,252 | 4,089 | 4,941 | 1,916 / 817 / 5,379 / 102 | Qwen3.8 |
| 4 | [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) | 7,927 | 4,952 | 4,716 | 3,024 / 2,243 / 2,572 / 71 | Qwen3.5 |
| 5 | [Qwen/Qwen3.5-9B-Base](https://huggingface.co/Qwen/Qwen3.5-9B-Base) | 9,473 | 903 | 4,519 | 3,833 / 2,048 / 3,416 / 160 | Qwen3.5 |
| 6 | [Qwen/Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B) | 8,142 | 4,426 | 4,198 | 2,930 / 1,907 / 3,134 / 155 | Qwen3.5 |
| 7 | [Qwen/Qwen3.5-0.8B-Base](https://huggingface.co/Qwen/Qwen3.5-0.8B-Base) | 4,968 | 398 | 3,179 | 2,128 / 1,293 / 1,525 / 20 | Qwen3.5 |
| 8 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) | 24,249 | 2,051 | 2,796 | 12,872 / 7,260 / 3,622 / 493 | Qwen2.5 |
| 9 | [Qwen/Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B) | 4,293 | 2,903 | 2,780 | 1,835 / 1,175 / 1,263 / 18 | Qwen3.5 |
| 10 | [Qwen/Qwen2.5-1.5B](https://huggingface.co/Qwen/Qwen2.5-1.5B) | 12,569 | 1,136 | 2,394 | 5,642 / 4,712 / 2,058 / 157 | Qwen2.5 |
| 11 | [Qwen/Qwen3.5-2B-Base](https://huggingface.co/Qwen/Qwen3.5-2B-Base) | 4,088 | 273 | 2,371 | 1,691 / 1,147 / 1,226 / 17 | Qwen3.5 |
| 12 | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | 11,119 | 990 | 2,322 | 5,546 / 3,392 / 2,065 / 78 | Qwen3 |
| 13 | [Qwen/Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B) | 3,654 | 2,393 | 2,112 | 1,466 / 1,065 / 1,100 / 16 | Qwen3.5 |
| 14 | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 15,565 | 7,260 | 1,961 | 9,209 / 4,282 / 1,734 / 338 | Qwen2.5 |
| 15 | [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | 1,910 | 42 | 1,908 | 434 / 376 / 1,074 / 16 | inkling-2 |
| 16 | [Qwen/Qwen3-0.6B-Base](https://huggingface.co/Qwen/Qwen3-0.6B-Base) | 7,740 | 1,114 | 1,878 | 4,203 / 1,361 / 2,109 / 57 | Qwen3 |
| 17 | [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | 1,862 | 1,243 | 1,860 | 416 / 364 / 1,056 / 16 | inkling-2 |
| 18 | [Qwen/Qwen3-1.7B-Base](https://huggingface.co/Qwen/Qwen3-1.7B-Base) | 6,304 | 805 | 1,824 | 3,167 / 1,550 / 1,491 / 19 | Qwen3 |
| 19 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) | 12,121 | 9,633 | 1,823 | 3,794 / 6,812 / 1,285 / 86 | Qwen3 |
| 20 | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 9,022 | 5,971 | 1,692 | 4,062 / 3,129 / 1,719 / 74 | Qwen3 |
| 21 | [Qwen/Qwen3-4B-Base](https://huggingface.co/Qwen/Qwen3-4B-Base) | 7,839 | 899 | 1,655 | 3,909 / 1,990 / 1,825 / 85 | Qwen3 |
| 22 | [google/gemma-4-E4B](https://huggingface.co/google/gemma-4-E4B) | 3,651 | 287 | 1,591 | 1,224 / 941 / 1,465 / 16 | Gemma 4 |
| 23 | [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) | 6,993 | 4,915 | 1,563 | 3,149 / 2,680 / 1,055 / 109 | Qwen2.5 |
| 24 | [Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) | 10,660 | 1,603 | 1,523 | 6,366 / 2,697 / 1,530 / 59 | Qwen2.5 |
| 25 | [Qwen/Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B) | 5,131 | 3,528 | 1,486 | 2,332 / 1,397 / 1,311 / 14 | Qwen3 |

## Finetunes only

Adapters and quantizations inflate the all-time table (tens of thousands of auto-generated LoRAs sit on a few small bases). This view counts descendants whose own relation to their parent is `finetune`. [Full top 500 →](docs/tables/models_finetune.md)

| # | Model | Descendants | Direct | Last 90d | Finetune / adapter / quantized / merge | Family |
|---:|---|---:|---:|---:|---|---|
| 1 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) | 14,696 | 14,309 | 693 | 14,105 / 415 / 175 / 1 | DistilBERT |
| 2 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) | 24,249 | 2,051 | 2,796 | 12,872 / 7,260 / 3,622 / 493 | Qwen2.5 |
| 3 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) | 21,998 | 3,256 | 1,260 | 9,649 / 6,303 / 5,208 / 831 | Llama 3.1 |
| 4 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) | 10,563 | 224 | 1,310 | 9,464 / 690 / 404 / 5 | SmolLM2 |
| 5 | [HuggingFaceTB/SmolLM2-360M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct) | 10,070 | 479 | 1,261 | 9,286 / 453 / 326 / 5 | SmolLM2 |
| 6 | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 15,565 | 7,260 | 1,961 | 9,209 / 4,282 / 1,734 / 338 | Qwen2.5 |
| 7 | [HuggingFaceTB/SmolVLM-500M-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct) | 9,234 | 96 | 1,084 | 8,983 / 181 / 70 / 0 | SmolLM2 |
| 8 | [HuggingFaceTB/SmolVLM2-500M-Video-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM2-500M-Video-Instruct) | 9,129 | 152 | 1,068 | 8,948 / 148 / 33 / 0 | SmolLM2 |
| 9 | [lerobot/smolvla_base](https://huggingface.co/lerobot/smolvla_base) | 8,972 | 8,852 | 1,037 | 8,833 / 130 / 9 / 0 | SmolLM2 |
| 10 | [google-bert/bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) | 7,791 | 7,544 | 413 | 7,539 / 152 / 93 / 7 | BERT |
| 11 | [meta-llama/Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | 15,539 | 7,648 | 1,075 | 6,978 / 4,224 / 3,633 / 697 | Llama 3.1 |
| 12 | [Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) | 10,660 | 1,603 | 1,523 | 6,366 / 2,697 / 1,530 / 59 | Qwen2.5 |
| 13 | [Qwen/Qwen2.5-1.5B](https://huggingface.co/Qwen/Qwen2.5-1.5B) | 12,569 | 1,136 | 2,394 | 5,642 / 4,712 / 2,058 / 157 | Qwen2.5 |
| 14 | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | 11,119 | 990 | 2,322 | 5,546 / 3,392 / 2,065 / 78 | Qwen3 |
| 15 | [unsloth/Qwen2.5-7B-Instruct](https://huggingface.co/unsloth/Qwen2.5-7B-Instruct) | 5,959 | 5,908 | 757 | 5,123 / 797 / 37 / 2 | Qwen2.5 |
| 16 | [FacebookAI/xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base) | 4,977 | 4,601 | 293 | 4,747 / 83 / 146 / 0 | XLM-RoBERTa |
| 17 | [meta-llama/Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) | 8,250 | 4,231 | 1,080 | 4,607 / 1,704 / 1,824 / 110 | Llama 3.2 |
| 18 | [google/gemma-3-4b-pt](https://huggingface.co/google/gemma-3-4b-pt) | 7,175 | 436 | 686 | 4,589 / 1,297 / 1,274 / 15 | Gemma 3 |
| 19 | [openai/whisper-small](https://huggingface.co/openai/whisper-small) | 5,045 | 4,644 | 447 | 4,240 / 403 / 402 / 0 | Whisper |
| 20 | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) | 10,149 | 1,737 | 93 | 4,215 / 2,075 / 2,913 / 946 | Llama 3 |
| 21 | [Qwen/Qwen3-0.6B-Base](https://huggingface.co/Qwen/Qwen3-0.6B-Base) | 7,740 | 1,114 | 1,878 | 4,203 / 1,361 / 2,109 / 57 | Qwen3 |
| 22 | [Qwen/Qwen2.5-3B](https://huggingface.co/Qwen/Qwen2.5-3B) | 9,273 | 1,174 | 1,185 | 4,163 / 3,406 / 1,640 / 63 | Qwen2.5 |
| 23 | [aubmindlab/bert-base-arabertv02](https://huggingface.co/aubmindlab/bert-base-arabertv02) | 4,128 | 4,070 | 24 | 4,114 / 5 / 9 / 0 | BERT |
| 24 | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 9,022 | 5,971 | 1,692 | 4,062 / 3,129 / 1,719 / 74 | Qwen3 |
| 25 | [Qwen/Qwen3-4B-Base](https://huggingface.co/Qwen/Qwen3-4B-Base) | 7,839 | 899 | 1,655 | 3,909 / 1,990 / 1,825 / 85 | Qwen3 |

## Families

Roots grouped by series name across organizations (so `unsloth/Llama-3.1-8B` re-uploads count toward Llama 3.1). Grouping is a heuristic with hand overrides in [`data/families.yaml`](data/families.yaml); PRs welcome. [Full table →](docs/tables/families.md)

<a href="assets/monthly.svg"><img src="assets/monthly.svg" alt="New derivatives per month for the top families" width="100%"/></a>

| # | Family | Descendants | Last 90d | Roots | Finetune / adapter / quantized / merge | Biggest root |
|---:|---|---:|---:|---:|---|---|
| 1 | **Qwen2.5** | 75,825 | 9,195 | 734 | 36,605 / 22,029 / 15,668 / 1,507 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) |
| 2 | **Qwen1.5** | 71,029 | 15 | 45 | 223 / 70,432 / 358 / 16 | [Qwen/Qwen1.5-0.5B](https://huggingface.co/Qwen/Qwen1.5-0.5B) |
| 3 | **Qwen3** | 62,507 | 12,167 | 688 | 27,315 / 19,608 / 14,795 / 450 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) |
| 4 | **FLUX.1** | 44,125 | 227 | 16 | 802 / 43,101 / 205 / 17 | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) |
| 5 | **Gemma 1** | 37,086 | 64 | 185 | 1,752 / 34,367 / 900 / 67 | [google/gemma-2b](https://huggingface.co/google/gemma-2b) |
| 6 | **Mistral** | 36,341 | 884 | 596 | 10,620 / 11,309 / 11,735 / 2,658 | [mistralai/Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) |
| 7 | **Qwen3.5** | 31,865 | 16,425 | 180 | 12,612 / 7,528 / 11,328 / 339 | [Qwen/Qwen3.5-9B-Base](https://huggingface.co/Qwen/Qwen3.5-9B-Base) |
| 8 | **Llama 3.1** | 28,638 | 1,385 | 237 | 11,178 / 7,198 / 8,334 / 1,919 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) |
| 9 | **Llama 3** | 24,187 | 388 | 547 | 8,138 / 5,881 / 7,733 / 2,435 | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) |
| 10 | **BERT** | 24,000 | 1,101 | 310 | 23,030 / 571 / 391 / 8 | [google-bert/bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) |
| 11 | **Llama 3.2** | 22,220 | 1,675 | 515 | 10,596 / 5,835 / 5,227 / 556 | [meta-llama/Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) |
| 12 | **Gemma 3** | 19,299 | 1,728 | 150 | 10,767 / 3,653 / 4,658 / 220 | [google/gemma-3-4b-pt](https://huggingface.co/google/gemma-3-4b-pt) |
| 13 | **Stable Diffusion** | 18,319 | 656 | 32 | 3,460 / 14,648 / 132 / 79 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) |
| 14 | **Whisper** | 16,927 | 2,069 | 221 | 12,308 / 2,456 / 2,154 / 7 | [openai/whisper-small](https://huggingface.co/openai/whisper-small) |
| 15 | **DistilBERT** | 16,353 | 794 | 81 | 15,506 / 515 / 331 / 1 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) |
| 16 | **Gemma 4** | 16,074 | 6,661 | 226 | 4,903 / 2,909 / 7,958 / 267 | [google/gemma-4-E4B](https://huggingface.co/google/gemma-4-E4B) |
| 17 | **SmolLM2** | 14,872 | 1,892 | 63 | 11,735 / 1,791 / 1,328 / 18 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) |
| 18 | **Gemma 2** | 12,500 | 341 | 230 | 5,176 / 3,260 / 3,130 / 934 | [google/gemma-2-9b](https://huggingface.co/google/gemma-2-9b) |
| 19 | **Llama 2** | 11,801 | 365 | 414 | 3,083 / 7,113 / 1,392 / 213 | [meta-llama/Llama-2-7b-hf](https://huggingface.co/meta-llama/Llama-2-7b-hf) |
| 20 | **Qwen2** | 10,854 | 177 | 165 | 3,212 / 6,059 / 1,503 / 80 | [Qwen/Qwen2-0.5B](https://huggingface.co/Qwen/Qwen2-0.5B) |
| 21 | **Qwen3.8** | 10,388 | 6,472 | 87 | 2,296 / 858 / 7,036 / 155 | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) |
| 22 | **DeepSeek-R1** | 9,361 | 803 | 134 | 3,017 / 1,732 / 3,757 / 851 | [deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) |
| 23 | **Qwen3.6** | 6,775 | 1,463 | 59 | 1,372 / 1,292 / 3,964 / 95 | [Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) |
| 24 | **XLM-RoBERTa** | 6,735 | 495 | 50 | 6,357 / 154 / 223 / 0 | [FacebookAI/xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base) |
| 25 | **ViT** | 6,271 | 219 | 90 | 5,338 / 755 / 178 / 0 | [google/vit-base-patch16-224-in21k](https://huggingface.co/google/vit-base-patch16-224-in21k) |

## Organizations

Descendants of every root owned by the organization, deduplicated. [Full table →](docs/tables/orgs.md)

| # | Organization | Descendants of its roots | Last 90d | Roots | Biggest root |
|---:|---|---:|---:|---:|---|
| 1 | [Qwen](https://huggingface.co/Qwen) | 273,312 | 52,821 | 151 | [Qwen/Qwen1.5-0.5B](https://huggingface.co/Qwen/Qwen1.5-0.5B) |
| 2 | [google](https://huggingface.co/google) | 99,686 | 11,134 | 348 | [google/gemma-2b](https://huggingface.co/google/gemma-2b) |
| 3 | [meta-llama](https://huggingface.co/meta-llama) | 70,434 | 3,682 | 51 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) |
| 4 | [black-forest-labs](https://huggingface.co/black-forest-labs) | 46,450 | 850 | 21 | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) |
| 5 | [mistralai](https://huggingface.co/mistralai) | 33,982 | 2,410 | 37 | [mistralai/Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) |
| 6 | [unsloth](https://huggingface.co/unsloth) | 24,087 | 180 | 275 | [unsloth/llama-3-8b-Instruct-bnb-4bit](https://huggingface.co/unsloth/llama-3-8b-Instruct-bnb-4bit) |
| 7 | [microsoft](https://huggingface.co/microsoft) | 23,197 | 1,366 | 262 | [microsoft/Phi-3-mini-4k-instruct](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct) |
| 8 | [openai](https://huggingface.co/openai) | 21,037 | 2,630 | 21 | [openai/whisper-small](https://huggingface.co/openai/whisper-small) |
| 9 | [facebook](https://huggingface.co/facebook) | 19,143 | 1,882 | 545 | [facebook/wav2vec2-base](https://huggingface.co/facebook/wav2vec2-base) |
| 10 | [distilbert](https://huggingface.co/distilbert) | 18,743 | 896 | 9 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) |
| 11 | [HuggingFaceTB](https://huggingface.co/HuggingFaceTB) | 17,732 | 2,195 | 29 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) |
| 12 | [deepseek-ai](https://huggingface.co/deepseek-ai) | 15,775 | 2,479 | 81 | [deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) |
| 13 | [stabilityai](https://huggingface.co/stabilityai) | 15,470 | 422 | 73 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) |
| 14 | [google-bert](https://huggingface.co/google-bert) | 15,151 | 573 | 12 | [google-bert/bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) |
| 15 | [FacebookAI](https://huggingface.co/FacebookAI) | 10,619 | 677 | 19 | [FacebookAI/xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base) |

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
- **Ghost parents.** 5,560 referenced bases are no longer public. They stay in the tree, marked †.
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

*Generated 2026-12-26.*
