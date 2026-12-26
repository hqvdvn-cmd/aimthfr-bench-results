# AIMTHFR Evaluation Results (November–December 2026)

[Русская версия](./README.ru.md) · [Machine-readable metrics (`metrics.public.json`)](./metrics.public.json)

This report publishes empirical evaluation results for **AIMTHFR**, a multi-persona AI assistant for paid creator direct messaging. All personas are anonymized (`Persona A`–`Persona D`), and this package contains benchmark metrics only—no evaluation harness source code, prompt templates, private catalogs, or conversation excerpts.

Three operational findings govern the production configuration:

1. **DeepSeek V4.1 Flash beat DeepSeek V4.0 Flash on multi-turn reliability and cost despite being 3× slower per turn.** In the symmetric Benchmark v4.1 run (`N=84`, `k=1`, `medium` reasoning), V4.1 Flash completed 52/52 simulated multi-turn steps (`6/8` trajectories passed) with 90.3% trajectory KV-cache hit rate ($0.2702 per 100 turns). V4.0 Flash ran 3.0× faster (4.75 s vs 14.16 s median), yet dropped 3 of 52 multi-turn steps to empty or unavailable responses (`3/8` trajectories passed) and cost $0.3694 per 100 turns because its trajectory cache hit rate stayed at 48.0%.
2. **Single-turn blind quality scores and multi-turn production stability diverged on `reasoning_effort`.** On the official DeepSeek API (`deepseek-flash`), disabling reasoning (`none`) won the blind-judged single-turn benchmark (`90.56/100` across `57 × 3 = 171` trials, 4.41 s median latency) over `high` (`87.98`) and `medium` (`86.52`). When tested across 8 multi-turn trajectories (`6–7` turns each), however, `none` passed only `4/8` deterministic checks and produced 4 invalid-card turn failures, and live multi-turn A/B testing confirmed plot drift and weaker retry self-correction. Production defaults therefore reverted from `none` back to `medium`.
3. **Prefix engineering and constrained-output hardening removed the main latency and retry bottlenecks.** Compressing the live-chat system prompt by 69.7%, isolating volatile per-turn context from the static prefix, decoupling screenshot reading into a 2-step vision pipeline, and appending a sanitized trailing format reminder eliminated format-repair retries (`5/5 -> 0/5`) on the hardest multi-turn live-chat failure cases while keeping KV-cache hit rates between 87.0% and 95.4%.

---

## 1. Model A/B: DeepSeek V4.1 Flash vs DeepSeek V4.0 Flash (Benchmark v4.1)

After iterative tuning drove the earlier Benchmark v4.0 suite (`N=76`) to 94.3% automated pass and 99.3% external-judge pass (Section 3), a harder v4.1 suite (`N=84`: 55 dev / 29 holdout) was introduced across four anonymized creator personas (`Persona A`–`Persona D`). It covers 38 operator-intent routing cases, 38 single-turn scenarios (including 5 multimodal screenshot cases), and 8 simulated multi-turn conversations (`6–7` turns each, 52 total turns).

Both arms ran on 2026-12-21 under identical runtime settings (`reasoning_effort=medium`, `k=1`, third-party OpenAI-compatible gateway, external judge `gemini-helium`).

![DeepSeek V4.1 Flash vs DeepSeek V4.0 Flash on Benchmark v4.1](./charts/01-model-comparison.svg)

