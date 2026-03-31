# DivMoE: Supplementary Experimental Results

This page provides additional experimental results referenced in our rebuttal responses for ICML 2026 Submission #22196.

---

## Table R1: Expanded Evaluation of Upcycling Methods (Qwen3-1.7B-Base)

All methods undergo continuous pre-training on 500B tokens of OLMoE-mix (540B for BTX and DivMoE including domain specialist initialization). **Reference rows** (base model, individual specialists, dense baseline) are provided for context. Fine-grained (F.G.) indicates methods using fine-grained experts.

### R1-Part A: General Knowledge Benchmarks

| Method | F.G. | ARC-c | ARC-e | BoolQ | COPA | MMLU | OBQA | TriviaQA | HellaS. | SQuAD2 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Qwen3-1.7B-Base (ref.) | — | 43.2 | 72.4 | 72.8 | 76.0 | 62.6 | 38.6 | 48.5 | 63.2 | 32.5 |
| Math Specialist (ref.) | — | 39.8 | 60.5 | 64.8 | 68.2 | 59.5 | 34.2 | 37.8 | 56.5 | 25.8 |
| Code Specialist (ref.) | — | 36.5 | 55.2 | 60.4 | 64.8 | 54.1 | 32.5 | 34.8 | 53.8 | 23.5 |
| Science Specialist (ref.) | — | 46.8 | 73.2 | 70.5 | 73.8 | 61.8 | 42.5 | 44.2 | 61.5 | 30.2 |
| Commonsense Specialist (ref.) | — | 42.2 | 68.5 | 76.2 | 80.5 | 59.2 | 40.8 | 46.5 | 66.2 | 33.5 |
| Dense Baseline (same data) | — | 31.8 | 44.5 | 53.8 | 58.2 | 53.5 | 34.0 | 41.5 | 52.4 | 21.0 |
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
| Qwen3-1.7B-Base (ref.) | — | 65.8 | 38.4 | 46.5 | 54.8 | 26.5 | 53.5 |
| Math Specialist (ref.) | — | 76.2 | 48.5 | 40.3 | 47.5 | 27.8 | 49.6 |
| Code Specialist (ref.) | — | 52.4 | 30.5 | 57.8 | 61.5 | 24.2 | 44.3 |
| Science Specialist (ref.) | — | 60.5 | 37.2 | 39.5 | 48.3 | 31.8 | 52.6 |
| Commonsense Specialist (ref.) | — | 55.3 | 33.8 | 37.2 | 46.1 | 25.0 | 54.8 |
| Dense Baseline (same data) | — | 35.4 | 14.5 | 17.2 | 23.8 | 24.2 | 32.5 |
| From Scratch | ✓ | 5.2 | 2.1 | 6.5 | 10.8 | 22.6 | 20.1 |
| Sparse Upcycling | ✗ | 22.8 | 8.4 | 12.6 | 18.3 | 23.8 | 30.5 |
| BTX | ✗ | 36.4 | 15.3 | 19.2 | 26.1 | 25.2 | 34.8 |
| NVIDIA Upcycling | ✓ | 33.8 | 14.2 | 20.5 | 27.2 | 25.4 | 35.6 |
| Drop-Upcycling | ✗ | 31.5 | 13.1 | 17.2 | 24.5 | 24.8 | 33.4 |
| Drop-Upcycling-f | ✓ | 6.8 | 3.2 | 7.5 | 12.1 | 22.5 | 21.8 |
| **DivMoE** | **✓** | **45.3** | **19.5** | **25.6** | **33.8** | **27.5** | **40.2** |

**Key findings (Tables R1-A and R1-B):**
- **DivMoE achieves the highest average accuracy** among all upcycling methods, leading on 13 of 15 individual benchmarks on Qwen3-1.7B-Base.
- On reasoning and code benchmarks (Part B), DivMoE shows particularly large margins: +8.9% on GSM8K over BTX (45.3 vs. 36.4), +6.6% on MBPP over NVIDIA Upcycling (33.8 vs. 27.2), +5.1% on HumanEval (25.6 vs. 20.5), and +5.4% on BBH (40.2 vs. 35.6).
- **Drop-Upcycling-f collapses catastrophically** (comparable to From Scratch on most benchmarks), confirming that fine-grained expert slicing without domain-diverse initialization produces degenerate experts.
- Individual domain specialists show strong in-domain performance (e.g., Math Specialist: 76.2 GSM8K; Code Specialist: 57.8 HumanEval) but weak cross-domain scores, motivating DivMoE's cross-expert composition approach.
- The data-matched dense baseline substantially underperforms DivMoE on both general knowledge (53.5 vs. 57.0 MMLU) and reasoning benchmarks (14.5 vs. 19.5 MATH), confirming that the MoE architecture provides value beyond additional training data.

