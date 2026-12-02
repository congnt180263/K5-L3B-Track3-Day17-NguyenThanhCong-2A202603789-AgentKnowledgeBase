# Benchmark results

25 questions · generator = MODEL_STRONG (`deepseek-ai/deepseek-v4.1-flash-1017`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 2 / 10 · fast 2 / 10

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 40% | 0% | 9.81 | 1.0 | 70 / 1071 | 0.0108 | 0 |
| flat | 92% | 93% | 2.62 | 1.0 | 1048 / 192 | 0.0040 | 0 |
| agentic | 96% | 92% | 8.66 | 2.3 | 2301 / 427 | 0.0089 | 0 |
| wiki | 72% | 88% | 3.90 | 1.0 | 3679 / 248 | 0.0098 | 0 |
| graph | 82% | 93% | 4.50 | 1.0 | 2807 / 256 | 0.0082 | 0 |
| hybrid | 84% | 98% | 4.52 | 1.0 | 2909 / 256 | 0.0084 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 50% | 75% | 100% | 75% | 75% | 75% |
| conflict (n=1) | 50% | 50% | 50% | 100% | 50% | 50% |
| cross_component (n=3) | 17% | 100% | 100% | 67% | 67% | 100% |
| multi_hop (n=4) | 62% | 88% | 88% | 62% | 88% | 75% |
| single_hop (n=13) | 35% | 96% | 100% | 69% | 85% | 85% |
| unanswerable (n=2) | 50% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 132 | 215005 / 294071 | 3278.2 | 3.3707 |
| graph | 110 | 121235 / 436877 | 3561.6 | 4.6112 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q03 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 0.0 | 0.0 |
| q04 | single_hop | 0.5 | 0.5 | 1.0 | 0.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q06 | multi_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 | 0.5 |
| q08 | single_hop | 1.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q09 | cross_component | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q10 | cross_component | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q11 | conflict | 0.5 | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 |
| q12 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q13 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q14 | cross_component | 0.0 | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 |
| q15 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q16 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q17 | multi_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 0.5 |
| q18 | multi_hop | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 | 0.5 |
| q19 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 0.0 | 0.0 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q21 | aggregation | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q24 | unanswerable | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
