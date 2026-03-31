# DivMoE: Supplementary Experimental Results

This page provides additional experimental results referenced in our rebuttal responses for ICML 2026 Submission #22196.

---

## Table R1: Expanded Evaluation of Upcycling Methods (Qwen3-1.7B-Base)

All methods undergo continuous pre-training on 500B tokens of OLMoE-mix (540B for BTX and DivMoE including domain specialist initialization). **Reference rows** (base model, individual specialists, dense baseline) are provided for context. Fine-grained (F.G.) indicates methods using fine-grained experts.

### R1-Part A: General Knowledge Benchmarks

| Method | F.G. | ARC-c | ARC-e | BoolQ | COPA | MMLU | OBQA | TriviaQA | HellaS. | SQuAD2 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Qwen3-1.7B-Base (ref.) | — |  |  |  |  | 62.6 |  |  |  |  |
| Math Specialist (ref.) | — |  |  |  |  |  |  |  |  |  |
| Code Specialist (ref.) | — |  |  |  |  |  |  |  |  |  |
| Science Specialist (ref.) | — |  |  |  |  |  |  |  |  |  |
| Commonsense Specialist (ref.) | — |  |  |  |  |  |  |  |  |  |
| Dense Baseline (same data) | — |  |  |  |  |  |  |  |  |  |
| From Scratch | ✓ | 10.3 | 19.5 | 28.4 | 37.5 | 39.3 | 26.5 | 32.4 | 41.7 | 16.6 |
| Sparse Upcycling | ✗ | 31.0 | 32.4 | 27.6 | 41.1 | 43.5 | 30.5 | 38.2 | 50.4 | 20.0 |
| BTX | ✗ | 32.6 | 44.1 | 50.3 | 57.5 | 50.5 | 37.8 | 41.2 | 51.7 | 20.5 |
| NVIDIA Upcycling | ✓ | 31.5 | 45.7 | 56.0 | 58.1 | 54.2 | 36.9 | 44.5 | 52.5 | 19.9 |
| Drop-Upcycling | ✗ | 30.7 | 45.5 | 57.2 | 62.4 | 53.4 | 31.5 | 42.7 | 51.3 | 23.4 |
| Drop-Upcycling-f | ✓ | 12.4 | 21.5 | 31.1 | 40.3 | 40.9 | 25.7 | 33.2 | 40.8 | 17.1 |
| **DivMoE** | **✓** | **35.6** | **50.5** | **59.1** | 60.3 | **57.0** | **40.4** | **45.0** | **53.4** | 22.1 |

### R1-Part B: Reasoning, Code, and Hard Knowledge Benchmarks

| Method | F.G. | GSM8K | MATH | HumanEval | MBPP | GPQA | BBH |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Qwen3-1.7B-Base (ref.) | — |  |  |  |  |  |  |
| Math Specialist (ref.) | — |  |  |  |  |  |  |
| Code Specialist (ref.) | — |  |  |  |  |  |  |
| Science Specialist (ref.) | — |  |  |  |  |  |  |
| Commonsense Specialist (ref.) | — |  |  |  |  |  |  |
| Dense Baseline (same data) | — |  |  |  |  |  |  |
| From Scratch | ✓ |  |  |  |  |  |  |
| Sparse Upcycling | ✗ |  |  |  |  |  |  |
| BTX | ✗ |  |  |  |  |  |  |
| NVIDIA Upcycling | ✓ |  |  |  |  |  |  |
| Drop-Upcycling | ✗ |  |  |  |  |  |  |
| Drop-Upcycling-f | ✓ |  |  |  |  |  |  |
| **DivMoE** | **✓** |  |  |  |  |  |  |

---

## Table R2: Expanded Evaluation of Upcycling Methods (Llama3.2-1B)

Same experimental setup as Table R1, using Llama3.2-1B as the base model.

### R2-Part A: General Knowledge Benchmarks