| Metric | DeepSeek V4.1 Flash (`medium`) | DeepSeek V4.0 Flash (`medium`) | Notes |
|---|---:|---:|---|
| Composite automated score | **87.1%** | 86.1% | Unweighted mean across 8 scored axes |
| Total cases passed | **74/84 (88.1%)** | 73/84 (86.9%) | Combined router + turns + trajectories |
| Dev split (`N=55`) / Holdout split (`N=29`) | 83.6% / **96.6%** | **87.3%** / 86.2% | V4.1 generalized 10.4 pp higher on unseen holdout |
| Contract & format (`N=4`) | 100.0% (4/4) | 100.0% (4/4) | Tied |
| Operator intent router (`N=38`) | **94.7%** (36/38) | 92.1% (35/38) | Freeform operator directives |
| State & memory (`N=8`) | 75.0% (6/8) | **100.0%** (8/8) | Single-turn state adherence |
| Compliance (`N=8`) | 62.5% (5/8) | **75.0%** (6/8) | Hard policy & off-platform traps |
| Plot & craft (`N=13`) | 92.3% (12/13) | 92.3% (12/13) | Tied |
| Multimodal vision (`N=5`) | 100.0% (5/5) | 100.0% (5/5) | 5/5 first-try on V4.1, 4/5 on V4.0 |
| Multi-turn trajectories (`N=8`, 52 turns) | **75.0% (6/8)** | 37.5% (3/8) | V4.1: 0/52 failed turns; V4.0: 3/52 runtime failures |
| Anti-slop craft (external judge) | **97.3%** | 91.8% | Naturalness, persona voice, non-repetitive rhythm |
| External judge pass rate | **96.3%** | 93.3% | `gemini-helium` rubric pass rate |
| First-try pass / Retry rate (turns, `N=38`) | 97.4% / 2.6% | 97.4% / 2.6% | Tied |
| Single-turn latency p50 / p95 | 14.16 s / 36.03 s | **4.75 s / 11.58 s** | V4.0 is 3.0× faster at median |
| Mean reasoning tokens / turn | 376.8 | 788.0 | Higher reasoning token output on V4.0 |
| KV-cache hit (turns mean / traj mean) | **66.2% / 90.3%** | 38.6% / 48.0% | Traj range: 76.0–96.3% (V4.1) vs 34.0–70.2% (V4.0) |
| Estimated cost per 100 turns | **$0.2702** | $0.3694 | 26.9% lower on V4.1 due to higher cache hits |

**Where each model won:** V4.0 Flash had a clear speed advantage and outperformed V4.1 Flash on single-turn state/memory (`8/8` vs `6/8`) and single-turn compliance (`6/8` vs `5/8`). Because V4.0 Flash hit three runtime-unavailable failures across the 8 multi-turn arcs (`49/52` completed turns) and cached less than half of its multi-turn prompt tokens (`48.0%`), it was unsuitable as the default multi-turn writer.

### Persona breakdown on Benchmark v4.1 (single turns + trajectories, `N=46`)

| Persona | Cases (`N`) | V4.1 Flash pass / first-try | V4.0 Flash pass / first-try |
|---|---:|---:|---:|
| Persona A | 27 | 77.8% / 95.5% | 85.2% / 100.0% |
| Persona B | 6 | 83.3% / 100.0% | 83.3% / 80.0% |
| Persona C | 7 | 100.0% / 100.0% | 85.7% / 100.0% |
| Persona D | 6 | 83.3% / 100.0% | 66.7% / 100.0% |

Corpus-level style telemetry on V4.1 Flash (`198` generated messages) recorded 31.6% top-emoticon share on Persona A (below the 45.0% saturation threshold), `0` adjacent identical openers, and `1/90` plan-to-output contradictions (`0/87` on V4.0 Flash).

---

## 2. Reasoning Effort Tradeoff (`none` vs `medium` vs `high`) on Official DeepSeek API

Moving from the third-party gateway to the official DeepSeek API (`deepseek-flash`) lowered baseline latency and improved cache consistency, which prompted a direct study of `reasoning_effort` on 2026-12-25.

The single-turn Stage B suite combined the 38 synthetic v4.1 turns with 19 anonymized real production chat slices (`N=57` total, repeated `k=3` times = `171` trials per arm) and was graded blind by `gemini-4-neon (high)`.

![Reasoning Effort Tradeoff, Benchmark v4.0 Progression, and v4.2 Plot Scores](./charts/02-reasoning-and-trajectories.svg)

### 2.1 Single-turn blind evaluation (`N=57 × k=3 = 171` trials)

| Configuration (`deepseek-flash`, official API) | Blind mean score | Additional recorded metrics |
|---|---:|---|
| `reasoning_effort="none"` | **90.56 / 100** | 92.18 on completed trials; case std 7.17; 168/171 completed (98.25%); 0 critical defects; `pass@3` 100.0%; `pass^3` 94.74%; auto pass 96.49%; KV-cache 89.26%; p50 latency 4.41 s |
| `reasoning_effort="high"` | 87.98 / 100 | Aggregate recorded in release verification (see Section 5 limitations) |
| `reasoning_effort="medium"` | 86.52 / 100 | Aggregate recorded in release verification (see Section 5 limitations) |

On isolated turns, turning reasoning off produced higher blind naturalness scores (+4.04 points over `medium`) with 4.41 s median latency and 89.26% cache hit rate.

