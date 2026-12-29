# Evaluation Card — `<release / component>`

> Copy this file for every model, prompt, retriever, reranker, or judge change.
> Fill the contract **before** running; fill results after; keep oracle/diagnostic rows
> visibly separate from deployed-pipeline rows.

## 1. Claim and scope

- **Claim:** `<component X changes metric M on population P vs baseline B>`
- **Owner:** `<name / role>`
- **Date / commit:** `<YYYY-MM-DD / sha>`
- **Decision requested:** `<ship / keep experimental / reject>`

## 2. Data and population

- **Dataset / version:** `<name, release, hash>`
- **Split:** `<company-level hold-out / dev / test>`
- **n:** `<total / per-slice>`
- **Slices:** `<numeric / narrative / table / text / multi-page / multi-gold / route hit-miss>`
- **Gold audit:** `<sampled? independent coordinates? adjudicated?>`
- **Leakage check:** `<no gold in prompt; no test tuning; no company overlap>`

## 3. Configuration

- **Retriever / index:** `<model, dim, chunk unit, index version>`
- **Router / filters:** `<type, threshold, entity handling>`
- **Reranker:** `<stock/fine-tuned, checkpoint, input text, max_len>`
- **Generator:** `<model, decoding, max tokens, prompt version>`
- **Judge:** `<model, prompt version, calibration artifact>`
- **K / pool size / context budget:** `<values>`
- **Seed / environment lock:** `<value>`

## 4. Retrieval and context

| Check | Result | Oracle? | Notes |
|---|---:|---|---|
| Pages / tables / cells in corpus | `<...>` | no | |
| Route recall / misroute / coverage | `<...>` | no | |
| Candidate recall (granularity: `<doc/page/passage/unit>`) | `<...>` | no | |
| All-gold-in-pool | `<...>` | no | |
| Pool size per query | `<mean / p50 / p95>` | no | |
| Recall@K | `<...>` | no | |
| Hit@K | `<...>` | no | |
| MRR | `<...>` | no | |
| nDCG@K | `<...>` | no | |
| Gold-in-context coverage | `<...>` | no | |
| Truncation rate / tokens | `<...>` | no | |
| Oracle ceiling (label clearly) | `<...>` | **yes** | not deployable |

## 5. Generation and judge

### Numeric / table tasks

- Strict exe / strict EM: `<...>`
- Tolerant: `<...>`
- EM* / F1: `<...>`
- `cov_full` / conditional accuracy: `<...>`
- unparsed / no_val: `<...>`
- Answer length / contract compliance: `<...>`

### Narrative tasks

- `answer_correctness`: `<...>`
- `faithfulness`: `<...>`
- `answer_relevancy`: `<...>`
- Key-point coverage / all-points: `<...>`
- Citation accuracy / unsupported claim rate: `<...>`
- Refusal / over-refusal / hard-soft: `<...>`
- Judge human agreement / `n_valid`: `<...>`
- Answer length distribution: `<...>`

## 6. Paired decision

| Metric | Baseline | Treatment | Delta | p / CI | Fixed | Broken |
|---|---:|---:|---:|---:|---:|---:|
| Primary: `<...>` | `<...>` | `<...>` | `<...>` | `<...>` | `<...>` | `<...>` |
| Guardrail: `<...>` | `<...>` | `<...>` | `<...>` | `<...>` | `<...>` | `<...>` |

- **Metric-specific fixed/broken note:** `<e.g. EM* 42/0; Tol 42/1; strict EM 32/1>`
- **Slice regressions:** `<...>`
- **Decision:** `<ship / reject / follow-up>` — reason: `<...>`

## 7. Cost and latency

- Tokens (input / output): `<...>`
- LLM calls / rounds per query: `<...>`
- Latency p50 / p95: `<...>`
- Cost per correct answer / per net-fixed answer: `<...>`
- Budget status: `<pass / fail>`

## 8. Limitations and boundaries

- Same generator/judge?: `<yes/no; model>`
- Subset scale / benchmark-specific caveat: `<...>`
- Directional comparison vs paper: `<yes/no; why>`
- Data licence / redistribution: `<...>`
- Unrun / untested items: `<...>`
- Negative results retained: `<...>`

## 9. Reproduction

```bash
# exact command(s)
<...>
```

- Result artifact: `<path>`
- Verifier / CI: `<path / URL>`
- Claim register row: `<id>`

## 10. Sign-off

- Retrieval owner: `<name / date>`
- Evaluation owner: `<name / date>`
- Audit owner: `<name / date>`