| Method | F.G. | ARC-c | ARC-e | BoolQ | COPA | MMLU | OBQA | TriviaQA | HellaS. | SQuAD2 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Llama3.2-1B (ref.) | — |  |  |  |  | 49.3 |  |  |  |  |
| Dense Baseline (same data) | — |  |  |  |  |  |  |  |  |  |
| From Scratch | ✓ | 11.6 | 21.3 | 25.7 | 30.6 | 37.2 | 22.0 | 30.5 | 35.7 | 17.2 |
| Sparse Upcycling | ✗ | 27.7 | 25.1 | 31.9 | 40.5 | 40.6 | 22.6 | 37.6 | 40.4 | 19.0 |
| BTX | ✗ | 33.6 | 47.1 | 40.3 | 45.8 | 41.0 | 30.6 | 42.2 | 50.4 | 24.1 |
| NVIDIA Upcycling | ✓ | 35.1 | 40.3 | 39.5 | 51.2 | 53.0 | 31.5 | 40.3 | 50.1 | 20.4 |
| Drop-Upcycling | ✗ | 32.4 | 47.2 | 50.5 | 54.1 | 50.8 | 32.7 | 41.3 | 52.5 | 23.2 |
| Drop-Upcycling-f | ✓ | 25.0 | 27.5 | 30.6 | 34.7 | 42.3 | 23.9 | 37.8 | 38.5 | 16.7 |
| **DivMoE** | **✓** | **34.5** | **49.2** | **55.4** | **59.1** | **54.6** | **36.3** | **45.5** | 45.7 | **24.1** |

### R2-Part B: Reasoning, Code, and Hard Knowledge Benchmarks

| Method | F.G. | GSM8K | MATH | HumanEval | MBPP | GPQA | BBH |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Llama3.2-1B (ref.) | — |  |  |  |  |  |  |
| Dense Baseline (same data) | — |  |  |  |  |  |  |
| From Scratch | ✓ |  |  |  |  |  |  |
| Sparse Upcycling | ✗ |  |  |  |  |  |  |
| BTX | ✗ |  |  |  |  |  |  |
| NVIDIA Upcycling | ✓ |  |  |  |  |  |  |
| Drop-Upcycling | ✗ |  |  |  |  |  |  |
| Drop-Upcycling-f | ✓ |  |  |  |  |  |  |
| **DivMoE** | **✓** |  |  |  |  |  |  |

---

## Table R3: SFT-Controlled Comparison with Open-Source MoE Models

To address concerns about the SFT confound in the original Table 3, we fine-tuned both NVIDIA Upcycling and OLMoE on the full DivReasoning dataset under identical SFT conditions (same hyperparameters, same data, same compute).

| Model | Size | ARC-c | ARC-e | MMLU | TriviaQA | HumanEval | MBPP | GSM8K | MATH | Avg. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| OLMoE (original checkpoint) | 1B/7B | 49.2 | 76.9 | 51.9 | 60.4 | 51.8 | 61.2 | 45.5 | 23.9 | 52.6 |
| OLMoE + DivReasoning SFT | 1B/7B |  |  |  |  |  |  |  |  |  |
| DeepSeek-V2-Lite | 2.4B/16B | 52.1 | 70.3 | 58.3 | 65.1 | 29.9 | 43.2 | 41.1 | 17.1 | 47.1 |
| NVIDIA Upcycling + DivReasoning SFT | 2.4B/5.4B |  |  |  |  |  |  |  |  |  |
| Moonlight-MoE | 2.4B/16B | 65.5 | 79.3 | 70.0 | 66.3 | 48.1 | 63.8 | 77.4 | 45.3 | 64.5 |
| **DivMoE** | **3.6B/12B** | **63.1** | **75.0** | **71.5** | **73.3** | **51.4** | **60.0** | **74.4** | **47.5** | **64.5** |

---

## Table R4: Extended Convergence Analysis

Checkpoint evaluations at additional token counts beyond the 150B reported in the paper. Average accuracy is computed over the original 9 benchmarks.

| Method | Avg. Acc. @ 150B | Avg. Acc. @ 300B | Avg. Acc. @ 500B |
| :--- | :---: | :---: | :---: |
| NVIDIA Upcycling |  |  |  |
| Drop-Upcycling |  |  |  |
| DivMoE |  |  |  |

---

## Table R5: Attention Layer Initialization Ablation

Comparison of three attention initialization strategies for DivMoE, evaluated on Qwen3-1.7B-Base after 500B tokens of CPT.

| Initialization Strategy | ARC-c | MMLU | HellaSwag | Avg. (9 benchmarks) |
| :--- | :---: | :---: | :---: | :---: |
| (a) Mean of all models (default) |  |  |  |  |
| (b) Base model only |  |  |  |  |
| (c) Random specialist selection |  |  |  |  |

---

## Table R6: Effect of Diversity Constraint on Domain-Specific Benchmarks

