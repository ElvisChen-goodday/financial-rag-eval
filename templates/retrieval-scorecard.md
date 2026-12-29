# Retrieval Scorecard

Use this worksheet for any change to parsing, routing, filters, query representation,
index/chunking, retriever fusion, pool depth, or reranker.

## 1. Corpus and parse (L0)

| Item | Value | Evidence / file |
|---|---:|---|
| Documents / pages | `<...>` | |
| Tables / numeric cells | `<...>` | |
| Page alignment check | `<...>` | |
| Table structure loss check | `<...>` | |
| Gold present in parsed corpus | `<...> / <...>` | |

## 2. Route and candidate pool (L1)

| Item | Value | Oracle? | Notes |
|---|---:|---|---|
| Route recall / misroute / coverage | `<...>` | no | |
| Entity hit / miss rate | `<...>` | no | |
| Hard-filter pass / false-negative rate | `<...>` | no | |
| Candidate granularity (doc/page/passage/unit/cell) | `<...>` | — | |
| Pool size mean / p50 / p95 | `<...>` | no | |
| Candidate recall (mean fraction of gold) | `<...>` | no | |
| All-gold-in-pool | `<...>` | no | |
| Oracle candidate recall | `<...>` | **yes** | not deployable |
| Route / retrieval latency | `<...>` | no | |

## 3. Ranking / reranking (L2)

| Ranker | Pool | R@1 | R@3 | R@5 | R@10 | Hit@K | MRR | nDCG@K | p / CI |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Baseline `<...>` | `<...>` | | | | | | | | |
| Treatment `<...>` | `<...>` | | | | | | | | |

Rules:

- Compare on the **same questions and same candidate pool**;
- report pool size and whether the row is pure CE, RRF, or hybrid;
- report candidate recall separately from final top-K;
- report paired fixed/broken for Recall/Hit (not just the mean);
- do not compare in-record/oracle metrics with full-pool metrics.

## 4. Context assembly (L3)

| Item | Value |
|---|---:|
| Gold-in-context coverage | `<...>` |
| Context tokens / characters mean / p95 | `<...>` |
| Truncation count / rate | `<...>` |
| 5-page vs full-report control | `<...>` |
| Context cost (tokens / latency) | `<...>` |

## 5. Failure routing

If gold is not in the final candidate pool, stop tuning the reranker and check in this order:

1. Is gold in the parsed corpus/page?
2. Is the company/report/type route correct?
3. Did a metadata filter or entity rule remove it?
4. Does query representation match the gold row/table/page?
5. Does the index/chunk preserve row labels, headers, units, years?
6. Is the candidate pool deep enough? Does a deeper pool improve final top-K or only add noise?
7. Is the gold label ambiguous or wrong?

## 6. Decision notes

- Primary metric: `<...>`
- Guardrail: `<...>`
- Result: `<pass / reject / follow-up>`
- Negative results retained: `<...>`
