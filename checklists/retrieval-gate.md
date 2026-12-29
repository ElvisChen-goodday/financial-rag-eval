# Retrieval Gate Checklist (G0–G2)

Use before any generation or reranker tuning. If gold is absent from the candidate pool,
fix retrieval first.

## G0 — Evaluation contract

- [ ] Claim is written and falsifiable.
- [ ] Population, split, and slice definitions are fixed.
- [ ] Primary metric and guardrail metrics are defined with formulas.
- [ ] Candidate pool size, K, and context budget are fixed.
- [ ] Decision rule (p-value/CI, fixed/broken, cost ceiling) is declared before running.

## G1 — Data, gold, leakage

- [ ] Split is company-level hold-out; no company appears on both sides.
- [ ] Gold coordinates are independent of the current chunker (page/table/row/cell/span/program).
- [ ] qrels/gold sampled and audited; `references` vs `answer` separated.
- [ ] No gold in prompt or retriever; no test tuning.
- [ ] `n_valid`, missing rates, and dataset version/hash are recorded.
- [ ] Data licence / redistribution boundary is documented.

## G2 — Retrieval ceiling

- [ ] Parsed corpus contains the gold page/table/cell (L0 check).
- [ ] Route is correct (company/report/question type); route recall/misroute reported.
- [ ] Hard filters checked for false negatives; soft priors vs hard filters documented.
- [ ] Query representation checked: entity, fiscal year, metric, unit, aliases, multi-hop.
- [ ] Index/chunk preserves row labels, headers, units, and provenance.
- [ ] Candidate recall and all-gold-in-pool reported before final Recall@K.
- [ ] Pool depth / candidate count reported; pool expansion tested against a fixed reranker.
- [ ] Oracle rows are labelled and excluded from deployed headline.
- [ ] Gold label audit completed for misses that cannot be explained by retrieval.

## Failure tree

```text
gold absent from final pool
  ├─ not in parsed corpus?        → fix parsing/corpus/page alignment
  ├─ route/filter removed it?     → fix entity/alias/year parse; soften hard filter
  ├─ query/index mismatch?        → fix query representation or table/chunk text
  ├─ pool too shallow?            → test deeper pool; re-check final top-K, not only candidate recall
  └─ gold label ambiguous/wrong?  → audit/adjudicate gold; do not tune retriever to bad labels
```

## Pass condition

- Retrieved candidate recall and final ranking metrics are reproducible from artifacts;
- every claim has an oracle/deployed label;
- no unresolved leakage or gold-coordinate issue.