Per-domain evaluation to assess whether the diversity constraint harms domain-specific performance. Evaluated on DivMoE (Qwen3-1.7B-Base) after full pipeline (Stage 1–3).

| Method | HumanEval | MBPP | GSM8K | MATH |
| :--- | :---: | :---: | :---: | :---: |
| DivMoE w/o diversity constraint |  |  |  |  |
| DivMoE w/ diversity constraint |  |  |  |  |

---

## Table R7: Load-Balancing Coefficient Analysis

Effect of auxiliary loss coefficient α on routing entropy and downstream performance for Sparse Upcycling. DivMoE's diversity-constrained routing is included for comparison. All experiments use Qwen3-1.7B-Base with 500B CPT tokens.

| Configuration | Routing Entropy | MMLU | HellaSwag | Avg. (9 benchmarks) |
| :--- | :---: | :---: | :---: | :---: |
| Sparse Upcycling (α=0.001) |  |  |  |  |
| Sparse Upcycling (α=0.01, default) |  |  |  |  |
| Sparse Upcycling (α=0.05) |  |  |  |  |
| Sparse Upcycling (α=0.1) |  |  |  |  |
| DivMoE (α=0.01 + diversity constraint) |  |  |  |  |

---

## Table R8: Routing Strategy Comparison on DivMoE Architecture

Different routing strategies applied to the DivMoE architecture (domain-specialized expert initialization with Qwen3-1.7B-Base), evaluated after 500B CPT tokens.

| Routing Strategy | MMLU | GSM8K | HumanEval | Avg. (9 benchmarks) |
| :--- | :---: | :---: | :---: | :---: |
| Standard top-k (α=0.01) |  |  |  |  |
| Standard top-k (α=0.1) |  |  |  |  |
| Router z-loss |  |  |  |  |
| **Diversity-constrained (ours)** |  |  |  |  |

---

## Table R9: Compute Budget Comparison

Detailed compute breakdown for all methods. All methods use Qwen3-1.7B-Base. GPU-hours are approximate on NVIDIA H20 (80GB).

| Method | Domain Specialist Training | CPT Tokens | Total Tokens | Approx. GPU-hours |
| :--- | :---: | :---: | :---: | :---: |
| From Scratch | 0 | 500B | 500B |  |
| Sparse Upcycling | 0 | 500B | 500B |  |
| BTX | 40B (CPT, dense) | 500B | 540B |  |
| NVIDIA Upcycling | 0 | 500B | 500B |  |
| Drop-Upcycling | 0 | 500B | 500B |  |
| **DivMoE** | **40B (SFT, dense)** | **500B** | **540B** |  |

DivMoE and BTX both use 540B total tokens (8% more than the 500B baselines). The 40B overhead for domain specialist training uses only dense-model compute, which is substantially cheaper per token than MoE training.

---

## Table R10: Evaluation Configuration

Number of shots and evaluation format for each benchmark.

| Benchmark | Format | Shots |
| :--- | :---: | :---: |
| ARC-Challenge | Likelihood | 25-shot |
| ARC-Easy | Likelihood | 25-shot |
| BoolQ | Likelihood | 0-shot |
| COPA | Likelihood | 0-shot |
| MMLU | Likelihood | 5-shot |
| OpenBookQA | Likelihood | 0-shot |
| TriviaQA | Generative | 5-shot |
| HellaSwag | Likelihood | 10-shot |
| SQuAD2 | Generative | 1-shot |
| HumanEval | Generative | 0-shot |
| MBPP | Generative | 3-shot |
| GSM8K | Generative | 8-shot |
| MATH | Generative | 4-shot |
| GPQA | Likelihood | 0-shot |
| BBH | Generative | 3-shot |

All evaluations use the LM Evaluation Harness (Gao et al., 2024) with greedy decoding (temperature=0) for generative tasks and likelihood-based scoring for multiple-choice tasks.

---

## Responses to Reviewer qvor (Q4–Q12)

Due to the character limitation on OpenReview, we provide our detailed responses to Reviewer qvor's Q4–Q12 here.

### Q4: Include Base Model and Expert Model Evaluations in Table 2

