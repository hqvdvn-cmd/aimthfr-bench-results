# AIMTHFR benchmark results

[Р СѓСЃСЃРєР°СЏ РІРµСЂСЃРёСЏ](./README.ru.md) В· [Machine-readable metrics](./metrics.public.json)

AIMTHFR is an AI assistant for paid-creator direct messaging, evaluated with anonymized benchmark runs. This repository publishes metrics only, with no harness code, prompt templates, private catalogs, or conversation excerpts.

- **Quality improved:** the Benchmark v4.0 automated score rose from **77.8%** in Build 1 to **94.3%** in Build 3. External judging rose from **87.1%** to **99.3%**.
- **Reliability improved:** hard live chats went from **5/5 format retries to 0/5**, operator-router accuracy rose from **39.5% to 94.7%**, and the live prompt became **69.7% smaller**.
- **Production choice is measurable:** V4.1 Flash with medium reasoning passed **6/8** long chats versus **3/8** for V4.0 Flash, cost **$0.2702** versus **$0.3694** per 100 turns, and kept a **90.3%** trajectory-cache hit rate versus **48.0%**.

## Quality across releases

![Quality grew from 77.8% to 94.3% across three releases](./charts/01-release-progression.svg)

The same Benchmark v4.0 suite moved upward on automated score, external judging, natural writing, and long-chat completion. Build 3 reached **94.3%** automated score, **99.3%** external-judge pass, **100.0%** natural-writing score, and **5/6** multi-turn trajectories.

## Model head-to-head

![DeepSeek V4.1 Flash versus V4.0 Flash on quality, reliability, cost, and latency](./charts/02-model-head-to-head.svg)

V4.1 Flash leads on holdout quality, long-chat reliability, anti-slop craft, router accuracy, cache retention, and estimated cost. V4.0 Flash remains faster for a single turn.

## Reasoning paradox

![Single-turn reasoning score versus multi-turn stability](./charts/03-reasoning-paradox.svg)

The single-turn blind judge favored `reasoning=none` at **90.6**, while the multi-turn trajectory check favored V4.1 medium at **75.0% (6/8)**. Production reverted `none в†’ medium` after the long-chat stability check.

## Hardening and cache

![Before and after hardening plus KV-cache target](./charts/04-hardening-and-cache.svg)

Format retries fell from **5/5 to 0/5**, router JSON pass rate rose from **39.5% to 94.7%**, and the live prompt became **69.7%** smaller. The chart keeps the **90%** cache target visible across runs.

<details>
<summary>Detailed Benchmark v4.1 model comparison</summary>

Both arms ran on 2026-12-21 with `reasoning_effort=medium`, `k=1`, and the same 84-case Benchmark v4.1 suite. The suite contained 55 development cases, 29 holdout cases, 38 routing cases, 38 single-turn cases including 5 vision cases, and 8 multi-turn trajectories with 52 total turns across four anonymized personas.

| Metric | DeepSeek V4.1 Flash | DeepSeek V4.0 Flash | Notes |
|---|---:|---:|---|
| Composite automated score | **87.1%** | 86.1% | Unweighted mean across 8 scored axes |
| Total cases passed | **74/84 (88.1%)** | 73/84 (86.9%) | Combined routing, turns, and trajectories |
| Development / holdout | 83.6% / **96.6%** | **87.3%** / 86.2% | Holdout difference is 10.4 percentage points |
| Contract and format (`N=4`) | 100.0% (4/4) | 100.0% (4/4) | Tied |
| Operator router (`N=38`) | **94.7% (36/38)** | 92.1% (35/38) | |
| State and memory (`N=8`) | 75.0% (6/8) | **100.0% (8/8)** | |
| Compliance (`N=8`) | 62.5% (5/8) | **75.0% (6/8)** | |
| Plot and craft (`N=13`) | 92.3% (12/13) | 92.3% (12/13) | Tied |
| Vision (`N=5`) | 100.0% (5/5) | 100.0% (5/5) | First-try was 5/5 versus 4/5 |
| Multi-turn trajectories (`N=8`, 52 turns) | **75.0% (6/8)** | 37.5% (3/8) | 0/52 versus 3/52 failed turns |
| Anti-slop craft | **97.3%** | 91.8% | External judge |
| External judge pass | **96.3%** | 93.3% | |
| First-try / retry (`N=38`) | 97.4% / 2.6% | 97.4% / 2.6% | Tied |
| Single-turn latency p50 / p95 | 14.16 s / 36.03 s | **4.75 s / 11.58 s** | V4.0 is about 3Г— faster at p50 |
| Mean reasoning tokens / turn | 376.8 | 788.0 | |
| Cache hit, turns / trajectories | **66.2% / 90.3%** | 38.6% / 48.0% | Trajectory ranges 76.0вЂ“96.3% versus 34.0вЂ“70.2% |
| Estimated cost per 100 turns | **$0.2702** | $0.3694 | V4.1 is 26.9% lower |

Persona breakdown for the 46 non-routing cases:

| Persona | Cases | V4.1 pass / first-try | V4.0 pass / first-try |
|---|---:|---:|---:|
| Persona A | 27 | 77.8% / 95.5% | 85.2% / 100.0% |
| Persona B | 6 | 83.3% / 100.0% | 83.3% / 80.0% |
| Persona C | 7 | 100.0% / 100.0% | 85.7% / 100.0% |
| Persona D | 6 | 83.3% / 100.0% | 66.7% / 100.0% |

