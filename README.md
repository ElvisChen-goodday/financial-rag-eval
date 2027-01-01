# Financial RAG Evaluation & Audit Framework

**A practical evaluation stack for financial-document RAG: retrieval, context, generation, judging, and release audit.**

> **Scope note.** This is a methodology repository synthesised from five public benchmark
> repositories. It is **not a sixth benchmark**, it introduces **no new experimental
> claims**, and every example below belongs to a linked source repository. See those
> repositories for raw artifacts, verifiers, and full limitations.

The framework is written for three roles:

- **Technical owner of retrieval**: locate the loss (parse → route → candidate pool → rank →
  context) and spend engineering effort on the cheapest lever.
- **AI evaluation**: define the metric contract, validate the gold data, calibrate judges,
  and run paired tests.
- **AI audit**: separate measured results from oracle/diagnostic rows, keep the evidence
  trail reproducible, and state what the numbers do not prove.

---

## The model in one diagram

```text
RETRIEVAL & CONTEXT TRACK
L0 corpus / parse
  → L1 route / candidate pool
  → L2 rank / rerank
  → L3 context assembly

GENERATION TRACK
L4 correctness
  → L5 groundedness / completeness / abstention / judge
  → L6 decision, cost, audit

Cross-cutting: measurement validity (metric contract, gold, judge, statistics)
```

### Three evaluation planes

| Plane | Question it answers | Primary artifact |
|---|---|---|
| **Measurement validity** | Is the ruler trustworthy? | Metric contract, gold audit, judge calibration, `n_valid` |
| **System performance** | Does the pipeline work? | Layered scorecard (retrieval + context + generation) |
| **Assurance & decision** | Should it ship? | Evaluation Card, claim register, reproducible release pack |

### Six-layer stack

| Layer | Core question | Primary metrics | Guardrail |
|---|---|---|---|
| **L0 Corpus / parse** | Is the gold evidence in the parsed corpus? | page/table/cell coverage, page alignment | duplicates, empty pages, table-structure loss |
| **L1 Route / candidates** | Did the gold item reach the candidate pool? | route recall / misroute, candidate recall, all-gold-in-pool | pool size, oracle vs deployed, filter false negatives |
| **L2 Rank / rerank** | Is it ranked high in the pool? | same-pool Recall@K, Hit@K, MRR, nDCG | stock vs fine-tuned CE, pure CE vs RRF, pool depth |
| **L3 Context assembly** | Did the evidence reach the model? | gold-in-context coverage, truncation rate | token budget, character/segment truncation, context cost |
| **L4 Correctness** | Is the answer correct? | strict exe / strict EM, tolerant, EM*, F1; narrative `answer_correctness` | unparsed, answer length, output contract |
| **L5 Grounding & behavior** | Is it grounded, complete, and appropriately abstained? | faithfulness, citation accuracy, key-point coverage, refusal / over-refusal, judge agreement | `n_valid`, judge calibration, same-model judge, hard/soft refusal |
| **L6 Decision & audit** | Should this ship, and is the claim reproducible? | fixed/broken, paired p/CI, cost, verifier/CI, claim register | negative results, data licence, unresolved limitations |

RAGAS is placed inside this stack, not above it:

- **Retrieval/context track**: `context_precision`, `context_recall`
- **Generation track**: `faithfulness`, `answer_relevancy`, `answer_correctness`

The traditional qrels metrics (`Recall@K`, `Hit@K`, `MRR`, `nDCG`, candidate recall) remain
separate from RAGAS context metrics.

---

## Release gates

| Gate | Must answer | Artifact |
|---|---|---|
| **G0 Contract** | What claim, population, primary metric, guardrail, and decision rule are fixed before running? | Evaluation contract |
| **G1 Data & leakage** | Are splits clean, gold audited, labels independent of chunking, leaks ruled out? | Data audit |
| **G2 Retrieval ceiling** | Is gold in the parsed corpus and candidate pool? If not, why? | Retrieval scorecard |
| **G3 Controlled A/B** | Does the component improve against a relevant baseline on the same pool, with paired evidence? | Ablation record |
| **G4 Generation & judge** | Are correctness, grounding, completeness, abstention, and judge calibration valid? | Generation scorecard |
| **G5 Release & audit** | Is the claim reproducible, costed, limited, and signed off? | Evaluation Card + Claim Register |

A negative result or a non-significant improvement passes the process as a documented
decision; it simply does not become a shipped claim.

---

## The five evidence repositories