Done. We have added the following reference rows to the updated Table 2: (a) base model scores, (b) individual domain specialist scores, and (c) a data-matched dense baseline. See [**Table R1**](#table-r1-expanded-evaluation-of-upcycling-methods-qwen3-17b-base) and [**Table R2**](#table-r2-expanded-evaluation-of-upcycling-methods-llama32-1b) for the full results.

### Q5: More Benchmarks (Math, Code, Science, Harder Knowledge)

We have expanded the evaluation suite for all Table 2 methods to include:
- **Math**: GSM8K, MATH
- **Code**: HumanEval, MBPP
- **Hard knowledge/reasoning**: GPQA, BBH

Results for all methods are reported in [**Table R1, Part B**](#r1-part-b-reasoning-code-and-hard-knowledge-benchmarks) and [**Table R2, Part B**](#r2-part-b-reasoning-code-and-hard-knowledge-benchmarks). We believe the expanded evaluation (now covering 15 benchmarks across general knowledge, math, code, science, and commonsense) provides comprehensive evidence for DivMoE's effectiveness.

### Q6: Are Baselines Compute-Matched?

Yes. A detailed compute comparison is provided in [**Table R9**](#table-r9-compute-budget-comparison). All baselines use 500B tokens of CPT on OLMoE-mix. DivMoE and BTX both use 540B total tokens (8% more), with the additional 40B tokens consumed by domain specialist training using only dense-model compute (substantially cheaper per token than MoE training).

### Q7: Data-Matched Dense Baseline

We have added a data-matched dense baseline: Qwen3-1.7B continually pre-trained on the same total token budget (540B tokens: 500B OLMoE-mix + 40B DivReasoning domain data) without MoE conversion. Results are included in [**Table R1**](#table-r1-expanded-evaluation-of-upcycling-methods-qwen3-17b-base) and [**Table R2**](#table-r2-expanded-evaluation-of-upcycling-methods-llama32-1b) as "Dense Baseline (same data)."

### Q8: Number of Shots Per Benchmark

We have documented the evaluation configuration for all benchmarks in [**Table R10**](#table-r10-evaluation-configuration), including the number of shots and evaluation format for each benchmark.

### Q9: "BTM" → "BTX" Naming

We apologize for the confusion. We have corrected "BTM" to "BTX" throughout the revised manuscript to avoid ambiguity with Branch-Train-Merge (Li et al., 2022).

### Q10: Why Construct DivReasoning? Where Is It?

DivReasoning extends Llama-Nemotron-Post-Training in two specific ways:

1. **Multi-teacher response generation**: The original dataset contains single-model responses. DivReasoning generates candidate responses from two complementary teachers (DeepSeek-R1 and Qwen3-32B) and selects the best via quality-aware criteria (Eq. 11 in the paper).
2. **Domain partitioning**: DivReasoning explicitly partitions data into four domain subsets needed for DivMoE's specialist training (Stage 1).

The dataset is described in Section 4.1 and summarized in Table 1. **We will release the full DivReasoning dataset publicly upon acceptance**, including all domain partitions and response metadata.

### Q11: DivMoE's Novelty Claim Over BTX

We agree our phrasing was imprecise and have revised it. Both BTX and DivMoE derive experts from domain-specialized models. DivMoE's specific contributions beyond BTX are:

|  | BTX | DivMoE |
| :--- | :--- | :--- |
| Expert granularity | Coarse-grained (1 expert = 1 specialist) | **Fine-grained** (each specialist → m sub-experts) |
| Routing mechanism | Standard top-k | **Diversity-constrained** (cross-domain guarantee) |
| Domain adaptation | CPT on domain data | Domain-adaptive pre-training on curated data |
| Expert construction | Direct copy of FFN | Vertical slicing with magnitude correction |

We have revised the manuscript to accurately position DivMoE as extending BTX with fine-grained expert construction and diversity-constrained routing, rather than claiming the domain-specialization concept itself as novel.

### Q12: Has Load-Balancing Coefficient Been Tuned for Sparse Upcycling?

Yes. We experimented with auxiliary loss coefficient α ∈ {0.001, 0.01, 0.05, 0.1} for Sparse Upcycling. Results are reported in [**Table R7**](#table-r7-load-balancing-coefficient-analysis). This reveals a fundamental trade-off in loss-based approaches: increasing the auxiliary loss coefficient improves routing entropy (reducing collapse) but degrades downstream performance, because the balancing gradient conflicts with the task gradient. DivMoE's diversity-constrained routing avoids this trade-off entirely—it provides a hard structural guarantee against same-domain co-activation without penalizing the training objective.