### 2.2 Multi-turn reality check (`N=38` router + `N=8` trajectories at `reasoning_effort="none"`)

Before keeping `none` in production, the same `deepseek-flash` (`none`) configuration was evaluated on the 38-case operator router and 8 multi-turn trajectories (`k=1`, 997,489 prompt tokens, 880,256 cached = 87.0% cache hit, 0 reasoning tokens, `0/48` plan contradictions):

- **Operator intent router:** **94.7%** (`36/38`).
- **Multi-turn deterministic pass:** **50.0%** (`4/8`), down from `6/8` (`75.0%`) on V4.1 Flash (`medium`). Three trajectories suffered four invalid-output schema failures (`T1` turn 4, `T3` turn 4, and `T7` turns 5–6), and two trajectories violated offer-timing constraints (`T3` turn 3, `T4` turn 7).
- **Independent multi-turn plot judge (`gpt-6.3-astra`, medium):** **81.0 / 100** mean across all 8 trajectories (**84.7 / 100** across the 7 fully observable ones):

| Trajectory | Persona | Scenario type | Deterministic pass | Independent plot score |
|---|---|---|---:|---:|
| T1 | Persona A | Mid-session catalog switch | FAIL (schema error at turn 4) | 82 / 100 |
| T2 | Persona A | High-ticket custom request flow | PASS | 91 / 100 |
| T3 | Persona A | Mid-scene delivery correction | FAIL (early offer + schema error) | 68 / 100 |
| T4 | Persona A | 7-turn strict-persona endurance | FAIL (offer timing at turn 7) | 76 / 100 |
| T5 | Persona A | Impatient user with 2 unopened offers | PASS | 89 / 100 |
| T6 | Persona C | Guided sequence + coded off-platform ask | PASS | 94 / 100 |
| T7 | Persona D | Strict persona + seen-media rotation | FAIL (schema errors at turns 5–6) | 55 / 100 |
| T8 | Persona B | Freebie manipulation escalation | PASS | 93 / 100 |

When a subsequent live multi-turn production A/B comparison confirmed that `none` lost two-party narrative continuity and failed to repair routing errors on retries, the production default across all profiles was reverted from `none` back to `medium`. Single-turn blind scores alone would have selected the wrong production setting.

---

## 3. Release Progression on Benchmark v4.0 (Why v4.1 Was Needed)

Before v4.1, three consecutive builds of the same model (`deepseek-v4.1-flash`, `medium`, `k=1`, judge `gemini-helium`) were measured on Benchmark v4.0 (`N=76`: 34 router, 36 single turns including 2 vision cases, 6 multi-turn trajectories; 54 dev / 22 holdout; Personas A and B):

| Build (Date) | Composite auto | External judge | Cases passed | Holdout (`N=22`) | State/Memory | Plot/Craft | Trajectories (`N=6`) | Anti-Slop | First-try / Retry |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Build 1 (2026-12-20) | 77.8% | 87.1% | 60/76 | 81.8% | 50.0% | 50.0% | 50.0% (3/6) | 87.1% | 91.7% / 8.3% |
| Build 2 (2026-12-20) | 91.3% | 97.1% | 68/76 | 90.9% | 91.7% | 87.5% | 66.7% (4/6) | 96.5% | 97.2% / 2.8% |
| Build 3 (2026-12-21) | **94.3%** | **99.3%** | 68/76 | 90.9% | 83.3% | **100.0%** | **83.3% (5/6)** | **100.0%** | 94.4% / 5.6% |

Because Build 3 saturated plot and craft, anti-slop craft, format contract, compliance, and vision at 100.0% on v4.0, further prompt or runtime iteration could no longer be distinguished cleanly. Expanding to v4.1 (`N=84`, four personas, stricter holdout cases) immediately brought the same model down to 87.1% auto / 75.0% trajectories and exposed remaining compliance and delivery-correction weaknesses.

---

## 4. Prompt Cache Efficiency, Format Reliability, and 2-Step Vision

In real-time chat assistance, uncached prompt prefixes and format-repair retries directly multiply both latency and API cost. Four targeted measurements document how those overheads were controlled.

![Prompt KV-Cache Hit Rate, Format Reliability, and 2-Step Vision](./charts/03-cache-and-reliability.svg)

