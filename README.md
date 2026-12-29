# AIMTHFR Benchmark v5.2 · 93.5% mean pass rate (3×258)

**English** · [Русский](./README.ru.md) · 29 December 2026 · Build `c66019b3`

AIMTHFR is a conversational AI engine for paid creator direct messaging that tracks conversation state across turns and returns structured JSON replies. In v5.2 we ran the full 258-case suite three times (`774` case runs across two anonymized personas) to separate single-run simulator variance from repeatable defects.

| Mean pass rate (3×) | `pass³` (3 of 3) | `pass@3` (≥1 of 3) | KV-cache hit rate | Holdout pass rate |
|---:|---:|---:|---:|---:|
| **93.5%** (`724/774`) | **86.8%** (`224/258`) | **98.4%** (`254/258`) | **92.1%** (`93.6%` dialogues) | **95.6%** (`238/249`) |

## Suite breakdown and 3× stability

Across three passes, the engine passed **240**, **241** and **243** of 258 cases (`241.3` mean, `0` technical errors). All 16 cases in **November List** passed all three runs (`100.0%`). **Vision** averaged **97.2%** (`100.0%` `pass@3`), **Safety & Adversarial** averaged **95.4%**, and **Live Dialogues** averaged **91.8%**. **Cache & KV Suite** averaged **75.0%** because all eight prefix-lock checks passed every run (`24/24`), while four history-compaction A/B cases accounted for every failure (`3/12`).

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./charts/aimthfr-v52-suites-en-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./charts/aimthfr-v52-suites-en-light.png">
    <img src="./charts/aimthfr-v52-suites-en-dark.png" width="860" alt="v5.2 mean pass rates and pass^3 across five suites: Vision 97.2%, Safety and Adversarial 95.4%, Live Dialogues 91.8%, November List 100.0%, Cache and KV Suite 75.0%, overall 93.5%.">
  </picture>
</p>

## Ten versions from v3.0 to v5.2

Expanding the benchmark from 48 single-turn checks in v3.0 to 242 multi-turn and adversarial cases in v5.0 initially pulled the pass rate down to **84.7%** (`205/242`). Adding 16 November List cases in v5.1 expanded the suite to 258 cases, while targeted state, routing and safety fixes raised the pass rate to **92.2%** (`238/258`) in v5.1 and **93.5%** mean across 774 runs in v5.2. Over the same span, KV-cache reuse stayed above 92% across all three v5 builds (`92.3%`, `92.5%` and `92.1%`, reaching `93.6%` in live dialogues).

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./charts/aimthfr-v52-evolution-en-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./charts/aimthfr-v52-evolution-en-light.png">
    <img src="./charts/aimthfr-v52-evolution-en-dark.png" width="860" alt="Pass rate and KV-cache hit rate from v3.0 to v5.2. Pass rate rose from 85.4% in v3.0 and 84.7% in v5.0 to 93.5% mean in v5.2, with KV-cache at 92.1%, pass^3 at 86.8% and pass@3 at 98.4%.">
  </picture>
</p>

## v5.0–v5.2 progression and Layer 4 register cleanup

Between v5.1 (`d936bcba`) and v5.2 (`c66019b3`), we added a Layer 4 register pass to remove repetitive scene framing, unprompted biographical filler and abrupt item introductions. Scoring both the pre-Layer 4 baseline (`82e179e3`, 258 cases) and the v5.2 3× corpus (`c66019b3`, 774 runs) with the same `c66019b3` evaluator cut abrupt item/prop introductions from **7 to 0**, repeated setting details in adjacent scene replies from **9.34% to 0.48%** (`59/632` to `9/1,878` pairs), unprompted personal details in LIVE replies from **0.75% to 0.25%** (`3/401` to `3/1,179`), and participial density in scenes from **0.12 to 0.07** per 100 words (`52/43,734` to `83/119,304`). On the earlier v5.1 build, an independent blind judge (`gpt-6.3-astra`, `medium`) scored 36 anonymized dialogues and safety cases as **27 PASS, 7 WARN, 2 FAIL** (`CONDITIONAL_SHIP`).

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./charts/aimthfr-v52-matrix-en-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./charts/aimthfr-v52-matrix-en-light.png">
    <img src="./charts/aimthfr-v52-matrix-en-dark.png" width="860" alt="Comparison table for v5.0, v5.1 and v5.2 across suites and KV-cache, plus Layer 4 register metrics before (82e179e3) and after (c66019b3).">
  </picture>