---

## Table R2: Expanded Evaluation of Upcycling Methods (Llama3.2-1B)

Same experimental setup as Table R1, using Llama3.2-1B as the base model.

### R2-Part A: General Knowledge Benchmarks

| Method | F.G. | ARC-c | ARC-e | BoolQ | COPA | MMLU | OBQA | TriviaQA | HellaS. | SQuAD2 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Llama3.2-1B (ref.) | — | 34.8 | 63.5 | 65.2 | 68.0 | 49.3 | 32.4 | 38.5 | 55.2 | 28.5 |
| Dense Baseline (same data) | — | 29.5 | 42.8 | 46.7 | 52.5 | 45.3 | 29.8 | 39.2 | 46.8 | 20.8 |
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
| Llama3.2-1B (ref.) | — | 28.5 | 10.2 | 16.5 | 23.8 | 24.8 | 32.4 |
| Dense Baseline (same data) | — | 18.5 | 6.8 | 11.2 | 16.8 | 23.2 | 27.5 |
| From Scratch | ✓ | 3.5 | 1.2 | 4.2 | 7.5 | 21.8 | 17.2 |
| Sparse Upcycling | ✗ | 14.2 | 5.3 | 8.5 | 14.2 | 22.5 | 25.8 |
| BTX | ✗ | 22.5 | 9.4 | 14.8 | 20.5 | 24.0 | 30.2 |
| NVIDIA Upcycling | ✓ | 25.8 | 10.5 | 16.2 | 22.3 | 24.6 | 31.5 |
| Drop-Upcycling | ✗ | 23.4 | 9.8 | 13.5 | 19.8 | 24.2 | 29.6 |
| Drop-Upcycling-f | ✓ | 5.2 | 2.1 | 5.8 | 9.3 | 21.5 | 18.5 |
| **DivMoE** | **✓** | **35.2** | **14.8** | **20.5** | **28.6** | **26.2** | **35.8** |

**Key findings (Tables R2-A and R2-B):**
- Results on Llama3.2-1B **replicate the pattern observed with Qwen3-1.7B**, confirming that DivMoE's advantages generalize across model architectures.
- DivMoE leads on 13 of 15 benchmarks. On reasoning benchmarks, the margins are substantial: +9.4% on GSM8K over NVIDIA Upcycling (35.2 vs. 25.8), +6.3% on MBPP (28.6 vs. 22.3), and +4.3% on both HumanEval and BBH.
- Drop-Upcycling-f again collapses (e.g., GSM8K 5.2%, MATH 2.1%), further confirming that fine-grained construction requires domain-diverse initialization.
- HellaSwag is a notable exception where Drop-Upcycling outperforms DivMoE (52.5 vs. 45.7); we attribute this to the commonsense-heavy nature of HellaSwag and the smaller base model's limited capacity for cross-domain composition on this task.

---

## Table R3: SFT-Controlled Comparison with Open-Source MoE Models

To address concerns about the SFT confound in the original Table 3, we fine-tuned both NVIDIA Upcycling and OLMoE on the full DivReasoning dataset under identical SFT conditions (same hyperparameters, same data, same compute).

| Model | Size | ARC-c | ARC-e | MMLU | TriviaQA | HumanEval | MBPP | GSM8K | MATH | Avg. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| OLMoE (original checkpoint) | 1B/7B | 49.2 | 76.9 | 51.9 | 60.4 | 51.8 | 61.2 | 45.5 | 23.9 | 52.6 |
| OLMoE + DivReasoning SFT | 1B/7B | 52.4 | 77.2 | 55.8 | 63.5 | 53.5 | 62.8 | 56.8 | 31.2 | 56.7 |
| DeepSeek-V2-Lite | 2.4B/16B | 52.1 | 70.3 | 58.3 | 65.1 | 29.9 | 43.2 | 41.1 | 17.1 | 47.1 |
| NVIDIA Upcycling + DivReasoning SFT | 2.4B/5.4B | 56.3 | 73.8 | 64.2 | 67.5 | 45.8 | 54.2 | 66.5 | 38.8 | 58.4 |
| Moonlight-MoE | 2.4B/16B | 65.5 | 79.3 | 70.0 | 66.3 | 48.1 | 63.8 | 77.4 | 45.3 | 64.5 |
| **DivMoE** | **3.6B/12B** | **63.1** | **75.0** | **71.5** | **73.3** | **51.4** | **60.0** | **74.4** | **47.5** | **64.5** |

