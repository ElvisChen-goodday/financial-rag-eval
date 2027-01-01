# Evaluation Framework — Financial-Document RAG

This document is the working specification behind the repository. It is deliberately
**task-first**: every metric answers a layer-specific question, and every gate has a
reproducible artifact.

> Examples are from the five linked benchmark repositories. Read those repositories for
> full methodology and limitations; this document does not create new measurements.

---

## 0. Non-negotiable rules

1. **Define the metric contract before running.**
   Fix: population, split, `n`, primary metric, guardrail metrics, tolerance/convention,
   judge model/prompt/version, candidate pool, K, context budget, and decision rule.
2. **Fix the context when evaluating generation.**
   Compare oracle evidence vs retrieved context. Never mix the two in one headline.
3. **Deterministic judging first.**
   Executable/numeric checks before LLM judges. LLM judges only for semantic claims,
   narrative quality, or completeness/groundedness after calibration.
4. **Same-pool, paired comparisons.**
   Compare retrievers/rerankers on identical questions and candidate sets; report
   fixed/broken, p-value or CI, and cost. A higher point estimate is not a decision.
5. **Label evidence grade.**
   Keep measured pipeline results, same-harness ablations, oracle/diagnostic ceilings, and
   untested hypotheses separate.
6. **Keep negative results.**
   A rejected configuration stays in the tree with its artifact and reason.

---

## 1. Evaluation contract

Before a run, write one page containing:

```text
Claim:          component X improves metric M on population P vs baseline B
Population:     dataset + split + slice definitions + n
Primary metric: one metric with exact formula and denominator
Guardrails:     broken count, unparsed, refusal, latency, token budget, slice non-regression
Protocol:       same pool, same context budget, same K, same judge, one variable changed
Decision rule:  paired test threshold, fixed/broken requirement, cost ceiling
Artifacts:      per-question JSONL, config hash, verifier command
```

If the claim cannot be falsified by a pre-declared result, do not run the comparison as an
evaluation.

---

## 2. Layer stack

### L0 — Corpus and parsing

**Question:** is the gold evidence actually present in the parsed corpus?

Primary metrics:

- page cover / table count / numeric-cell cover;
- page alignment (gold page vs parsed page);
- table-structure preservation (row/column/header/unit; GFM flattening exceptions).

Guardrails:

- duplicate pages, empty pages, missing numeric tokens;
- structure-loss audit for row-span / multi-level headers;
- gold coordinate independent of the current chunker.

Examples from the evidence base:

- FinLongDocQA: 219,631 pages, 133,662 tables, 3.6M numeric cells.
- FinDER: 497 10-Ks → 77,082 pages / 54,413 GFM tables.

### L1 — Route and candidate pool

**Question:** did the gold item reach the candidate pool?

Primary metrics:

- `route recall`, `misroute`, `route coverage`;
- `candidate recall = |gold ∩ pool| / |gold|` at the evaluated granularity;
- `all-gold-in-pool` (strict full coverage);
- pool size per query and oracle/deployed flags.

Guardrails:

- filter false negatives (hard ticker/year/doc_type filters);
- entity/alias miss rate; multi-entity false positives;
- oracle/deployed separation.

Evidence anchors:

- FinRank: known metadata filter 38.3 → 60.9 R@10 (+22.6pp); reranker +2.47pp.
- FinLongDocQA: dual path 15+15 → ~20.6 pages; top-5 all-gold coverage 44.0%;
  30+30 falls to 33.67%.
- FinQA: 28.5 candidate units/query; pruning to 24 loses 4.4% of gold numbers.
- FinDER: numeric R@5 46.3%; route 88.6% numeric recall / 6.3% narrative misroute /
  38 ms median; dense100 −8.1pp vs dense60.

**Failure tree:** parsed corpus → route/filter → query representation → index/chunk
structure → pool depth → gold label audit. Fix retrieval before tuning generation.

### L2 — Ranking and reranking

**Question:** within a fixed candidate pool, is the gold item ranked high?

Primary metrics:

- `Recall@K = |gold ∩ topK| / |gold|`, macro-averaged per query;
- `Hit@K`: 1 if any gold is in top-K, else 0;
- `MRR` (first relevant rank) and `nDCG@K` (graded, position-discounted);
- candidate recall and final top-K must be reported separately.

Guardrails:

- same candidate pool, same CE checkpoint, same K, same input text;
- stock vs fine-tuned CE; pure CE vs RRF;
- pool depth sweep; p-value/CI; latency.

Evidence anchors:

- LEDGER: stock CE 21.15 < no CE 24.26; fine-tuned CE 37.10 R@5.
- FinDER: base vs narrative R@5 46.0 → 54.5 on the 448-question paired retrieval ablation
  (p<0.0001); pure CE 59.4% > RRF 54.5%; dense100 51.3% < dense60 59.4%.
- FinRank: rerank +2.47pp vs metadata filter +22.6pp; provenance/depth effects.

### L3 — Context assembly