| Repository | What it calibrates | Example anchor (see source README) |
|---|---|---|
| [finrank-baselines](https://github.com/ElvisChen-goodday/finrank-baselines) | Retrieval ceiling and structured priors | 1,185 queries / 5,230 passages; **oracle** metadata filtering **+23.03pp R@10** on the same Hybrid RRF method (37.91 → 60.94; ticker/year/doc_type assumed known; unfiltered best 40.79) vs reranking +2.47pp |
| [ledger-eval](https://github.com/ElvisChen-goodday/ledger-eval) | Metric convention, reranker necessity, context cost | `rel==2` vs `rel>=1` shifts recall ~12pp on identical predictions; stock CE 21.15 < no CE 24.26, fine-tuned 37.10; 5 pages 71% vs full report 90% |
| [finqa-table-qa](https://github.com/ElvisChen-goodday/finqa-table-qa) | Executable table QA and strict judging | dev 883; strict exe 61.38%, tolerant 62.74%, `cov_full` 81.1%; 28.5 candidate units/query; pruning to 24 loses 4.4% of gold numbers |
| [finlongdocqa-rag](https://github.com/ElvisChen-goodday/finlongdocqa-rag) | Re-retrieval, two-state judge, regression accounting | 1,162 held-out questions / 97 companies (300 design questions excluded); Tol 47.85→50.34; strict EM 37.95→39.93; EM* 30/0 (Tol 30/1, strict 23/0); full 1,462 exploratory residual: 88.4% of unresolved cases have gold absent from the 20-page pool |
| [finder-bench](https://github.com/ElvisChen-goodday/finder-bench) | Routing, mixed narrative/numeric evaluation, judge caveats | 679 held-out questions; 497 10-Ks / 77,082 pages; DeBERTa router 38 ms median, numeric recall 88.6%, narrative misroute 6.3%; RAGAS answer_correctness 0.464, faithfulness 0.901; pure CE 59.4% > RRF 54.5%; dense100 −8.1pp |

These are **complementary test benches**, not one additive leaderboard. Their scales, task
shapes, splits, and metric conventions differ; see each repository before quoting a number.

### Verification and reproducibility

Each benchmark repository ships an offline `verify_results.py` and a GitHub Actions
`verify-results` workflow. Click a badge to open the latest run, or open the verifier for
the exact checks. This framework repository is documentation-only and introduces no new
measurements.

| Repository | Offline verifier | CI status |
|---|---|---|
| [finrank-baselines](https://github.com/ElvisChen-goodday/finrank-baselines) | [verify_results.py](https://github.com/ElvisChen-goodday/finrank-baselines/blob/main/verify_results.py) | [![verify-results](https://github.com/ElvisChen-goodday/finrank-baselines/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/ElvisChen-goodday/finrank-baselines/actions/workflows/verify.yml) |
| [ledger-eval](https://github.com/ElvisChen-goodday/ledger-eval) | [verify_results.py](https://github.com/ElvisChen-goodday/ledger-eval/blob/main/verify_results.py) | [![verify-results](https://github.com/ElvisChen-goodday/ledger-eval/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/ElvisChen-goodday/ledger-eval/actions/workflows/verify.yml) |
| [finqa-table-qa](https://github.com/ElvisChen-goodday/finqa-table-qa) | [verify_results.py](https://github.com/ElvisChen-goodday/finqa-table-qa/blob/main/verify_results.py) | [![verify-results](https://github.com/ElvisChen-goodday/finqa-table-qa/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/ElvisChen-goodday/finqa-table-qa/actions/workflows/verify.yml) |
| [finlongdocqa-rag](https://github.com/ElvisChen-goodday/finlongdocqa-rag) | [verify_results.py](https://github.com/ElvisChen-goodday/finlongdocqa-rag/blob/main/verify_results.py) | [![verify-results](https://github.com/ElvisChen-goodday/finlongdocqa-rag/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/ElvisChen-goodday/finlongdocqa-rag/actions/workflows/verify.yml) |
| [finder-bench](https://github.com/ElvisChen-goodday/finder-bench) | [verify_results.py](https://github.com/ElvisChen-goodday/finder-bench/blob/main/verify_results.py) | [![verify-results](https://github.com/ElvisChen-goodday/finder-bench/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/ElvisChen-goodday/finder-bench/actions/workflows/verify.yml) |

---

## Repository map

| File | Use it for |
|---|---|
| [evaluation-framework.md](evaluation-framework.md) | Full layer-by-layer methodology, metric definitions, gates, and anti-patterns |
| [templates/evaluation-card.md](templates/evaluation-card.md) | One-page release card for a model/prompt/retriever change |
| [templates/claim-register.csv](templates/claim-register.csv) | Claim-to-artifact-to-limitation register for audit |
| [templates/retrieval-scorecard.md](templates/retrieval-scorecard.md) | Retrieval/context experiment worksheet |
| [templates/generation-scorecard.md](templates/generation-scorecard.md) | Generation experiment worksheet |
| [checklists/retrieval-gate.md](checklists/retrieval-gate.md) | G0–G2 retrieval checklist and failure tree |
| [checklists/generation-gate.md](checklists/generation-gate.md) | G3–G5 generation, judge, and release checklist |
| [checklists/audit-red-lines.md](checklists/audit-red-lines.md) | Non-negotiable disclosure and red lines |
| [docs/case-studies.md](docs/case-studies.md) | Retrospective application to the five source repositories (self-audit, not a leaderboard) |

---

## Quick start

1. **Write the contract first** using the Evaluation Card; freeze dataset, split, metric
   definitions, model/prompt/judge versions, and decision rule.
2. **Audit the data and gold**: company-level hold-out, gold coordinates independent of
   chunking, qrels sampling, leakage check.
3. **Run the retrieval gate**: gold in parsed corpus → route/filter → query/index →
   candidate pool → rank. Do not tune generation when retrieval already lost the gold.
4. **Evaluate generation under two context conditions**: oracle evidence and retrieved
   context. Use deterministic scorers first; calibrate LLM judges for narrative.
5. **Run controlled A/Bs**: same questions, same pool, one variable, paired fixed/broken,
   p/CI, cost, and slice checks.
6. **Publish the evidence pack**: per-question artifacts + verifier/CI + Evaluation Card +
   Claim Register + limitations.

A useful rule from the source work: **a component ships only when its contribution is
demonstrated against a relevant baseline, and regressions are counted alongside
improvements.** “0 observed broken” is an empirical result, not a guarantee.

---

## Boundaries

- This is an **offline validation methodology**, not a production monitoring system, a
  third-party audit attestation, or a compliance certification.
- It does not redistribute benchmark data, raw filings, or model weights.
- Examples are **benchmark-specific**; do not treat them as universal thresholds or SOTA
  claims. Some source numbers are subset-scale or directional and are marked as such there.
- Templates are starting points: adapt slices and thresholds to the target domain and
  keep them versioned.