The V4.1 run analyzed 198 generated messages with a 31.6% top-emoticon share on Persona A, 0 adjacent identical openers, and 1/90 plan-to-output contradictions. V4.0 recorded 0/87 contradictions.

</details>

<details>
<summary>Release progression on Benchmark v4.0</summary>

Three builds used `deepseek-v4.1-flash`, medium reasoning, `k=1`, and the same judge on Benchmark v4.0. The suite had `N=76` cases, 54 development cases, 22 holdout cases, 34 routing cases, 36 single-turn cases including 2 vision cases, and 6 trajectories across Personas A and B.

| Build | Automated score | External judge | Cases passed | Holdout (`N=22`) | State and memory | Plot and craft | Trajectories (`N=6`) | Natural writing | First-try / retry |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Build 1 (2026-12-20) | 77.8% | 87.1% | 60/76 | 81.8% | 50.0% | 50.0% | 50.0% (3/6) | 87.1% | 91.7% / 8.3% |
| Build 2 (2026-12-20) | 91.3% | 97.1% | 68/76 | 90.9% | 91.7% | 87.5% | 66.7% (4/6) | 96.5% | 97.2% / 2.8% |
| Build 3 (2026-12-21) | **94.3%** | **99.3%** | 68/76 | 90.9% | 83.3% | **100.0%** | **83.3% (5/6)** | **100.0%** | 94.4% / 5.6% |

Build 3 reached 100.0% on plot and craft, natural writing, the format contract, compliance, and vision within v4.0. The harder v4.1 suite then measured 87.1% automated score and 75.0% trajectories on the same model, exposing remaining failure cases.

</details>

<details>
<summary>Reasoning study and the multi-turn check</summary>

The official DeepSeek API study used `deepseek-flash` on 2026-12-25. Stage B combined 38 synthetic v4.1 turns with 19 anonymized production slices for `N=57`, repeated `k=3` times for 171 trials per arm. The blind judge was `gemini-4-neon (high)`.

| Reasoning effort | Blind mean score | Recorded detail |
|---|---:|---|
| `none` | **90.56 / 100** | 92.18 completed-trial mean, case std 7.17, 168/171 completed, 98.25%, 0 critical defects, pass@3 100.0%, pass^3 94.74%, auto pass 96.49%, cache 89.26%, p50 4.41 s |
| `high` | 87.98 / 100 | Aggregate release-summary value |
| `medium` | 86.52 / 100 | Aggregate release-summary value |

On the 38-case router plus 8 trajectories at `reasoning_effort=none`, router accuracy was **94.7% (36/38)** and trajectory pass was **50.0% (4/8)**. The run used 997,489 prompt tokens, 880,256 cached tokens, 87.0% cache hit, 0 reasoning tokens, and 0/48 plan contradictions. Three trajectories contained four invalid-output schema failures. A later live multi-turn comparison returned the production default from `none` to `medium` because long-chat continuity and retry recovery were weaker at `none`.

</details>

<details>
<summary>Reliability, prompt size, cache, and vision measurements</summary>

| Engineering area | Before | After | Scope |
|---|---:|---:|---|
| Live prompt size | 54.6k characters | ~16.5k characters (**в€’69.7%**) | 2026-12-13 to 2026-12-20 |
| Guided prompt size | ~80.2k characters | **в€’58.9%** | Phase-isolated static rules |
| Router prompt size | 15,952 bytes | 5,880 bytes (**в€’63.1%**) | 2026-12-13 |
| Cross-route static prefix sharing | 0.0% | **97.5%** (98.2% full system) | Static rules before route-specific tail |
| Operator router in official JSON mode | 39.5% | **94.7% (36/38)** | 2026-12-25 |
| Format-repair retries on 5 hard live cases | **5/5** | **0/5** | First-try pass 0% в†’ 80%, cache 90.8% |
| Two-step vision pipeline | вЂ” | **5/5 (100%)** on v4.1, **2/2** on v4.0 | Extractor used minimal reasoning; first-try 5/5 versus 4/5 |

Warm cache references were 95.4% on the Benchmark v3.0 clean run (`N=58`), 90.3% on V4.1 trajectories, 89.26% on the 171-trial Stage B study, and 87.0% on the router plus trajectories run. Live multi-turn writer retention in the two-step vision flow was about 94вЂ“97%. Cold isolated v4.1 vision cases (`N=5`) averaged 33.8% writer cache hit, with a 0.0вЂ“82.5% range.

</details>

<details>
<summary>Methodology, sample sizes, and limitations</summary>

All metrics correspond to recorded evaluation runs between 2026-11-26 and 2026-12-25. Persona identifiers are anonymized as Persona A through Persona D. Full suites v4.0, v4.1 A/B, and v4.2 router plus trajectories used `k=1`. Only the Stage B single-turn study used repeated trials with `k=3`.

The v4.0 and v4.1 A/B runs used a third-party OpenAI-compatible gateway. The v4.2 study used the official DeepSeek API, so latency and cache comparisons across those series include provider and runtime differences. The v4.1 A/B used 84 cases, with 55 development and 29 holdout. The v4.2 router plus trajectories used 46 cases. The Stage B study preserved full per-trial detail for `none`, while `high` and `medium` retain release-summary aggregates.

Persona A supplied 27 of 46 non-routing v4.1 cases and all 19 anonymized production slices in v4.2. Open cases included two routing misses in the `36/38` run, one offer-timing case, and multi-line formatting failures in one Persona D trajectory. Automated judges helped expose style and continuity regressions, but the final reasoning-mode decision also used live multi-turn operator review.

</details>\n