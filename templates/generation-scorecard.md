# Generation Scorecard

Use this worksheet for prompt, model, LoRA, constraint, context-budget, or judge changes.
Always record whether the input context is **oracle** or **retrieved**.

## 1. Run header

| Item | Value |
|---|---|
| Dataset / split / n | `<...>` |
| Context condition | `oracle / retrieved / truncated / missing` |
| Generator / decoding | `<...>` |
| Prompt / output contract | `<...>` |
| Judge / version / calibration | `<...>` |
| Commit / config hash | `<...>` |

## 2. Correctness

### Numeric / table tasks

| Metric | Value | Notes |
|---|---:|---|
| Strict exe / strict EM | `<...>` | primary |
| Tolerant | `<...>` | formula: `<...>` |
| EM* | `<...>` | legacy; not paper strict EM |
| F1 | `<...>` | token-level |
| `cov_full` / conditional accuracy | `<...>` | coverage-conditioned |
| unparsed / no_val | `<...>` | separate bucket |

### Narrative tasks

| Metric | Value | Notes |
|---|---:|---|
| `answer_correctness` | `<...>` | reference-based |
| `faithfulness` | `<...>` | groundedness, not correctness |
| `answer_relevancy` | `<...>` | on-topic, not factuality |
| key-point coverage | `<...>` | required points |
| all-points coverage | `<...>` | strict full coverage |
| citation accuracy | `<...>` | cross-layer attribution |
| unsupported claim rate | `<...>` | |
| refusal / over-refusal | `<...>` | split by answerable/unanswerable |
| judge agreement / `n_valid` | `<...>` | human sample |

## 3. Judge validation

| Item | Value |
|---|---|
| Judge model / prompt version | `<...>` |
| Human sample size | `<...>` |
| Agreement / κ / ICC | `<...>` |
| False positives / false negatives | `<...>` |
| `n_valid` / missing | `<...>` |
| Same model as generator? | `<yes/no>` |
| Answer length caveat | `<...>` |

Do not use an LLM judge for exact numeric correctness. Use deterministic scorers first.

## 4. Paired comparison

| Metric | Baseline | Treatment | Delta | p / CI | Fixed | Broken |
|---|---:|---:|---:|---:|---:|---:|
| Primary: `<...>` | `<...>` | `<...>` | `<...>` | `<...>` | `<...>` | `<...>` |
| Guardrail: `<...>` | `<...>` | `<...>` | `<...>` | `<...>` | `<...>` | `<...>` |

Record metric-specific fixed/broken; e.g. a judge may be EM* 42/0 while Tol is 42/1
and strict EM is 32/1.

## 5. Cost and format

| Item | Value |
|---|---:|
| Input / output tokens | `<...>` |
| LLM calls / rounds per question | `<...>` |
| p50 / p95 latency | `<...>` |
| parse rate / format compliance | `<...>` |
| answer length vs contract | `<...>` |
| cost per correct answer | `<...>` |

## 6. Decision

- Result: `<ship / reject / follow-up>`
- Reason: `<...>`
- Limitations / untested items: `<...>`
- Oracle rows clearly excluded from headline: `<yes/no>`