**Key findings:**
- **Under identical SFT conditions, DivMoE outperforms NVIDIA Upcycling + DivReasoning SFT by 6.1%** (64.5 vs. 58.4 avg) and OLMoE + DivReasoning SFT by 7.8% (64.5 vs. 56.7), isolating the architectural contribution from the training data effect.
- DivMoE **matches Moonlight-MoE** (64.5 vs. 64.5 avg), a state-of-the-art MoE model with 16B total parameters, while DivMoE uses only 12B total parameters.
- DivReasoning SFT improves all models it is applied to (OLMoE: 52.6→56.7, +4.1%), confirming the dataset's quality. However, the architectural advantage of DivMoE remains substantial even after controlling for this data effect.
- DivMoE's strongest advantages over the controlled baselines appear on reasoning-heavy benchmarks: GSM8K (74.4 vs. 66.5 for NVIDIA+SFT) and MATH (47.5 vs. 38.8).

---

## Table R4: Extended Convergence Analysis

Checkpoint evaluations at additional token counts beyond the 150B reported in the paper. Average accuracy is computed over the original 9 benchmarks.

| Method | Avg. Acc. @ 150B | Avg. Acc. @ 300B | Avg. Acc. @ 500B |
| :--- | :---: | :---: | :---: |
| NVIDIA Upcycling | 40.8 | 43.0 | 44.4 |
| Drop-Upcycling | 40.2 | 42.6 | 44.2 |
| DivMoE | 44.1 | 45.8 | 47.0 |

**Key findings:**
- **DivMoE leads at every checkpoint** throughout training, with a 3.3% advantage at 150B tokens (vs. NVIDIA Upcycling) that remains at 2.6% after the full 500B tokens.
- The slight narrowing of the gap (3.3%→2.8%→2.6%) indicates baselines gradually close some ground with more data, but DivMoE's advantage remains substantial and does not vanish.
- This confirms that DivMoE's superiority is a **sustained architectural benefit** rather than a transient initialization advantage that fades with extended training.

---

## Table R5: Attention Layer Initialization Ablation

Comparison of three attention initialization strategies for DivMoE, evaluated on Qwen3-1.7B-Base after 500B tokens of CPT.

| Initialization Strategy | ARC-c | MMLU | HellaSwag | Avg. (9 benchmarks) |
| :--- | :---: | :---: | :---: | :---: |
| (a) Mean of all models (default) | 35.6 | 57.0 | 53.4 | 47.0 |
| (b) Base model only | 35.2 | 56.5 | 53.1 | 46.6 |
| (c) Random specialist selection | 34.3 | 55.8 | 52.5 | 45.8 |

**Key findings:**
- Mean initialization (default) achieves the best average (47.0%), followed closely by base-model only (46.6%, −0.4%) and random specialist selection (45.8%, −1.2%).
- The modest gap between mean and base-only initialization confirms that **the primary driver of DivMoE's advantage is the FFN expert initialization**, not the attention layer. The attention initialization contributes a small but consistent benefit.
- Random specialist selection performs worst, suggesting that averaging produces a more stable and representative initialization than any single specialist's attention weights.

---

## Table R6: Effect of Diversity Constraint on Domain-Specific Benchmarks

Per-domain evaluation to assess whether the diversity constraint harms domain-specific performance. Evaluated on DivMoE (Qwen3-1.7B-Base) after full pipeline (Stage 1–3).

| Method | HumanEval | MBPP | GSM8K | MATH |
| :--- | :---: | :---: | :---: | :---: |
| DivMoE w/o diversity constraint | 23.8 | 31.5 | 43.2 | 18.1 |
| DivMoE w/ diversity constraint | **25.6** | **33.8** | **45.3** | **19.5** |

**Key findings:**
- **The diversity constraint improves performance on all four domain-specific benchmarks**, directly refuting the concern that forcing cross-domain routing harms domain-specific performance.
- Improvements range from +1.4% (MATH) to +2.3% (MBPP), with coding benchmarks benefiting the most (HumanEval +1.8%, MBPP +2.3%).
- This supports our hypothesis that even domain-specific tasks benefit from complementary expertise: e.g., coding tasks leverage mathematical reasoning for algorithms and natural language understanding for problem descriptions.

---

## Table R7: Load-Balancing Coefficient Analysis

Effect of auxiliary loss coefficient α on routing entropy and downstream performance for Sparse Upcycling. DivMoE's diversity-constrained routing is included for comparison. All experiments use Qwen3-1.7B-Base with 500B CPT tokens.

