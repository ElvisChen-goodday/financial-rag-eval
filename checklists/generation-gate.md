# Generation Gate Checklist (G3–G5)

Use after the retrieval gate passes. Fix context conditions and one generation variable at
a time.

## G3 — Controlled A/B

- [ ] Same questions, same candidate pool, same K, same context budget, same judge.
- [ ] Only one variable changed (prompt, model, constraint, LoRA, retry policy, etc.).
- [ ] Deterministic scorer is primary for numeric/table tasks.
- [ ] Paired `fixed / broken` recorded, not only the mean delta.
- [ ] p-value/CI and slice regressions reported.
- [ ] Cost (tokens, calls, rounds, latency) reported.
- [ ] Negative or non-significant result is kept as a valid outcome.

## G4 — Generation and judge

- [ ] Context condition labelled: `oracle` / `retrieved` / `truncated` / `missing`.
- [ ] Strict and tolerant metrics reported together; `unparsed` is a separate bucket.
- [ ] Narrative `answer_correctness`, `faithfulness`, and key-point coverage reported separately.
- [ ] Groundedness verified against context; citation accuracy and unsupported claim rate checked.
- [ ] Abstention measured on both unanswerable/missing-evidence and answerable cases.
- [ ] LLM judge calibrated on 50–100 human-reviewed items; agreement and `n_valid` reported.
- [ ] Same generator/judge model disclosed; answer-length caveat reported.
- [ ] No LLM judge used for exact numeric correctness.
- [ ] Oracle/diagnostic rows are excluded from deployed headline.

## G5 — Release and audit

- [ ] Primary metric/guardrail decision rule satisfied.
- [ ] Metric-specific fixed/broken is correct (do not quote one metric's count for another).
- [ ] `verify_results.py` or equivalent offline verifier passes; CI is green.
- [ ] Per-question artifacts and config hash are present.
- [ ] Evaluation Card and Claim Register updated.
- [ ] Limitations, negative results, data licence, and unrun items documented.
- [ ] Sign-off by retrieval owner, evaluation owner, and audit owner.

## Red-flag stops

- Claim only has a point estimate with p>0.05 and no guardrail benefit.
- A component improves the mean but increases `broken`.
- Judge was not calibrated or `n_valid` is hidden.
- Answer length / refusal policy changed without separate reporting.
- Oracle, ablation, or diagnostic row is present in the headline table.
