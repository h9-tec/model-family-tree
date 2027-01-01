<div align="center">

<a href="https://h9-tec.github.io/model-family-tree/galaxy.html"><img src="assets/galaxy.jpg" alt="The Model Galaxy: every Hugging Face model with an ancestor or a descendant, as one zoomable map. Families are clusters, base models are stars, derivatives are the dots around them." width="100%"/></a>

**[Fly through the Model Galaxy →](https://h9-tec.github.io/model-family-tree/galaxy.html)** · 1,060,818 models in one zoomable WebGL map · **[Explorer →](https://h9-tec.github.io/model-family-tree/)** · search any model, walk its pedigree, share a link.

# Open Model Family Tree

**Every model on the Hugging Face Hub, its ancestry, and a leaderboard of the base models the ecosystem actually builds on. Rebuilt nightly.**

![Models](https://img.shields.io/badge/models-3380k-0A7E8C)
![Links](https://img.shields.io/badge/parent%20links-1063k-0A7E8C)
![Updated](https://img.shields.io/badge/updated-2027--01--01-555)
[![Stars](https://img.shields.io/github/stars/h9-tec/model-family-tree?style=flat)](https://github.com/h9-tec/model-family-tree/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

**3,380,858** models · **1,010,136** declare a base model (30%) · **1,063,290** parent links · **101,390** models have descendants · **49,555** roots in **26,688** families

The most built-on model on the Hub is **[black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev)** with **43,632** descendants. In the last 90 days it is **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** with **6,056** new ones. The biggest family is **Qwen2.5** (76,363).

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
| **[Galaxy](https://h9-tec.github.io/model-family-tree/galaxy.html)** | Every model that has an ancestor or a descendant (1,060,818 points) in one WebGL map. Families are circle-packed clusters, base models are stars, each derivative is a dot colored by relation and sized by downloads. Scroll to zoom from the whole Hub down to one model, click any dot. |
| **[Explorer](https://h9-tec.github.io/model-family-tree/)** | Type any model id. Its pedigree is drawn as a radial tree: every ancestor path fans out to the left (merges show all parents), the most downloaded descendants to the right, unfoldable level by level, live from the Hub. |
| **[Leaderboard](https://h9-tec.github.io/model-family-tree/#board:all)** | All 101,390 models with descendants, sortable and filterable, plus the curated views below. |

<a href="assets/families.svg"><img src="assets/families.svg" alt="Cumulative descendants per model family over the last 24 months" width="100%"/></a>

## Most-descended base models

Unique descendants of every kind: finetunes, adapters (LoRA), quantizations and merges, each counted once however many paths reach it. † marks a base that was deleted or made private but is still referenced. [Full top 500 →](docs/tables/models_all_time.md)

| # | Model | Descendants | Direct | Last 90d | Finetune / adapter / quantized / merge | Family |
|---:|---|---:|---:|---:|---|---|
| 1 | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) | 43,632 | 43,346 | 193 | 703 / 42,774 / 139 / 16 | FLUX.1 |
| 2 | [Qwen/Qwen1.5-0.5B](https://huggingface.co/Qwen/Qwen1.5-0.5B) | 32,559 | 32,531 | 0 | 40 / 32,473 / 44 / 2 | Qwen1.5 |
| 3 | [Qwen/Qwen1.5-1.8B](https://huggingface.co/Qwen/Qwen1.5-1.8B) | 30,657 | 30,627 | 2 | 36 / 30,590 / 29 / 2 | Qwen1.5 |
| 4 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) | 24,393 | 2,055 | 2,761 | 12,941 / 7,310 / 3,652 / 488 | Qwen2.5 |
| 5 | [google/gemma-2b](https://huggingface.co/google/gemma-2b) | 24,118 | 24,040 | 9 | 312 / 23,704 / 92 / 10 | Gemma 1 |
| 6 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) | 22,118 | 3,297 | 1,148 | 9,735 / 6,326 / 5,217 / 833 | Llama 3.1 |
| 7 | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 15,635 | 7,314 | 1,912 | 9,236 / 4,314 / 1,747 / 336 | Qwen2.5 |
| 8 | [meta-llama/Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | 15,601 | 7,695 | 949 | 7,019 / 4,242 / 3,634 / 699 | Llama 3.1 |
| 9 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) | 14,738 | 14,351 | 644 | 14,140 / 416 / 181 / 1 | DistilBERT |
| 10 | [Qwen/Qwen2.5-1.5B](https://huggingface.co/Qwen/Qwen2.5-1.5B) | 12,717 | 1,145 | 2,414 | 5,686 / 4,779 / 2,093 / 159 | Qwen2.5 |
| 11 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) | 12,214 | 9,687 | 1,838 | 3,827 / 6,837 / 1,320 / 86 | Qwen3 |
| 12 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | 11,693 | 11,203 | 293 | 1,435 / 10,140 / 63 / 55 | Stable Diffusion |
| 13 | [mistralai/Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) | 11,319 | 3,783 | 92 | 2,996 / 5,185 / 2,028 / 1,095 | Mistral |
| 14 | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | 11,280 | 1,010 | 2,304 | 5,572 / 3,455 / 2,106 / 78 | Qwen3 |
| 15 | [Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) | 10,803 | 1,666 | 1,603 | 6,424 / 2,741 / 1,571 / 59 | Qwen2.5 |
| 16 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) | 10,623 | 230 | 1,300 | 9,515 / 688 / 415 / 5 | SmolLM2 |
| 17 | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) | 10,168 | 1,741 | 104 | 4,239 / 2,079 / 2,914 / 936 | Llama 3 |
| 18 | [HuggingFaceTB/SmolLM2-360M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct) | 10,122 | 485 | 1,247 | 9,330 / 451 / 336 / 5 | SmolLM2 |
| 19 | [google/gemma-7b](https://huggingface.co/google/gemma-7b) | 9,863 | 9,589 | 9 | 461 / 9,296 / 98 / 8 | Gemma 1 |
| 20 | [Qwen/Qwen3.5-9B-Base](https://huggingface.co/Qwen/Qwen3.5-9B-Base) | 9,824 | 921 | 4,637 | 3,934 / 2,119 / 3,594 / 159 | Qwen3.5 |
| 21 | [Qwen/Qwen3.5-4B-Base](https://huggingface.co/Qwen/Qwen3.5-4B-Base) | 9,586 | 855 | 5,788 | 3,942 / 2,550 / 2,992 / 79 | Qwen3.5 |
| 22 | [Qwen/Qwen2.5-3B](https://huggingface.co/Qwen/Qwen2.5-3B) | 9,351 | 1,174 | 1,192 | 4,198 / 3,439 / 1,651 / 62 | Qwen2.5 |
| 23 | [HuggingFaceTB/SmolVLM-500M-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct) | 9,286 | 98 | 1,072 | 9,027 / 182 / 77 / 0 | SmolLM2 |
| 24 | [HuggingFaceTB/SmolVLM2-500M-Video-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM2-500M-Video-Instruct) | 9,178 | 156 | 1,056 | 8,991 / 148 / 39 / 0 | SmolLM2 |
| 25 | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 9,150 | 6,074 | 1,669 | 4,080 / 3,185 / 1,742 / 74 | Qwen3 |

## Hot right now: new descendants in the last 90 days

[Full top 500 →](docs/tables/models_90d.md)

| # | Model | Descendants | Direct | Last 90d | Finetune / adapter / quantized / merge | Family |
|---:|---|---:|---:|---:|---|---|
| 1 | [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | 6,056 | 3,426 | 6,056 | 1,235 / 468 / 4,241 / 99 | qwen4 |
| 2 | [Qwen/Qwen3.5-4B-Base](https://huggingface.co/Qwen/Qwen3.5-4B-Base) | 9,586 | 855 | 5,788 | 3,942 / 2,550 / 2,992 / 79 | Qwen3.5 |
| 3 | [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) | 8,400 | 5,252 | 5,003 | 3,191 / 2,323 / 2,789 / 74 | Qwen3.5 |
| 4 | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | 8,449 | 4,176 | 4,766 | 1,944 / 843 / 5,505 / 106 | Qwen3.8 |
| 5 | [Qwen/Qwen3.5-9B-Base](https://huggingface.co/Qwen/Qwen3.5-9B-Base) | 9,824 | 921 | 4,637 | 3,934 / 2,119 / 3,594 / 159 | Qwen3.5 |
| 6 | [Qwen/Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B) | 8,463 | 4,594 | 4,305 | 3,020 / 1,972 / 3,298 / 155 | Qwen3.5 |
| 7 | [Qwen/Qwen3.5-0.8B-Base](https://huggingface.co/Qwen/Qwen3.5-0.8B-Base) | 5,148 | 409 | 3,255 | 2,192 / 1,320 / 1,611 / 22 | Qwen3.5 |
| 8 | [Qwen/Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B) | 4,454 | 3,002 | 2,863 | 1,892 / 1,201 / 1,338 / 20 | Qwen3.5 |
| 9 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) | 24,393 | 2,055 | 2,761 | 12,941 / 7,310 / 3,652 / 488 | Qwen2.5 |
| 10 | [Qwen/Qwen3.5-2B-Base](https://huggingface.co/Qwen/Qwen3.5-2B-Base) | 4,269 | 283 | 2,458 | 1,768 / 1,167 / 1,309 / 18 | Qwen3.5 |
| 11 | [Qwen/Qwen2.5-1.5B](https://huggingface.co/Qwen/Qwen2.5-1.5B) | 12,717 | 1,145 | 2,414 | 5,686 / 4,779 / 2,093 / 159 | Qwen2.5 |
| 12 | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | 11,280 | 1,010 | 2,304 | 5,572 / 3,455 / 2,106 / 78 | Qwen3 |
| 13 | [Qwen/Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B) | 3,812 | 2,483 | 2,201 | 1,532 / 1,080 / 1,176 / 17 | Qwen3.5 |
| 14 | [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | 2,031 | 43 | 2,029 | 451 / 414 / 1,136 / 17 | inkling-2 |
| 15 | [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | 1,982 | 1,334 | 1,980 | 433 / 402 / 1,117 / 17 | inkling-2 |
| 16 | [Qwen/Qwen3-0.6B-Base](https://huggingface.co/Qwen/Qwen3-0.6B-Base) | 7,930 | 1,133 | 1,976 | 4,286 / 1,385 / 2,191 / 57 | Qwen3 |
| 17 | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 15,635 | 7,314 | 1,912 | 9,236 / 4,314 / 1,747 / 336 | Qwen2.5 |
| 18 | [Qwen/Qwen3-1.7B-Base](https://huggingface.co/Qwen/Qwen3-1.7B-Base) | 6,433 | 817 | 1,864 | 3,222 / 1,579 / 1,535 / 19 | Qwen3 |
| 19 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) | 12,214 | 9,687 | 1,838 | 3,827 / 6,837 / 1,320 / 86 | Qwen3 |
| 20 | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 9,150 | 6,074 | 1,669 | 4,080 / 3,185 / 1,742 / 74 | Qwen3 |
| 21 | [Qwen/Qwen3-4B-Base](https://huggingface.co/Qwen/Qwen3-4B-Base) | 7,974 | 910 | 1,645 | 3,962 / 2,022 / 1,859 / 83 | Qwen3 |
| 22 | [google/gemma-4-E4B](https://huggingface.co/google/gemma-4-E4B) | 3,757 | 293 | 1,606 | 1,248 / 960 / 1,527 / 16 | Gemma 4 |
| 23 | [Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) | 10,803 | 1,666 | 1,603 | 6,424 / 2,741 / 1,571 / 59 | Qwen2.5 |
| 24 | [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) | 7,090 | 4,995 | 1,561 | 3,181 / 2,724 / 1,077 / 108 | Qwen2.5 |
| 25 | [Qwen/Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B) | 5,240 | 3,611 | 1,523 | 2,376 / 1,421 / 1,351 / 14 | Qwen3 |

## Finetunes only

Adapters and quantizations inflate the all-time table (tens of thousands of auto-generated LoRAs sit on a few small bases). This view counts descendants whose own relation to their parent is `finetune`. [Full top 500 →](docs/tables/models_finetune.md)

| # | Model | Descendants | Direct | Last 90d | Finetune / adapter / quantized / merge | Family |
|---:|---|---:|---:|---:|---|---|
| 1 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) | 14,738 | 14,351 | 644 | 14,140 / 416 / 181 / 1 | DistilBERT |
| 2 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) | 24,393 | 2,055 | 2,761 | 12,941 / 7,310 / 3,652 / 488 | Qwen2.5 |
| 3 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) | 22,118 | 3,297 | 1,148 | 9,735 / 6,326 / 5,217 / 833 | Llama 3.1 |
| 4 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) | 10,623 | 230 | 1,300 | 9,515 / 688 / 415 / 5 | SmolLM2 |
| 5 | [HuggingFaceTB/SmolLM2-360M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct) | 10,122 | 485 | 1,247 | 9,330 / 451 / 336 / 5 | SmolLM2 |
| 6 | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 15,635 | 7,314 | 1,912 | 9,236 / 4,314 / 1,747 / 336 | Qwen2.5 |
| 7 | [HuggingFaceTB/SmolVLM-500M-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct) | 9,286 | 98 | 1,072 | 9,027 / 182 / 77 / 0 | SmolLM2 |
| 8 | [HuggingFaceTB/SmolVLM2-500M-Video-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM2-500M-Video-Instruct) | 9,178 | 156 | 1,056 | 8,991 / 148 / 39 / 0 | SmolLM2 |
| 9 | [lerobot/smolvla_base](https://huggingface.co/lerobot/smolvla_base) | 9,017 | 8,894 | 1,022 | 8,876 / 130 / 11 / 0 | SmolLM2 |
| 10 | [google-bert/bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) | 7,805 | 7,558 | 381 | 7,544 / 157 / 97 / 7 | BERT |
| 11 | [meta-llama/Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | 15,601 | 7,695 | 949 | 7,019 / 4,242 / 3,634 / 699 | Llama 3.1 |
| 12 | [Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) | 10,803 | 1,666 | 1,603 | 6,424 / 2,741 / 1,571 / 59 | Qwen2.5 |
| 13 | [Qwen/Qwen2.5-1.5B](https://huggingface.co/Qwen/Qwen2.5-1.5B) | 12,717 | 1,145 | 2,414 | 5,686 / 4,779 / 2,093 / 159 | Qwen2.5 |
| 14 | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | 11,280 | 1,010 | 2,304 | 5,572 / 3,455 / 2,106 / 78 | Qwen3 |
| 15 | [unsloth/Qwen2.5-7B-Instruct](https://huggingface.co/unsloth/Qwen2.5-7B-Instruct) | 5,960 | 5,909 | 741 | 5,123 / 798 / 37 / 2 | Qwen2.5 |
| 16 | [FacebookAI/xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base) | 4,982 | 4,607 | 288 | 4,749 / 85 / 147 / 0 | XLM-RoBERTa |
| 17 | [meta-llama/Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) | 8,297 | 4,238 | 1,109 | 4,653 / 1,709 / 1,822 / 108 | Llama 3.2 |
| 18 | [google/gemma-3-4b-pt](https://huggingface.co/google/gemma-3-4b-pt) | 7,197 | 436 | 654 | 4,599 / 1,295 / 1,288 / 15 | Gemma 3 |
| 19 | [Qwen/Qwen3-0.6B-Base](https://huggingface.co/Qwen/Qwen3-0.6B-Base) | 7,930 | 1,133 | 1,976 | 4,286 / 1,385 / 2,191 / 57 | Qwen3 |
| 20 | [openai/whisper-small](https://huggingface.co/openai/whisper-small) | 5,082 | 4,666 | 444 | 4,261 / 408 / 413 / 0 | Whisper |
| 21 | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) | 10,168 | 1,741 | 104 | 4,239 / 2,079 / 2,914 / 936 | Llama 3 |
| 22 | [Qwen/Qwen2.5-3B](https://huggingface.co/Qwen/Qwen2.5-3B) | 9,351 | 1,174 | 1,192 | 4,198 / 3,439 / 1,651 / 62 | Qwen2.5 |
| 23 | [aubmindlab/bert-base-arabertv02](https://huggingface.co/aubmindlab/bert-base-arabertv02) | 4,131 | 4,073 | 23 | 4,114 / 5 / 12 / 0 | BERT |
| 24 | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 9,150 | 6,074 | 1,669 | 4,080 / 3,185 / 1,742 / 74 | Qwen3 |
| 25 | [Qwen/Qwen3-4B-Base](https://huggingface.co/Qwen/Qwen3-4B-Base) | 7,974 | 910 | 1,645 | 3,962 / 2,022 / 1,859 / 83 | Qwen3 |

## Families

Roots grouped by series name across organizations (so `unsloth/Llama-3.1-8B` re-uploads count toward Llama 3.1). Grouping is a heuristic with hand overrides in [`data/families.yaml`](data/families.yaml); PRs welcome. [Full table →](docs/tables/families.md)

<a href="assets/monthly.svg"><img src="assets/monthly.svg" alt="New derivatives per month for the top families" width="100%"/></a>

| # | Family | Descendants | Last 90d | Roots | Finetune / adapter / quantized / merge | Biggest root |
|---:|---|---:|---:|---:|---|---|
| 1 | **Qwen2.5** | 76,363 | 9,289 | 733 | 36,882 / 22,238 / 15,743 / 1,484 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) |
| 2 | **Qwen1.5** | 71,027 | 14 | 45 | 223 / 70,431 / 357 / 16 | [Qwen/Qwen1.5-0.5B](https://huggingface.co/Qwen/Qwen1.5-0.5B) |
| 3 | **Qwen3** | 63,291 | 12,412 | 677 | 27,543 / 19,840 / 15,068 / 447 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) |
| 4 | **FLUX.1** | 44,104 | 225 | 16 | 801 / 43,081 / 205 / 17 | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) |
| 5 | **Gemma 1** | 37,088 | 64 | 185 | 1,752 / 34,368 / 901 / 67 | [google/gemma-2b](https://huggingface.co/google/gemma-2b) |
| 6 | **Mistral** | 36,369 | 885 | 594 | 10,642 / 11,321 / 11,741 / 2,646 | [mistralai/Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) |
| 7 | **Qwen3.5** | 33,141 | 17,067 | 184 | 13,090 / 7,737 / 11,903 / 340 | [Qwen/Qwen3.5-9B-Base](https://huggingface.co/Qwen/Qwen3.5-9B-Base) |
| 8 | **Llama 3.1** | 28,761 | 1,274 | 236 | 11,264 / 7,223 / 8,345 / 1,920 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) |
| 9 | **Llama 3** | 24,215 | 384 | 546 | 8,170 / 5,887 / 7,740 / 2,418 | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) |
| 10 | **BERT** | 24,094 | 1,132 | 312 | 23,094 / 576 / 416 / 8 | [google-bert/bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) |
| 11 | **Llama 3.2** | 22,218 | 1,674 | 511 | 10,647 / 5,841 / 5,196 / 528 | [meta-llama/Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) |
| 12 | **Gemma 3** | 19,397 | 1,687 | 147 | 10,843 / 3,649 / 4,687 / 217 | [google/gemma-3-4b-pt](https://huggingface.co/google/gemma-3-4b-pt) |
| 13 | **Stable Diffusion** | 18,354 | 677 | 32 | 3,473 / 14,667 / 135 / 79 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) |
| 14 | **Whisper** | 17,064 | 2,086 | 221 | 12,391 / 2,466 / 2,196 / 8 | [openai/whisper-small](https://huggingface.co/openai/whisper-small) |
| 15 | **Gemma 4** | 16,460 | 6,738 | 226 | 4,998 / 2,957 / 8,195 / 269 | [google/gemma-4-E4B](https://huggingface.co/google/gemma-4-E4B) |
| 16 | **DistilBERT** | 16,411 | 760 | 80 | 15,548 / 516 / 346 / 1 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) |
| 17 | **SmolLM2** | 15,006 | 1,947 | 64 | 11,809 / 1,812 / 1,367 / 18 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) |
| 18 | **Gemma 2** | 12,518 | 334 | 229 | 5,191 / 3,255 / 3,141 / 931 | [google/gemma-2-9b](https://huggingface.co/google/gemma-2-9b) |
| 19 | **Llama 2** | 11,802 | 337 | 412 | 3,091 / 7,103 / 1,395 / 213 | [meta-llama/Llama-2-7b-hf](https://huggingface.co/meta-llama/Llama-2-7b-hf) |
| 20 | **Qwen2** | 10,857 | 168 | 163 | 3,219 / 6,060 / 1,501 / 77 | [Qwen/Qwen2-0.5B](https://huggingface.co/Qwen/Qwen2-0.5B) |
| 21 | **Qwen3.8** | 10,635 | 6,264 | 84 | 2,326 / 886 / 7,207 / 159 | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) |
| 22 | **DeepSeek-R1** | 9,388 | 778 | 132 | 3,027 / 1,737 / 3,764 / 856 | [deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) |
| 23 | **Qwen3.6** | 6,952 | 1,493 | 47 | 1,387 / 1,370 / 4,041 / 100 | [Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) |
| 24 | **XLM-RoBERTa** | 6,743 | 486 | 50 | 6,362 / 156 / 224 / 0 | [FacebookAI/xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base) |
| 25 | **ViT** | 6,326 | 262 | 90 | 5,389 / 757 / 180 / 0 | [google/vit-base-patch16-224-in21k](https://huggingface.co/google/vit-base-patch16-224-in21k) |

## Organizations

Descendants of every root owned by the organization, deduplicated. [Full table →](docs/tables/orgs.md)

| # | Organization | Descendants of its roots | Last 90d | Roots | Biggest root |
|---:|---|---:|---:|---:|---|
| 1 | [Qwen](https://huggingface.co/Qwen) | 277,401 | 54,379 | 151 | [Qwen/Qwen1.5-0.5B](https://huggingface.co/Qwen/Qwen1.5-0.5B) |
| 2 | [google](https://huggingface.co/google) | 100,381 | 11,243 | 364 | [google/gemma-2b](https://huggingface.co/google/gemma-2b) |
| 3 | [meta-llama](https://huggingface.co/meta-llama) | 70,648 | 3,544 | 51 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) |
| 4 | [black-forest-labs](https://huggingface.co/black-forest-labs) | 46,467 | 862 | 21 | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) |
| 5 | [mistralai](https://huggingface.co/mistralai) | 34,293 | 2,665 | 37 | [mistralai/Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) |
| 6 | [unsloth](https://huggingface.co/unsloth) | 24,119 | 167 | 275 | [unsloth/llama-3-8b-Instruct-bnb-4bit](https://huggingface.co/unsloth/llama-3-8b-Instruct-bnb-4bit) |
| 7 | [microsoft](https://huggingface.co/microsoft) | 23,306 | 1,442 | 263 | [microsoft/Phi-3-mini-4k-instruct](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct) |
| 8 | [openai](https://huggingface.co/openai) | 21,214 | 2,651 | 21 | [openai/whisper-small](https://huggingface.co/openai/whisper-small) |
| 9 | [facebook](https://huggingface.co/facebook) | 19,074 | 1,969 | 546 | [facebook/wav2vec2-base](https://huggingface.co/facebook/wav2vec2-base) |
| 10 | [distilbert](https://huggingface.co/distilbert) | 18,818 | 863 | 9 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) |
| 11 | [HuggingFaceTB](https://huggingface.co/HuggingFaceTB) | 17,889 | 2,258 | 29 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) |
| 12 | [deepseek-ai](https://huggingface.co/deepseek-ai) | 15,969 | 2,563 | 81 | [deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) |
| 13 | [stabilityai](https://huggingface.co/stabilityai) | 15,489 | 434 | 73 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) |
| 14 | [google-bert](https://huggingface.co/google-bert) | 15,202 | 569 | 12 | [google-bert/bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) |
| 15 | [FacebookAI](https://huggingface.co/FacebookAI) | 10,641 | 648 | 19 | [FacebookAI/xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base) |

## How it works

1. **Source.** The daily [`cfahlgren1/hub-stats`](https://huggingface.co/datasets/cfahlgren1/hub-stats) dump of the Hub's `/api/models` (Apache-2.0), which carries the `base_model` metadata model authors declare in their cards, plus the legacy `base_model:` tags as a fallback.
2. **Graph.** Child → parent edges with the declared relation (`finetune`, `adapter`, `quantized`, `merge`). Merges give a DAG, mis-tagged cards give the occasional cycle (79 nodes today); both are handled.
3. **Counts.** Descendant sets are built children-first and unioned, so every model is counted once per ancestor. `direct` is declared children; `total` is the whole subtree.
4. **Families.** Roots (models that declare no parent) are grouped by a series heuristic over the model name, with overrides in `data/families.yaml`.
5. **Galaxy layout.** Each root's subtree is a radial tree (depth rings sized by population, wedges by subtree size); roots are circle-packed inside their family and families into the galaxy, with a port of d3's front-chain packing. Positions ship as a 10 MB binary, ids load lazily in chunks.
6. **Refresh.** A GitHub Action rebuilds everything nightly, commits `dist/` and `README.md`, and attaches the full node and edge tables plus the galaxy data to the [`data-latest`](https://github.com/h9-tec/model-family-tree/releases/tag/data-latest) release, which the site reads.

### Caveats

- **Declared ancestry only.** 30% of models declare a base. Untagged re-uploads and GGUF conversions without metadata are invisible, so every number is a floor.
- **Activity, not quality.** A base with 30,000 adapters was mostly a tutorial default. Read the finetune-only and 90-day tables alongside the all-time one.
- **Ghost parents.** 5,207 referenced bases are no longer public. They stay in the tree, marked †.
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

*Generated 2027-01-01.*