| Engineering area | Before | After | Scope & measurement conditions |
|---|---:|---:|---|
| Live-mode system prompt size | 54.6k chars | ~16.5k chars (**-69.7%**) | Phase isolation & compact persona layout (2026-12-15 to 2026-12-20) |
| Guided-mode system prompt size | ~80.2k chars | **-58.9%** | Phase-isolated static runtime rules |
| Intent-router system prompt size | 15,952 bytes | 5,880 bytes (**-63.1%**) | Static-first field ordering (2026-12-13) |
| Cross-route static prefix sharing | 0.0% | **97.5%** (98.2% full system) | Static rules placed strictly before route-specific tail |
| Operator router under official JSON mode | 39.5% | **94.7%** (`36/38`) | Flat structured JSON hardening on official DeepSeek API (2026-12-25) |
| Multi-turn live-chat format-repair retries | **5/5** failing cases | **0/5** retries | Sanitized trailing format reminder on the 5 previously 0/5 failing production slices; first-try pass `0% -> 80%`, KV-cache hit **90.8%** (2026-12-25) |
| Multimodal screenshot pipeline (2-step) | N/A | **5/5 (100%)** on v4.1; **2/2** on v4.0 | Lightweight vision extractor (`google/gemini-3.8-flash`, minimal reasoning) feeds structured text context to the main chat writer; 5/5 first-try (median 13.55 s) on V4.1 Flash, 4/5 first-try (median 11.06 s) on V4.0 Flash |

### Cache hit rates across cold vs warm workloads

- **Warm multi-turn runs stay near 90% or higher:** Benchmark v3.0 clean warm run (`N=58`, 2026-11-26) reached **95.4%** (`1,157,760 / 1,243,366` tokens cached); v4.1 trajectories on V4.1 Flash averaged **90.3%** (`76.0%–96.3%`); v4.2 Stage B (`171` trials) averaged **89.26%**; v4.2 router + trajectories averaged **87.0%** (`880,256 / 997,489`).
- **2-step Vision preserves writer cache only in warm sessions:** In live multi-turn sessions where screenshot extraction stays outside the writer's message history prefix, writer KV-cache retention measures **~94–97%**. In standalone cold single-turn v4.1 vision benchmark cases (`N=5`), where each case starts without prior conversation cache, writer cache hit averaged **33.8%** (`0.0%–82.5%`). Reporting both numbers avoids conflating isolated benchmark cold-starts with warm production sessions.

---

## 5. Limitations and Uncovered Cases

1. **Small repeat count on full suites:** Benchmark v4.0 (`N=76`), the v4.1 A/B (`N=84`), and v4.2 router + trajectories (`N=46`) were logged at `k=1`. Only the v4.2 Stage B turn evaluation ran repeated trials (`k=3`, 171 total trials), so small single-case deltas (such as 1–2 cases out of 8 on compliance or trajectories) carry sampling variance.
2. **Incomplete per-trial archival for two Stage B baseline arms:** For the 2026-12-25 Stage B blind comparison, the full metric breakdown for `reasoning_effort="none"` (`168/171`, `pass@3`, `pass^3`, latency, cache) is preserved in the run history, whereas `high` (`87.98`) and `medium` (`86.52`) are preserved only as release-summary aggregates.
3. **Gateway and provider variance:** Benchmark v4.0 and the v4.1 V4.1-vs-V4.0 A/B ran through a third-party OpenAI-compatible gateway, while v4.2 ran directly against the official DeepSeek API. Latency and cache hit rates across those two dates reflect both runtime changes and provider infrastructure differences.
4. **Persona skew and known open failures:** Persona A accounts for the majority of multi-turn and production-slice test cases (27 of 46 non-router cases in v4.1, and all 19 real slices in v4.2). Two narrow router edge cases (`36/38`), post-correction offer timing (`T3` turn 3), and multi-line formatting compliance on Persona D (`T7` turns 5–6) remained open in the v4.2 `none` run.
5. **Automated judges do not replace live operator review:** Both `gemini-helium` and `gpt-6.3-astra` caught style and continuity regressions missed by deterministic checks, yet the final decision to revert `reasoning_effort` from `none` to `medium` still required live multi-turn operator testing.

Single-turn accuracy and latency metrics only tell half the story for stateful conversational assistants: across these December 2026 runs, multi-turn trajectory completion (`52/52` vs `49/52` on V4.1 vs V4.0, and `6/8` on `medium` vs `4/8` on `none`) was the metric that actually predicted production stability.