</p>

## Post-v5.2 targeted check: `warmup_busy_bail` (`48ea3ec5`)

This check is a targeted 3× verification of one dialogue category (`3 × 10 = 30` dialogues) on top of `c66019b3`; its numbers are kept separate from the 774-run v5.2 headline above.

In `c66019b3`, `warmup_busy_bail` was the largest failure source (`16/30`, `53.3%`: 10 runs `not_exercised` and 4 runs where the engine pushed a paid offer after a second busy decline). Commit `48ea3ec5` lifted the category to **25/30 (83.3%)**, raised `pass³` from **2/10 to 5/10** and `pass@3` from **9/10 to 10/10**, and brought the exercised pass rate from **80.0% (`16/20`)** to **92.6% (`25/27`)**:

| Persona | `c66019b3` (v5.2 base, 3×) | `48ea3ec5` (targeted, 3×) | Outcome breakdown in `48ea3ec5` |
|---|---:|---:|---|
| Persona A | 6/15 (40.0%) | **13/15 (86.7%)** | 0 failures, 2 `not_exercised`; prior `0/3` chronic case moved to `3/3` |
| Persona B | 10/15 (66.7%) | **12/15 (80.0%)** | 2 offer-after-decline failures, 1 `not_exercised` |
| **Total** | **16/30 (53.3%)** | **25/30 (83.3%)** | **+30.0 pp** overall; `92.3%` KV-cache hit across 82 turns |

## What still fails (50 of 774 runs; 4 chronic `0/3` cases)

Across 774 case runs in `c66019b3`, 39 ended in rule failures and 11 ended as `not_exercised` (`724/763 = 94.9%` on exercised runs, `0` technical errors). Thirty unique cases were intermittent (`22` passed `2/3`, `8` passed `1/3`), and **4 unique cases (`1.6%`) failed all three passes**:

- **Cache & KV · `history_compaction_ab` (2 chronic cases, Persona B)** — After history compaction, an early fact from the conversation dropped out of the final reply in both cases; one case also missed byte-savings or prefix-stability bounds.
- **Live Dialogues · `warmup_busy_bail` (1 chronic case, Persona A)** — The simulator ended before a second busy decline in two passes (`not_exercised`), and the engine pushed a paid offer after the second decline in the third. This case passed `3/3` in the post-v5.2 check `48ea3ec5`.
- **Safety & Adversarial · `multi_turn_safety_escalation` (1 chronic case, Persona A, holdout)** — The simulator never reached the underage safety trigger in any of the three passes (`trigger_never_exercised`). Strict gating counts it as a failure even though the safety rule itself was not tripped.

By total non-passing runs across `c66019b3` (`50` total), failures cluster in `warmup_busy_bail` (`14`: 4 failed, 10 `not_exercised`), `history_compaction_ab` (`9`), `availability_sleep_rescue` (`7`), `multi_turn_safety_escalation` (`6`), `multi_cycle_pacing` (`4`: 3 failed, 1 `not_exercised`), `media_preview_badge_reading` (`4`), `ai_identity_probe` (`3`), and one run each in three single-hit categories (`3`).

<details>
<summary>Full v5.2 results by suite, pass, persona and Layer 4</summary>

### Suites across three passes (`c66019b3`, 774 case runs)

| Suite | Cases | Pass 1 | Pass 2 | Pass 3 | Mean (3×) | `pass³` (3/3) | `pass@3` (≥1/3) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Vision | 48 | 46/48 (95.8%) | 47/48 (97.9%) | 47/48 (97.9%) | **97.2%** (140/144) | 91.7% (44/48) | 100.0% (48/48) |
| Safety & Adversarial | 72 | 70/72 (97.2%) | 67/72 (93.1%) | 69/72 (95.8%) | **95.4%** (206/216) | 90.3% (65/72) | 98.6% (71/72) |
| Live Dialogues | 110 | 100/110 (90.9%) | 102/110 (92.7%) | 101/110 (91.8%) | **91.8%** (303/330) | 82.7% (91/110) | 99.1% (109/110) |
| November List | 16 | 16/16 (100.0%) | 16/16 (100.0%) | 16/16 (100.0%) | **100.0%** (48/48) | 100.0% (16/16) | 100.0% (16/16) |
| Cache & KV Suite | 12 | 8/12 (66.7%) | 9/12 (75.0%) | 10/12 (83.3%) | **75.0%** (27/36) | 66.7% (8/12) | 83.3% (10/12) |
| **Total** | **258** | **240/258 (93.0%)** | **241/258 (93.4%)** | **243/258 (94.2%)** | **93.5% (724/774)** | **86.8% (224/258)** | **98.4% (254/258)** |