**Question:** did the retrieved evidence actually reach the model?

Primary metrics:

- gold-in-context coverage;
- context recall (RAGAS or custom);
- truncation count/rate, tokens/characters per query;
- context budget vs segment budget.

Guardrails:

- single-section truncation and post-concatenation truncation;
- `5 pages` vs `full report` control;
- separation of retrieval miss from context cut.

Evidence anchors:

- LEDGER: 5 pages 71% vs full report 90% (−19pp).
- FinLongDocQA: top-5 all-gold coverage 44.0%; 88.4% of residual errors have gold absent
  from the 20-page pool — a retrieval-coverage failure, not a judge failure.

### L4 — Generation correctness

**Question:** is the answer correct?

For numeric/table tasks:

- `strict EM` (normalised string equality);
- `strict exe` (execute program, compare `round(value, 5)` to gold execution value);
- `tolerant` (task-defined numeric tolerance, e.g. scale factors or relative tolerance);
- `EM*` (legacy rounding to gold decimal places), `F1` (token-level), `unparsed`.

For narrative tasks:

- `answer_correctness` (RAGAS or calibrated equivalent) against reference;
- human/rubric review for ambiguous or multi-reference answers.

Guardrails:

- report strict and tolerant together;
- do not count unparsed as a normal wrong answer without a separate bucket;
- report answer length, format compliance, and conditional correctness given gold in context.

### L5 — Grounding, completeness, abstention, judge reliability

**Question:** is the answer supported, complete, and appropriately abstained?

- **Groundedness:** `faithfulness`, citation accuracy, unsupported claim rate; every
  numeric/claim should trace to a page/row/cell/quote.
- **Completeness:** key-point coverage, multi-value coverage, all-points coverage,
  two-state `NONE / MISSING` gate where used.
- **Abstention:** refusal on unanswerable/missing-evidence cases; over-refusal on answerable
  cases; hard vs soft refusal; false-answer rate.
- **Judge reliability:** calibration against 50–100 human samples, agreement, `n_valid`,
  same-model generator/judge disclosure, answer-length caveat.

Evidence anchors:

- FinLongDocQA (1,162-question held-out test): two-state judge EM* 30 fixed / 0 broken; Tol 30/1; strict EM 23/0.
- FinDER: faithfulness 0.901; answer_correctness 0.464; `context_precision` valid n=604/679;
  batched faithfulness ~0.103 looser than stock RAGAS; answer_correctness implementation
  difference ±0.04; narrative answer median 148 words vs ≤90-word contract.
- FinQA: deterministic strict exe 61.38%, tolerant 62.74%, `cov_full` 81.1%.

### L6 — Decision and audit

**Question:** should this component ship, and can the claim be reproduced?

Metrics/artifacts:

- `fixed / broken` paired counts by metric;
- paired test p-value or CI; slice non-regression;
- tokens, calls, rounds, p50/p95 latency, cost per correct answer;
- `verify_results.py` + CI; per-question JSONL; config hash; claim register.

Examples:

- FinQA scale/control follow-ups: point estimates higher but p=0.48 / 0.445 → not promoted.
- FinLongDocQA: 30 fixed / 0 broken is EM*-specific on the 1,162 held-out test; Tol 30/1; strict EM 23/0; “0 broken”
  is observed, not a guarantee.
- Five source repositories ship offline verifiers and CI workflows.

---

## 3. Metric definitions

### Retrieval metrics

For query q with gold set G_q and top-K set T_q(K):

```text
Recall@K(q) = |G_q ∩ T_q(K)| / |G_q|
Hit@K(q)    = 1 if |G_q ∩ T_q(K)| > 0 else 0
```

Dataset values are macro-averaged over queries with non-empty gold. Candidate recall uses
the candidate pool instead of top-K. Always report: granularity (doc/page/passage/unit/cell),
gold definition, denominator, pool size, K, and whether the row is oracle or deployed.

- `MRR` — reciprocal rank of the first relevant item, averaged over queries.
- `nDCG@K` — graded relevance with position discount, normalised by the ideal ranking.
- `Hit@K` equals `Recall@K` only for single-gold queries.
- `Recall@K <= Hit@K` per query; multi-gold tasks must report both.

### Generation metrics

- **Strict EM** — normalised string equality; sensitive to trailing zeros/format.
- **Strict exe** — executable value equality after fixed rounding (FinQA: 5 decimals).
- **Tolerant** — explicit numeric tolerance; define formula and scale factors; not a
  substitute for strict.
- **EM*** — legacy metric rounding to the gold's decimal places; not the paper's strict EM.
- **F1** — token-level overlap on normalised strings; auxiliary, not primary for numerics.
- **answer_correctness** — RAGAS generation-side correctness against ground truth;
  directional if judge model is undisclosed/different; report version and calibration.
- **faithfulness** — statement-level support by context; not correctness and not
  completeness.
- **citation accuracy** — cited page/table/row/cell exists, supports the claim, and matches
  gold evidence where available; cross-layer attribution metric.