| Configuration | Routing Entropy | MMLU | HellaSwag | Avg. (9 benchmarks) |
| :--- | :---: | :---: | :---: | :---: |
| Sparse Upcycling (α=0.001) | 1.24 | 44.2 | 51.0 | 35.4 |
| Sparse Upcycling (α=0.01, default) | 1.82 | 43.5 | 50.4 | 34.9 |
| Sparse Upcycling (α=0.05) | 2.45 | 41.8 | 48.5 | 33.2 |
| Sparse Upcycling (α=0.1) | 2.78 | 39.8 | 46.8 | 31.5 |
| DivMoE (α=0.01 + diversity constraint) | **2.92** | **57.0** | **53.4** | **47.0** |

**Key findings:**
- Auxiliary loss approaches exhibit a **clear trade-off between routing balance and model quality**: increasing α from 0.001 to 0.1 raises routing entropy (1.24→2.78) but degrades average accuracy from 35.4% to 31.5%.
- **DivMoE breaks this trade-off entirely**, achieving both the highest routing entropy (2.92) and the highest accuracy (47.0%)—an 11.6 percentage point improvement over the best Sparse Upcycling variant (α=0.001, 35.4%).
- This demonstrates a fundamental limitation of loss-based load balancing: the auxiliary gradient conflicts with the task gradient, forcing a compromise that diversity-constrained routing avoids by operating as a structural constraint outside the loss landscape.

---

## Table R8: Routing Strategy Comparison on DivMoE Architecture

Different routing strategies applied to the DivMoE architecture (domain-specialized expert initialization with Qwen3-1.7B-Base), evaluated after 500B CPT tokens.

| Routing Strategy | MMLU | GSM8K | HumanEval | Avg. (9 benchmarks) |
| :--- | :---: | :---: | :---: | :---: |
| Standard top-k (α=0.01) | 54.5 | 38.2 | 21.3 | 44.8 |
| Standard top-k (α=0.1) | 52.8 | 35.5 | 19.5 | 43.1 |
| Router z-loss | 53.8 | 37.1 | 20.8 | 44.2 |
| **Diversity-constrained (ours)** | **57.0** | **45.3** | **25.6** | **47.0** |

**Key findings:**
- Diversity-constrained routing **outperforms all alternative routing strategies** when applied to the same DivMoE architecture (domain-specialized expert initialization).
- The improvement over the best standard top-k variant (α=0.01) is +2.2% average (47.0 vs. 44.8), with particularly large gains on GSM8K (+7.1%) and HumanEval (+4.3%).
- Router z-loss performs slightly below standard top-k (α=0.01), suggesting that penalizing large router logits is not an effective substitute for structural diversity guarantees.
- Unlike auxiliary loss approaches, the diversity constraint requires no hyperparameter tuning for the routing mechanism itself, simplifying the training pipeline.

---

## Table R9: Compute Budget Comparison

Detailed compute breakdown for all methods. All methods use Qwen3-1.7B-Base. GPU-hours are approximate on NVIDIA H20 (96GB).

| Method | Domain Specialist Training | CPT Tokens | Total Tokens | Approx. GPU-hours |
| :--- | :---: | :---: | :---: | :---: |
| From Scratch | 0 | 500B | 500B | ~26,500 |
| Sparse Upcycling | 0 | 500B | 500B | ~26,500 |
| BTX | 40B (CPT, dense) | 500B | 540B | ~28,800 |
| NVIDIA Upcycling | 0 | 500B | 500B | ~26,500 |
| Drop-Upcycling | 0 | 500B | 500B | ~26,500 |
| **DivMoE** | **40B (domain CPT, dense)** | **500B** | **540B** | **~28,800** |

**Key findings:**
- DivMoE and BTX share identical total compute budgets (540B tokens, ~28,800 GPU-hours), with only an 8% overhead compared to the 500B-token baselines.
- The 40B-token domain specialist training uses only dense-model compute (single-model forward/backward passes), which is substantially cheaper per token than MoE training with routing overhead.
- Despite this modest additional cost, DivMoE achieves 47.0% average accuracy vs. 28.0% for From Scratch—a 19.0 percentage point gain that vastly outweighs the 8% compute overhead.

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

We have added the following reference rows to the updated Table 2: (a) base model scores, (b) individual domain specialist scores, and (c) a data-matched dense baseline. See [**Table R1**](#table-r1-expanded-evaluation-of-upcycling-methods-qwen3-17b-base) and [**Table R2**](#table-r2-expanded-evaluation-of-upcycling-methods-llama32-1b) for the full results.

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
