<div align="center">

<a href="https://h9-tec.github.io/model-family-tree/galaxy.html"><img src="assets/galaxy.jpg" alt="The Model Galaxy: every Hugging Face model with an ancestor or a descendant, as one zoomable map. Families are clusters, base models are stars, derivatives are the dots around them." width="100%"/></a>

**[Fly through the Model Galaxy →](https://h9-tec.github.io/model-family-tree/galaxy.html)** · 1,058,464 models in one zoomable WebGL map · **[Explorer →](https://h9-tec.github.io/model-family-tree/)** · search any model, walk its pedigree, share a link.

# Open Model Family Tree

**Every model on the Hugging Face Hub, its ancestry, and a leaderboard of the base models the ecosystem actually builds on. Rebuilt nightly.**

![Models](https://img.shields.io/badge/models-3373k-0A7E8C)
![Links](https://img.shields.io/badge/parent%20links-1061k-0A7E8C)
![Updated](https://img.shields.io/badge/updated-2026--12--30-555)
[![Stars](https://img.shields.io/github/stars/h9-tec/model-family-tree?style=flat)](https://github.com/h9-tec/model-family-tree/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

**3,373,494** models · **1,007,737** declare a base model (30%) · **1,061,162** parent links · **101,312** models have descendants · **49,718** roots in **26,733** families

The most built-on model on the Hub is **[black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev)** with **43,634** descendants. In the last 90 days it is **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** with **5,825** new ones. The biggest family is **Qwen2.5** (76,240).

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
| **[Galaxy](https://h9-tec.github.io/model-family-tree/galaxy.html)** | Every model that has an ancestor or a descendant (1,058,464 points) in one WebGL map. Families are circle-packed clusters, base models are stars, each derivative is a dot colored by relation and sized by downloads. Scroll to zoom from the whole Hub down to one model, click any dot. |
| **[Explorer](https://h9-tec.github.io/model-family-tree/)** | Type any model id. Its pedigree is drawn as a radial tree: every ancestor path fans out to the left (merges show all parents), the most downloaded descendants to the right, unfoldable level by level, live from the Hub. |
| **[Leaderboard](https://h9-tec.github.io/model-family-tree/#board:all)** | All 101,312 models with descendants, sortable and filterable, plus the curated views below. |

<a href="assets/families.svg"><img src="assets/families.svg" alt="Cumulative descendants per model family over the last 24 months" width="100%"/></a>

## Most-descended base models

Unique descendants of every kind: finetunes, adapters (LoRA), quantizations and merges, each counted once however many paths reach it. † marks a base that was deleted or made private but is still referenced. [Full top 500 →](docs/tables/models_all_time.md)

| # | Model | Descendants | Direct | Last 90d | Finetune / adapter / quantized / merge | Family |
|---:|---|---:|---:|---:|---|---|
| 1 | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) | 43,634 | 43,348 | 192 | 703 / 42,776 / 139 / 16 | FLUX.1 |
| 2 | [Qwen/Qwen1.5-0.5B](https://huggingface.co/Qwen/Qwen1.5-0.5B) | 32,558 | 32,531 | 0 | 39 / 32,473 / 44 / 2 | Qwen1.5 |
| 3 | [Qwen/Qwen1.5-1.8B](https://huggingface.co/Qwen/Qwen1.5-1.8B) | 30,657 | 30,627 | 2 | 36 / 30,590 / 29 / 2 | Qwen1.5 |
| 4 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) | 24,342 | 2,055 | 2,786 | 12,902 / 7,302 / 3,643 / 493 | Qwen2.5 |
| 5 | [google/gemma-2b](https://huggingface.co/google/gemma-2b) | 24,118 | 24,040 | 9 | 312 / 23,704 / 92 / 10 | Gemma 1 |
| 6 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) | 22,068 | 3,265 | 1,217 | 9,694 / 6,324 / 5,211 / 832 | Llama 3.1 |
| 7 | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 15,614 | 7,300 | 1,947 | 9,219 / 4,312 / 1,743 / 338 | Qwen2.5 |
| 8 | [meta-llama/Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | 15,589 | 7,673 | 1,022 | 7,012 / 4,240 / 3,632 / 698 | Llama 3.1 |
| 9 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) | 14,721 | 14,334 | 678 | 14,127 / 416 / 177 / 1 | DistilBERT |
| 10 | [Qwen/Qwen2.5-1.5B](https://huggingface.co/Qwen/Qwen2.5-1.5B) | 12,665 | 1,140 | 2,397 | 5,672 / 4,752 / 2,081 / 160 | Qwen2.5 |
| 11 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) | 12,181 | 9,666 | 1,843 | 3,813 / 6,828 / 1,310 / 86 | Qwen3 |
| 12 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | 11,687 | 11,196 | 286 | 1,438 / 10,134 / 60 / 55 | Stable Diffusion |
| 13 | [mistralai/Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) | 11,314 | 3,782 | 89 | 2,990 / 5,184 / 2,024 / 1,101 | Mistral |
| 14 | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | 11,213 | 994 | 2,274 | 5,577 / 3,432 / 2,086 / 78 | Qwen3 |
| 15 | [Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) | 10,768 | 1,657 | 1,579 | 6,416 / 2,731 / 1,554 / 59 | Qwen2.5 |
| 16 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) | 10,605 | 229 | 1,307 | 9,492 / 692 / 416 / 5 | SmolLM2 |
| 17 | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) | 10,164 | 1,742 | 103 | 4,225 / 2,079 / 2,914 / 946 | Llama 3 |
| 18 | [HuggingFaceTB/SmolLM2-360M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct) | 10,105 | 492 | 1,254 | 9,308 / 455 / 337 / 5 | SmolLM2 |
| 19 | [google/gemma-7b](https://huggingface.co/google/gemma-7b) | 9,863 | 9,589 | 9 | 461 / 9,296 / 98 / 8 | Gemma 1 |
| 20 | [Qwen/Qwen3.5-9B-Base](https://huggingface.co/Qwen/Qwen3.5-9B-Base) | 9,675 | 913 | 4,576 | 3,888 / 2,094 / 3,514 / 163 | Qwen3.5 |
| 21 | [Qwen/Qwen3.5-4B-Base](https://huggingface.co/Qwen/Qwen3.5-4B-Base) | 9,385 | 831 | 5,677 | 3,837 / 2,524 / 2,929 / 78 | Qwen3.5 |
| 22 | [Qwen/Qwen2.5-3B](https://huggingface.co/Qwen/Qwen2.5-3B) | 9,318 | 1,175 | 1,186 | 4,187 / 3,421 / 1,646 / 63 | Qwen2.5 |
| 23 | [HuggingFaceTB/SmolVLM-500M-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct) | 9,256 | 97 | 1,065 | 9,000 / 182 / 74 / 0 | SmolLM2 |
| 24 | [HuggingFaceTB/SmolVLM2-500M-Video-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM2-500M-Video-Instruct) | 9,150 | 153 | 1,050 | 8,965 / 148 / 37 / 0 | SmolLM2 |
| 25 | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 9,105 | 6,042 | 1,652 | 4,090 / 3,164 / 1,737 / 74 | Qwen3 |

## Hot right now: new descendants in the last 90 days

[Full top 500 →](docs/tables/models_90d.md)

| # | Model | Descendants | Direct | Last 90d | Finetune / adapter / quantized / merge | Family |
|---:|---|---:|---:|---:|---|---|
| 1 | [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | 5,825 | 3,296 | 5,825 | 1,192 / 446 / 4,080 / 96 | qwen4 |
| 2 | [Qwen/Qwen3.5-4B-Base](https://huggingface.co/Qwen/Qwen3.5-4B-Base) | 9,385 | 831 | 5,677 | 3,837 / 2,524 / 2,929 / 78 | Qwen3.5 |
| 3 | [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) | 8,231 | 5,138 | 4,913 | 3,115 / 2,298 / 2,728 / 73 | Qwen3.5 |
| 4 | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | 8,345 | 4,145 | 4,795 | 1,944 / 828 / 5,429 / 105 | Qwen3.8 |
| 5 | [Qwen/Qwen3.5-9B-Base](https://huggingface.co/Qwen/Qwen3.5-9B-Base) | 9,675 | 913 | 4,576 | 3,888 / 2,094 / 3,514 / 163 | Qwen3.5 |
| 6 | [Qwen/Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B) | 8,325 | 4,508 | 4,252 | 2,980 / 1,946 / 3,225 / 158 | Qwen3.5 |
| 7 | [Qwen/Qwen3.5-0.8B-Base](https://huggingface.co/Qwen/Qwen3.5-0.8B-Base) | 5,082 | 407 | 3,237 | 2,166 / 1,314 / 1,577 / 22 | Qwen3.5 |
| 8 | [Qwen/Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B) | 4,391 | 2,966 | 2,839 | 1,866 / 1,196 / 1,306 / 20 | Qwen3.5 |
| 9 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) | 24,342 | 2,055 | 2,786 | 12,902 / 7,302 / 3,643 / 493 | Qwen2.5 |
| 10 | [Qwen/Qwen3.5-2B-Base](https://huggingface.co/Qwen/Qwen3.5-2B-Base) | 4,215 | 282 | 2,447 | 1,741 / 1,164 / 1,285 / 18 | Qwen3.5 |
| 11 | [Qwen/Qwen2.5-1.5B](https://huggingface.co/Qwen/Qwen2.5-1.5B) | 12,665 | 1,140 | 2,397 | 5,672 / 4,752 / 2,081 / 160 | Qwen2.5 |
| 12 | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | 11,213 | 994 | 2,274 | 5,577 / 3,432 / 2,086 / 78 | Qwen3 |
| 13 | [Qwen/Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B) | 3,760 | 2,453 | 2,186 | 1,506 / 1,077 / 1,153 / 17 | Qwen3.5 |
| 14 | [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | 2,005 | 43 | 2,003 | 449 / 407 / 1,121 / 17 | inkling-2 |
| 15 | [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | 1,956 | 1,316 | 1,954 | 431 / 395 / 1,102 / 17 | inkling-2 |
| 16 | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 15,614 | 7,300 | 1,947 | 9,219 / 4,312 / 1,743 / 338 | Qwen2.5 |
| 17 | [Qwen/Qwen3-0.6B-Base](https://huggingface.co/Qwen/Qwen3-0.6B-Base) | 7,866 | 1,122 | 1,940 | 4,262 / 1,375 / 2,161 / 58 | Qwen3 |
| 18 | [Qwen/Qwen3-1.7B-Base](https://huggingface.co/Qwen/Qwen3-1.7B-Base) | 6,387 | 809 | 1,859 | 3,201 / 1,568 / 1,522 / 19 | Qwen3 |
| 19 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) | 12,181 | 9,666 | 1,843 | 3,813 / 6,828 / 1,310 / 86 | Qwen3 |
| 20 | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 9,105 | 6,042 | 1,652 | 4,090 / 3,164 / 1,737 / 74 | Qwen3 |
| 21 | [Qwen/Qwen3-4B-Base](https://huggingface.co/Qwen/Qwen3-4B-Base) | 7,921 | 900 | 1,613 | 3,946 / 2,012 / 1,845 / 85 | Qwen3 |
| 22 | [google/gemma-4-E4B](https://huggingface.co/google/gemma-4-E4B) | 3,705 | 291 | 1,589 | 1,237 / 950 / 1,496 / 16 | Gemma 4 |
| 23 | [Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) | 10,768 | 1,657 | 1,579 | 6,416 / 2,731 / 1,554 / 59 | Qwen2.5 |
| 24 | [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) | 7,053 | 4,964 | 1,542 | 3,170 / 2,703 / 1,071 / 109 | Qwen2.5 |
| 25 | [Qwen/Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B) | 5,206 | 3,590 | 1,522 | 2,362 / 1,412 / 1,341 / 14 | Qwen3 |

## Finetunes only

Adapters and quantizations inflate the all-time table (tens of thousands of auto-generated LoRAs sit on a few small bases). This view counts descendants whose own relation to their parent is `finetune`. [Full top 500 →](docs/tables/models_finetune.md)

| # | Model | Descendants | Direct | Last 90d | Finetune / adapter / quantized / merge | Family |
|---:|---|---:|---:|---:|---|---|
| 1 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) | 14,721 | 14,334 | 678 | 14,127 / 416 / 177 / 1 | DistilBERT |
| 2 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) | 24,342 | 2,055 | 2,786 | 12,902 / 7,302 / 3,643 / 493 | Qwen2.5 |
| 3 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) | 22,068 | 3,265 | 1,217 | 9,694 / 6,324 / 5,211 / 832 | Llama 3.1 |
| 4 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) | 10,605 | 229 | 1,307 | 9,492 / 692 / 416 / 5 | SmolLM2 |
| 5 | [HuggingFaceTB/SmolLM2-360M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct) | 10,105 | 492 | 1,254 | 9,308 / 455 / 337 / 5 | SmolLM2 |
| 6 | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | 15,614 | 7,300 | 1,947 | 9,219 / 4,312 / 1,743 / 338 | Qwen2.5 |
| 7 | [HuggingFaceTB/SmolVLM-500M-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct) | 9,256 | 97 | 1,065 | 9,000 / 182 / 74 / 0 | SmolLM2 |
| 8 | [HuggingFaceTB/SmolVLM2-500M-Video-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM2-500M-Video-Instruct) | 9,150 | 153 | 1,050 | 8,965 / 148 / 37 / 0 | SmolLM2 |
| 9 | [lerobot/smolvla_base](https://huggingface.co/lerobot/smolvla_base) | 8,992 | 8,870 | 1,019 | 8,850 / 130 / 12 / 0 | SmolLM2 |
| 10 | [google-bert/bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) | 7,802 | 7,555 | 386 | 7,543 / 156 / 96 / 7 | BERT |
| 11 | [meta-llama/Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | 15,589 | 7,673 | 1,022 | 7,012 / 4,240 / 3,632 / 698 | Llama 3.1 |
| 12 | [Qwen/Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) | 10,768 | 1,657 | 1,579 | 6,416 / 2,731 / 1,554 / 59 | Qwen2.5 |
| 13 | [Qwen/Qwen2.5-1.5B](https://huggingface.co/Qwen/Qwen2.5-1.5B) | 12,665 | 1,140 | 2,397 | 5,672 / 4,752 / 2,081 / 160 | Qwen2.5 |
| 14 | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | 11,213 | 994 | 2,274 | 5,577 / 3,432 / 2,086 / 78 | Qwen3 |
| 15 | [unsloth/Qwen2.5-7B-Instruct](https://huggingface.co/unsloth/Qwen2.5-7B-Instruct) | 5,960 | 5,909 | 753 | 5,123 / 798 / 37 / 2 | Qwen2.5 |
| 16 | [FacebookAI/xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base) | 4,979 | 4,603 | 288 | 4,750 / 83 / 145 / 0 | XLM-RoBERTa |
| 17 | [meta-llama/Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) | 8,253 | 4,235 | 1,079 | 4,612 / 1,705 / 1,821 / 110 | Llama 3.2 |
| 18 | [google/gemma-3-4b-pt](https://huggingface.co/google/gemma-3-4b-pt) | 7,182 | 436 | 659 | 4,596 / 1,289 / 1,282 / 15 | Gemma 3 |
| 19 | [Qwen/Qwen3-0.6B-Base](https://huggingface.co/Qwen/Qwen3-0.6B-Base) | 7,866 | 1,122 | 1,940 | 4,262 / 1,375 / 2,161 / 58 | Qwen3 |
| 20 | [openai/whisper-small](https://huggingface.co/openai/whisper-small) | 5,067 | 4,657 | 432 | 4,252 / 407 / 408 / 0 | Whisper |
| 21 | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) | 10,164 | 1,742 | 103 | 4,225 / 2,079 / 2,914 / 946 | Llama 3 |
| 22 | [Qwen/Qwen2.5-3B](https://huggingface.co/Qwen/Qwen2.5-3B) | 9,318 | 1,175 | 1,186 | 4,187 / 3,421 / 1,646 / 63 | Qwen2.5 |
| 23 | [aubmindlab/bert-base-arabertv02](https://huggingface.co/aubmindlab/bert-base-arabertv02) | 4,131 | 4,072 | 27 | 4,115 / 5 / 11 / 0 | BERT |
| 24 | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | 9,105 | 6,042 | 1,652 | 4,090 / 3,164 / 1,737 / 74 | Qwen3 |
| 25 | [Qwen/Qwen3-4B-Base](https://huggingface.co/Qwen/Qwen3-4B-Base) | 7,921 | 900 | 1,613 | 3,946 / 2,012 / 1,845 / 85 | Qwen3 |

## Families

Roots grouped by series name across organizations (so `unsloth/Llama-3.1-8B` re-uploads count toward Llama 3.1). Grouping is a heuristic with hand overrides in [`data/families.yaml`](data/families.yaml); PRs welcome. [Full table →](docs/tables/families.md)

<a href="assets/monthly.svg"><img src="assets/monthly.svg" alt="New derivatives per month for the top families" width="100%"/></a>

| # | Family | Descendants | Last 90d | Roots | Finetune / adapter / quantized / merge | Biggest root |
|---:|---|---:|---:|---:|---|---|
| 1 | **Qwen2.5** | 76,240 | 9,264 | 732 | 36,803 / 22,173 / 15,735 / 1,513 | [Qwen/Qwen2.5-7B](https://huggingface.co/Qwen/Qwen2.5-7B) |
| 2 | **Qwen1.5** | 71,027 | 14 | 45 | 223 / 70,431 / 357 / 16 | [Qwen/Qwen1.5-0.5B](https://huggingface.co/Qwen/Qwen1.5-0.5B) |
| 3 | **Qwen3** | 63,128 | 12,291 | 692 | 27,602 / 19,768 / 14,963 / 451 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) |
| 4 | **FLUX.1** | 44,106 | 224 | 16 | 801 / 43,083 / 205 / 17 | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) |
| 5 | **Gemma 1** | 37,087 | 64 | 185 | 1,751 / 34,368 / 901 / 67 | [google/gemma-2b](https://huggingface.co/google/gemma-2b) |
| 6 | **Mistral** | 36,361 | 882 | 596 | 10,625 / 11,314 / 11,745 / 2,658 | [mistralai/Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) |
| 7 | **Qwen3.5** | 32,693 | 16,856 | 181 | 12,902 / 7,675 / 11,709 / 347 | [Qwen/Qwen3.5-9B-Base](https://huggingface.co/Qwen/Qwen3.5-9B-Base) |
| 8 | **Llama 3.1** | 28,713 | 1,340 | 236 | 11,223 / 7,221 / 8,340 / 1,920 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) |
| 9 | **Llama 3** | 24,209 | 382 | 548 | 8,150 / 5,887 / 7,737 / 2,435 | [meta-llama/Meta-Llama-3-8B](https://huggingface.co/meta-llama/Meta-Llama-3-8B) |
| 10 | **BERT** | 24,059 | 1,112 | 311 | 23,065 / 575 / 411 / 8 | [google-bert/bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) |
| 11 | **Llama 3.2** | 22,247 | 1,664 | 515 | 10,616 / 5,841 / 5,229 / 555 | [meta-llama/Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) |
| 12 | **Gemma 3** | 19,314 | 1,665 | 149 | 10,782 / 3,643 / 4,669 / 219 | [google/gemma-3-4b-pt](https://huggingface.co/google/gemma-3-4b-pt) |
| 13 | **Stable Diffusion** | 18,342 | 670 | 32 | 3,471 / 14,660 / 132 / 79 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) |
| 14 | **Whisper** | 17,019 | 2,068 | 221 | 12,362 / 2,465 / 2,182 / 8 | [openai/whisper-small](https://huggingface.co/openai/whisper-small) |
| 15 | **DistilBERT** | 16,390 | 789 | 81 | 15,534 / 516 / 339 / 1 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) |
| 16 | **Gemma 4** | 16,290 | 6,662 | 224 | 4,964 / 2,941 / 8,080 / 267 | [google/gemma-4-E4B](https://huggingface.co/google/gemma-4-E4B) |
| 17 | **SmolLM2** | 14,962 | 1,930 | 63 | 11,780 / 1,805 / 1,359 / 18 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) |
| 18 | **Gemma 2** | 12,492 | 334 | 230 | 5,176 / 3,253 / 3,129 / 934 | [google/gemma-2-9b](https://huggingface.co/google/gemma-2-9b) |
| 19 | **Llama 2** | 11,797 | 345 | 414 | 3,082 / 7,108 / 1,394 / 213 | [meta-llama/Llama-2-7b-hf](https://huggingface.co/meta-llama/Llama-2-7b-hf) |
| 20 | **Qwen2** | 10,856 | 174 | 165 | 3,211 / 6,060 / 1,505 / 80 | [Qwen/Qwen2-0.5B](https://huggingface.co/Qwen/Qwen2-0.5B) |
| 21 | **Qwen3.8** | 10,542 | 6,321 | 90 | 2,349 / 870 / 7,122 / 157 | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) |
| 22 | **DeepSeek-R1** | 9,375 | 775 | 134 | 3,019 / 1,734 / 3,760 / 858 | [deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) |
| 23 | **Qwen3.6** | 6,853 | 1,454 | 56 | 1,380 / 1,327 / 3,999 / 95 | [Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) |
| 24 | **XLM-RoBERTa** | 6,740 | 488 | 50 | 6,363 / 154 / 222 / 0 | [FacebookAI/xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base) |
| 25 | **ViT** | 6,323 | 267 | 91 | 5,386 / 757 / 180 / 0 | [google/vit-base-patch16-224-in21k](https://huggingface.co/google/vit-base-patch16-224-in21k) |

## Organizations

Descendants of every root owned by the organization, deduplicated. [Full table →](docs/tables/orgs.md)

| # | Organization | Descendants of its roots | Last 90d | Roots | Biggest root |
|---:|---|---:|---:|---:|---|
| 1 | [Qwen](https://huggingface.co/Qwen) | 275,963 | 53,795 | 151 | [Qwen/Qwen1.5-0.5B](https://huggingface.co/Qwen/Qwen1.5-0.5B) |
| 2 | [google](https://huggingface.co/google) | 100,100 | 11,177 | 364 | [google/gemma-2b](https://huggingface.co/google/gemma-2b) |
| 3 | [meta-llama](https://huggingface.co/meta-llama) | 70,549 | 3,605 | 51 | [meta-llama/Llama-3.1-8B](https://huggingface.co/meta-llama/Llama-3.1-8B) |
| 4 | [black-forest-labs](https://huggingface.co/black-forest-labs) | 46,452 | 855 | 21 | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) |
| 5 | [mistralai](https://huggingface.co/mistralai) | 34,171 | 2,568 | 37 | [mistralai/Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) |
| 6 | [unsloth](https://huggingface.co/unsloth) | 24,093 | 165 | 275 | [unsloth/llama-3-8b-Instruct-bnb-4bit](https://huggingface.co/unsloth/llama-3-8b-Instruct-bnb-4bit) |
| 7 | [microsoft](https://huggingface.co/microsoft) | 23,331 | 1,447 | 263 | [microsoft/Phi-3-mini-4k-instruct](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct) |
| 8 | [openai](https://huggingface.co/openai) | 21,162 | 2,628 | 21 | [openai/whisper-small](https://huggingface.co/openai/whisper-small) |
| 9 | [facebook](https://huggingface.co/facebook) | 19,254 | 1,931 | 547 | [facebook/wav2vec2-base](https://huggingface.co/facebook/wav2vec2-base) |
| 10 | [distilbert](https://huggingface.co/distilbert) | 18,788 | 891 | 9 | [distilbert/distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased) |
| 11 | [HuggingFaceTB](https://huggingface.co/HuggingFaceTB) | 17,843 | 2,244 | 29 | [HuggingFaceTB/SmolLM2-360M](https://huggingface.co/HuggingFaceTB/SmolLM2-360M) |
| 12 | [deepseek-ai](https://huggingface.co/deepseek-ai) | 15,884 | 2,514 | 81 | [deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) |
| 13 | [stabilityai](https://huggingface.co/stabilityai) | 15,482 | 429 | 73 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) |
| 14 | [google-bert](https://huggingface.co/google-bert) | 15,184 | 561 | 12 | [google-bert/bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) |
| 15 | [FacebookAI](https://huggingface.co/FacebookAI) | 10,634 | 651 | 19 | [FacebookAI/xlm-roberta-base](https://huggingface.co/FacebookAI/xlm-roberta-base) |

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
- **Ghost parents.** 5,634 referenced bases are no longer public. They stay in the tree, marked †.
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

*Generated 2026-12-30.*
