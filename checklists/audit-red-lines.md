# Audit Red Lines

Non-negotiable disclosure and evaluation rules for a financial-document RAG release.

## Metrics and claims

- Never present an **oracle** ceiling (gold document/page/evidence/candidate pool) as a
  deployed-pipeline result.
- Never mix `strict EM`, `strict exe`, `EM*`, `tolerant`, or different granularities
  (doc/page/passage/cell) in one unlabeled column.
- Never compare RAGAS `context_precision` / `context_recall` to qrels `Recall@K` as if they
  were the same metric.
- Never call a non-significant point estimate an improvement; report p/CI and paired
  fixed/broken.
- Never hide `unparsed`, refusals, over-refusals, or answer-length drift.
- Never quote `N fixed / 0 broken` without the metric, candidate pool, and run scope;
  zero observed breakage is not a guarantee.
- Never report `answer_correctness` from an uncalibrated LLM judge as a comparable paper
  result; state judge model/version, calibration, and directionality.

## Data and evaluation integrity

- Never tune on the held-out/test split.
- Never let gold answers or test labels enter the prompt or retriever.
- Never silently edit a frozen dataset; add a new version.
- Gold coordinates must be independent of the chunker and auditable.
- Report `n`, `n_valid`, missingness, and slice sizes.
- Keep negative results and rejected configurations in the artifact tree.

## Model and judge risks

- Disclose when generator and judge use the same model family.
- Do not use an LLM judge for exact numeric correctness; use deterministic execution or
  comparison.
- Report judge calibration against human review and state any length bias.
- Do not use `fixed/broken` from one metric as evidence for another metric.

## Cost, operations, and boundaries

- Report tokens, calls/rounds, and p50/p95 latency; context expansion is not free.
- State that offline validation is not third-party attestation, production monitoring, or
  compliance certification.
- State dataset licence and redistribution boundaries.
- State untested items and unresolved limitations explicitly.