- **key-point coverage** — required-point coverage against a pre-built rubric/claim list;
  completeness, not correctness.
- **refusal / over-refusal** — separately on unanswerable/missing-evidence and answerable
  cases; hard vs soft refusal.

---

## 4. Data and gold standard

Four suites:

1. **Core held-out**: headline evaluation; never used for tuning. Examples: FinQA dev 883,
   LEDGER 2,000/10,000, FinRank 1,185/5,230, FinLongDocQA 1,162 test + 300 design / 97 held-out companies,
   FinDER 679 (574 narrative + 105 numeric).
2. **Slice suite**: numeric/narrative, table/text, multi-page, multi-value, multi-gold,
   route hit/miss, entity miss, document length, single/multi-hop.
3. **Robustness / abstention suite**: gold present, gold removed, wrong company/year, empty
   context, shuffled context, paraphrase, unanswerable/ambiguous.
4. **Regression suite**: previous failures and previously fixed items.

Gold requirements:

- coordinate independent of chunking (page/table/row/cell/span/program);
- company-level hold-out to prevent leakage;
- qrels/gold sampled and audited (references vs answer; ambiguous labels adjudicated);
- no gold in prompts or retriever; no tuning on test;
- frozen dataset version; new data goes into a new release, not a silent edit.

Minimum viable evaluation: 200–300 diagnostic questions for early iteration, but do not
claim 1–2pp differences without sufficient sample size and paired uncertainty estimates.

---

## 5. Scoring instruments (priority order)

1. **Deterministic scorer** — executables, numeric comparison, strict/tolerant EM; unit-test
   normalization, rounding, negative numbers, percentages, invalid programs.
2. **qrels retrieval scorer** — Recall/Hit/MRR/nDCG, candidate recall, route metrics; standard
   library/offline verifier; model not in the loop.
3. **Calibrated LLM judge** — narrative correctness, faithfulness, completeness, citation
   support; fix version/prompt; human calibration 50–100 items; report agreement and
   `n_valid`; never use for exact numeric correctness.
4. **Human audit** — rubric and claim-level review for qualitative/citation/abstention;
   blinded, double-coded where feasible; report inter-rater agreement.

---

## 6. Release gates in detail

### G0 Contract
Claim, population, primary metric, guardrails, protocol, decision rule, artifacts.

### G1 Data and leakage
Company-level split; gold audit; independent coordinates; no gold in prompt; no test tuning;
`n_valid` and missingness reported.

### G2 Retrieval ceiling
Report candidate recall/all-gold-in-pool before final Recall@K. If gold absent from pool,
diagnose: parse → route/filter → query/index → pool depth → gold label. Do not tune
reranker or judge to fix a retrieval miss.

### G3 Controlled A/B
Same questions, same pool, same K/context budget/judge; one variable changed; report paired
fixed/broken, p/CI, slice regressions, cost. Examples: metadata filter vs reranker; stock vs
fine-tuned CE; pure CE vs RRF; pool depth.

### G4 Generation and judge
Oracle vs retrieved context; deterministic correctness first; narrative judge calibrated;
completeness/abstention/format separated; answer length and same-model judge disclosed.

### G5 Release and audit
Claim reproducible by verifier/CI; cost and latency inside budget; limitations documented;
claim register updated; sign-off by retrieval owner, evaluation owner, audit owner.

---

## 7. Reporting: Evaluation Card and Claim Register

Every release produces:

1. **Evaluation Card** — claim, data/split, config hash, retrieval table, context coverage,
   generation table, paired decision, cost, oracle/diagnostic rows, limitations,
   reproduction command.
2. **Claim Register** — one row per public claim: dataset, population, metric, protocol,
   result file, verifier, limitation.

Keep oracle rows visibly separate from deployed rows. Keep negative results in the record.

---

## 8. Anti-patterns / red lines

- Reporting an oracle ceiling as a deployed-pipeline result.
- Mixing `rel==2` and `rel>=1`, strict/tolerant/EM*/Tol, or page/passage/cell granularity.
- Comparing RAGAS context metrics to qrels Recall@K as if they were the same thing.
- Using an LLM judge for exact numeric correctness.
- Calling a non-significant point estimate an improvement (e.g. p=0.48 / 0.445).
- Promoting a component because the average rose while `broken` count increased.
- Quoting `N fixed / 0 broken` without the metric and candidate pool; zero observed
  breakage is not a guarantee.
- Hiding unparsed answers, refusals, answer-length drift, same-model judge, or subset scale.
- Tuning on test; reusing a locked split as a dev set; silently changing a frozen dataset.
- Claiming third-party validation, production monitoring, or compliance certification from an
  offline benchmark.

---

## 9. Boundary

This framework covers offline validation of retrieval and generation quality for
financial-document RAG. It does **not** replace production monitoring, drift detection,
SLA/on-call, security/privacy review, data licensing review, or independent third-party
attestation. Those must be added explicitly for a production deployment.
