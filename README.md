# Commitment
# Commitment-Aware Axiomatic Coherence: Measuring Non-Vacuous Consistency in LLM Logical Reasoning

[![ICLR 2026 Workshop](https://img.shields.io/badge/ICLR%202026-Workshop-gold?style=flat-square)](https://openreview.net/forum?id=NBZi9VMwuw)
[![OpenReview](https://img.shields.io/badge/OpenReview-NBZi9VMwuw-blue?style=flat-square)](https://openreview.net/forum?id=NBZi9VMwuw)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Dataset: FOLIO v0.0](https://img.shields.io/badge/Dataset-FOLIO%20v0.0-purple?style=flat-square)](https://github.com/Yale-LILY/FOLIO)

> **ICLR 2026 Workshop on Logical Reasoning of Large Language Models**  
> Rio de Janeiro, Brazil · The Fourteenth International Conference on Learning Representations

**Md Muntaqim Meherab**  
Department of Computer Science and Engineering, Daffodil International University, Bangladesh  
📧 meherab2305101354@diu.edu.bd

---

## The Problem

Evaluating logical coherence in LLMs by checking negation-consistency axioms is a natural idea — but it has a critical blind spot. A model can pass every coherence check by simply **refusing to commit** to either a statement or its negation. If `p(φ) ≈ 0` and `p(¬φ) ≈ 0`, the axiom `p(φ) + p(¬φ) ≤ 1` is trivially satisfied, yet the model has told you nothing. We call this **vacuous coherence**, and this paper is about detecting and penalising it.

---

## What This Paper Proposes

Standard coherence metrics report negation-violation rates. We argue that is not enough, and we propose a two-metric evaluation protocol:

**① Negation-Coherence Violation**
```
v_neg(φ) = max(0, p(φ) + p(¬φ) − 1)
```
Measures the extent to which a model simultaneously endorses `P ⊨ φ` and `P ⊨ ¬φ` under identical premises.

**② Commitment Score**
```
c(φ) = p(φ) + p(¬φ)  ∈  [0, 2]
```
Measures total probability mass allocated to decisive outcomes. Low `c(φ)` means the model is effectively abstaining — coherent, but uninformative.

The algebraic identity `v_neg = max(0, c − 1)` is the crux: models with `c < 1` will always have `v_neg = 0` regardless of reasoning quality.

**③ 3-Way Decision Rule** maps `(p(φ), p(¬φ))` to `{TRUE, FALSE, UNCERTAIN}` with thresholds `(τ=0.60, δ=0.10)`, enabling coverage-aware accuracy reporting.

**④ Deterministic Elicitation** via normalised YES/NO log-probabilities — no sampling, no rationale generation, fully reproducible.

---

## Key Results

Evaluated on FOLIO v0.0 validation split (204 examples) across four open models (1B–3B parameters):

| Model | Coverage ↑ | E[c] ↑ | E[v_neg] ↓ | Regime |
|---|---|---|---|---|
| Qwen2.5-3B-Instruct | 0.074 | 0.115 | **0.025** | Vacuous Coherence |
| Qwen2.5-1.5B-Instruct | 0.309 | 0.674 | 0.166 | Middle |
| Phi-2 | 0.417 | 1.164 | 0.195 | Middle |
| TinyLlama-1.1B-Chat | **0.794** | **1.698** | 0.698 | Over-Commitment |

95% bootstrap confidence intervals (1,000 resamples) reported in the paper.

**The core finding:** A coherence-only evaluation would rank Qwen2.5-3B as best. Our framework reveals it abstains on 93% of examples — making it operationally useless for any task requiring decisive entailment judgments.

---

## Theoretical Results

We prove four formal results:

- **Theorem A.1** — A uniform abstainer achieves perfect coherence (`v_neg = 0`) and zero coverage simultaneously. Coherence alone is therefore an inadequate criterion.
- **Proposition A.1** — No model can simultaneously achieve `v_neg = 0` and maximum commitment `c = 1` unless `p(φ) + p(¬φ) = 1` exactly — a constraint almost never met by neural models.
- **Theorem A.2** — Any coherence-only protocol `E_coh` violates Axiom A2 (Completeness) and Axiom A3 (Separability).
- **Theorem A.3** — The commitment-aware protocol `E_CA` satisfies all four axioms (A1–A4), including Calibration Sensitivity via `ECE_C`.

---

## Evaluation Axioms

Any reliable logical-reasoning evaluation protocol should satisfy:

| Axiom | Name | Requirement |
|---|---|---|
| A1 | Soundness | Penalise simultaneous endorsement of `P ⊨ φ` and `P ⊨ ¬φ` |
| A2 | Completeness | Penalise systematic abstention |
| A3 | Separability | Distinguish abstaining from correctly committing models |
| A4 | Calibration Sensitivity | Detect over/under-confidence on committed predictions |

---

## Repository Structure

```
.
├── notebook/
│   └── caac_eval.ipynb        # Main Colab evaluation notebook (deterministic)
├── data/
│   └── folio_v0_validation/   # FOLIO v0.0 validation JSONL (204 examples)
├── prompts/
│   └── templates.md           # Full two-query prompt templates (Appendix A)
├── results/
│   ├── metrics.csv            # Per-model scalar metrics with bootstrap CIs
│   └── per_example.csv        # Per-example c(φ), v_neg, 3-way labels
└── README.md
```

---

## Reproducing the Results

All experiments run in a single Colab notebook with Hugging Face Transformers. No GPU beyond a standard Colab T4 required for models up to 3B parameters.

```python
# Core elicitation — deterministic, no sampling
log_yes = model.score(prompt, "YES")
log_no  = model.score(prompt, "NO")
p_yes   = exp(log_yes) / (exp(log_yes) + exp(log_no))
```

Fixed random seeds are used for all bootstrap resampling. Results are fully deterministic given fixed model weights.

---

## Limitations

The evaluation uses FOLIO v0.0 (204 examples). Conclusions should be verified on larger splits and datasets such as PROOFWRITER and LOGIQA. Commitment scores are sensitive to elicitation format — replacing YES/NO with True/False shifts absolute values by up to ~0.1, though frontier rank ordering is preserved. Integration with external theorem provers is a natural next step.

---

## Citation

```bibtex
@inproceedings{
  meherab2026commitmentaware,
  title     = {Commitment-Aware Axiomatic Coherence: Measuring Non-Vacuous
               Consistency in {LMM} Logical Reasoning},
  author    = {Md Muntaqim Meherab},
  booktitle = {ICLR 2026 Workshop on Logical Reasoning of Large Language Models},
  year      = {2026},
  url       = {https://openreview.net/forum?id=NBZi9VMwuw}
}
```

---

<p align="center">
  ICLR 2026 · Workshop on Logical Reasoning of Large Language Models · Rio de Janeiro, Brazil
</p>