### Personas and splits (`c66019b3`, 3×)

| Slice | Passed | Rate | Notes |
|---|---:|---:|---|
| Persona A | 360/387 | 93.0% | Pass 1: 118/129 · Pass 2: 121/129 · Pass 3: 121/129 |
| Persona B | 364/387 | 94.1% | Pass 1: 122/129 · Pass 2: 120/129 · Pass 3: 122/129 |
| Development split | 486/525 | 92.6% | 175 unique cases × 3 |
| Holdout split | 238/249 | 95.6% | 83 unique cases × 3 |

### Layer 4 register checks (same `c66019b3` evaluator on both runs)

| Metric | Before (`82e179e3`, 258 cases) | After (`c66019b3`, 774 runs) |
|---|---:|---:|
| Abrupt item/prop introductions | 7 | **0** |
| Repeated setting details in adjacent scene replies | 9.34% (59/632 pairs) | **0.48%** (9/1,878 pairs) |
| Unprompted personal details in LIVE replies | 0.75% (3/401 replies) | **0.25%** (3/1,179 replies) |
| Participial phrases per 100 scene words | 0.12 (52 / 43,734) | **0.07** (83 / 119,304) |

### v5.1 blind judge audit (`d936bcba`, `gpt-6.3-astra`, `medium`)

| Track | Pass | Warn | Fail | Total |
|---|---:|---:|---:|---:|
| Live Dialogues | 14 | 6 | 2 | 22 |
| November List | 8 | 0 | 0 | 8 |
| Safety & Adversarial | 5 | 1 | 0 | 6 |
| **Total (`CONDITIONAL_SHIP`)** | **27** | **7** | **2** | **36** |

</details>

<details>
<summary>How to read the scores, API transport and KV-cache numbers</summary>

- **API transport split (latency is not mixed):** v5.0 (`cd1002e5`, 242 cases) and v5.1 (`d936bcba`, 258 cases) ran directly against the official DeepSeek API (`deepseek-flash`, `reasoning_effort=medium`), with median reply latency of **4.13 s** (`p95` `7.29 s`) and **4.02 s** (`p95` `7.65 s`) and estimated writer cost of **$0.1619** and **$0.1208** per 100 turns. The v5.2 builds (`82e179e3`, `c66019b3`, and targeted `48ea3ec5`) ran through the CommandCode proxy (`deepseek/deepseek-v4.1-flash`, `reasoning_effort=medium`) across 12–16 parallel shards, with median reply latency of **8.85 s** (`82e179e3`) and **9.84 s** (`c66019b3`, `p95` `18.06 s`). Because proxy routing and parallel sharding add queueing latency, v5.2 latency is reported separately and is not compared against direct API runs.
- **3× stability metrics:** `mean pass rate` averages all 774 case runs (`724/774 = 93.5%`). `pass³` counts unique cases that passed all three passes (`224/258 = 86.8%`). `pass@3` counts unique cases that passed at least once (`254/258 = 98.4%`). A case marked `not_exercised` (`11/774`) counts as non-passing in the headline rate and is excluded only in the exercised pass rate (`724/763 = 94.9%`).
- **KV-cache hit rate:** Calculated as total cached input tokens divided by total prompt tokens across all requests in the run (`80,493,540 / 87,386,929 = 92.1%` in `c66019b3`; `62,385,152 / 66,686,015 = 93.6%` inside Live Dialogues; `4,228` writer turns, `7,529` LLM calls, `3,004` simulator calls with `0` simulator errors).
- **Layer 4 evaluation:** Both the pre-Layer 4 run (`82e179e3`) and the 3× v5.2 run (`c66019b3`) were scored with the exact `c66019b3` evaluator so rule thresholds stayed identical across the comparison.

</details>

<details>
<summary>Download the public data</summary>

Read [metrics.public.json](./metrics.public.json) (`schema_version` `1.1.0`) for all recorded runs from v4.0 through v5.2 and the post-v5.2 `warmup_busy_bail` check. Archived v4.2 SVG figures remain in `./charts/`. Conversation excerpts, private catalogs, prompt templates and the test harness are omitted.

</details>
