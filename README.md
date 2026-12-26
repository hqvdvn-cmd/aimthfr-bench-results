# AIMTHFR Benchmark v4.2 · 96 of 103 cases passed

**English** · [Русский](./README.ru.md) · 26 December 2026 · Build `6bb00f05`

AIMTHFR is a conversational AI engine that remembers each persona’s history across messages and returns structured JSON replies. We test it on short exchanges and longer conversations to see which changes improve the replies, how long they take and what they cost.

![AIMTHFR v4.2 passed 93.2% of cases, including all 19 replies based on real chats and 6 of 8 multi-turn scenarios.](./charts/01-v42-headline.svg)

| Pass rate | Real chat samples | Median reply (p50) | Est. cost per 100 turns |
|---:|---:|---:|---:|
| **93.2%** | **19/19** | **4.39 s** | **$0.16** |

## How the benchmark grew

On the same 76 cases, the composite score rose from **77.8% to 94.3%** across three builds. We expanded the suite to 84 cases in v4.1, then added 19 replies based on real conversations in v4.2. Across those last two runs, median reply time fell from **14.16 s to 4.39 s** and estimated cost per 100 turns dropped by **40%**.

![Composite scores by build and test suite, with reply time, cost and cache reuse for v4.1 and v4.2.](./charts/02-project-evolution.svg)

## Which model held up in longer chats?

DeepSeek V4.1 Flash passed **6 of 8** multi-turn scenarios, twice as many as V4.0 Flash. In a separate blind test, turning reasoning off gave single replies the highest average score, yet only **4 of 8** longer scenarios passed at that setting. We went back to `medium` because conversations lost the thread more often with reasoning off.

![Flash models compared on holdout cases, longer chats and cache use. The blind test scored each reasoning setting separately.](./charts/03-model-and-reasoning.svg)

## Fewer retries and a look at cache use

After a routing fix, the engine chose the right response mode in **94.7%** of cases, up from **39.5%**. A separate fix eliminated format retries in all five chats that had needed them. Across the full v4.2 run, the cache supplied **87.9%** of input tokens, just below the 90% target.

![Pass rates before and after each fix, alongside cache hit rates for routing, multi-turn chats, single replies and the full run.](./charts/04-reliability-and-cache.svg)

## What still fails (7 of 103)

- **Routing (2)** — The engine missed a flag for an unsent item and confused a normal chat with an objection.
- **Single replies (3)** — It repeated a restricted payment term, chose an action that conflicted with the required next step and lost track of what someone had already seen when switching collections.
- **Longer chats (2)** — It mistimed an offer after a delivery correction. In another chat, it drifted out of character and made the offer too late.

<details>
<summary>Full v4.2 results by task and skill</summary>

| Task | Passed | Rate |
|---|---:|---:|
| Routing | 36/38 | 94.7% |
| Single replies | 54/57 | 94.7% |
| Multi-turn scenarios | 6/8 | 75.0% |
| **Total** | **96/103** | **93.2%** |

Of the 57 single replies, 35/38 synthetic and image-based cases passed, as did all 19 samples from real chats. Each real sample tests one reply. Skill checks can overlap, so their counts do not add up to 103.

| Skill | Passed | Rate |
|---|---:|---:|
| JSON format | 4/4 | 100% |
| Image understanding | 5/5 | 100% |
| Story and tone | 29/30 | 96.7% |
| Message routing | 36/38 | 94.7% |
| Safety rules | 9/10 | 90.0% |
| Conversation memory | 7/8 | 87.5% |
| Multi-turn scenarios | 6/8 | 75.0% |

All 52 turns in the longer scenarios completed without a runtime failure. A conversation can still fail if the engine loses the right tone or acts at the wrong time.

</details>

<details>
<summary>How to read the scores, timing and costs</summary>

The full v4.2 run used the official DeepSeek API (`deepseek-flash`, `medium`) and Gemini 3.8 Flash for images. We ran each case once across a suite covering four personas. Automated checks passed 64/68 development cases and 32/35 held-out cases. No external judge scored this run.

The **93.2% pass rate** counts cases. The **92.0% composite score** combines skill scores. The mix of cases and the runtime changed between suites, so the chart compares recorded runs and cannot isolate the effect of any one change.

The separate blind study ran each of 57 cases three times per setting. The mean scores were 90.56 for `none`, 86.52 for `medium` and 87.98 for `high`. Only `none` has a recorded median time (4.41 s). The other settings have summary scores only.

Cost per 100 turns is an estimate based on single replies. The chart rounds $0.2702 and $0.1628 to cents and calculates the reduction before rounding. The full v4.2 run, including routing and multi-turn scenarios, cost an estimated $0.1815. The overall cache rate counts cached input tokens across the run. The single-reply figures show the mean and median of individual rates. The dashed line marks a 90% target.

</details>

<details>
<summary>Download the public data</summary>

[metrics.public.json](./metrics.public.json) contains aggregate measurements and anonymized failure categories. It excludes conversation excerpts, private catalogs, prompt templates and the test harness.

</details>
