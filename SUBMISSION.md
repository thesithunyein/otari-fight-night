# Submission

## 1. Fight card

Scored settings (`PRESET=medium ROWS=50`), seed 12345, from a clean checkout of `main`:

# Fight card: Otari Fight Night

**locked-columns** beat the stock team by **+65.4 points**: net repair 86.4% vs 21.0% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-11-30T16:07:07+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Windows 11 (AMD64)
- CPU: Intel64 Family 6 Model 142 Stepping 12, GenuineIntel
- RAM: 16 GB
- GPU: none detected
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams\stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 21.0% | **86.4%** (+65.4) |
| Problems fixed | 41 / 81 | 70 / 81 |
| Clean cells broken | 24 | 0 |
| Cells exactly right (reference) | 75.8% | 94.8% |
| Duplicates kept | 0 | 1 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 0 |
| Rows a model lost or garbled (kept as-is) | 17 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 35 | 25 |
| Request seconds (including failures) | 1695.8 | 1626.6 |
| Requests | 12 | 124 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 10.9 | 44.8 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 70.0%, vendor 29.4%, amount 53.8%, category 42.9%, note 100.0%

Repair rate per column, yours: date 95.0%, vendor 76.5%, amount 84.6%, category 85.7%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 124 |
| Errors | 0 | 0 |
| Prompt tokens | 17570 | 94404 |
| Completion tokens | 6560 | 5508 |
| Avg gateway latency (ms) | 141154 | 13074 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| format | qwen2.5:3b | 58 | 58 | 752.8 | 0 | 0 |
| vendor | qwen2.5:3b | 57 | 57 | 565.0 | 0 | 0 |
| dedup_groceries | qwen2.5:3b | 1 | 9 | 40.5 | 0 | 0 |
| dedup_dining | qwen2.5:3b | 1 | 10 | 43.4 | 0 | 0 |
| dedup_transport | qwen2.5:3b | 1 | 8 | 41.0 | 0 | 0 |
| dedup_utilities | qwen2.5:3b | 1 | 4 | 47.9 | 0 | 0 |
| dedup_rent | qwen2.5:3b | 1 | 7 | 32.6 | 0 | 0 |
| dedup_entertainment | qwen2.5:3b | 1 | 6 | 41.4 | 0 | 0 |
| dedup_health | qwen2.5:3b | 1 | 6 | 29.4 | 0 | 0 |
| dedup_office | qwen2.5:3b | 1 | 4 | 20.7 | 0 | 0 |
| dedup_rest | qwen2.5:3b | 1 | 3 | 11.9 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| format | 45221 | 2793 | 48.1% | 46.3% | ollama: 58 |
| vendor | 42879 | 1817 | 44.7% | 34.7% | ollama: 57 |
| dedup_groceries | 851 | 112 | 1.0% | 2.5% | ollama: 1 |
| dedup_dining | 886 | 117 | 1.0% | 2.7% | ollama: 1 |
| dedup_transport | 794 | 102 | 0.9% | 2.5% | ollama: 1 |
| dedup_utilities | 575 | 237 | 0.8% | 2.9% | ollama: 1 |
| dedup_rent | 763 | 87 | 0.9% | 2.0% | ollama: 1 |
| dedup_entertainment | 682 | 73 | 0.8% | 2.5% | ollama: 1 |
| dedup_health | 691 | 82 | 0.8% | 1.8% | ollama: 1 |
| dedup_office | 574 | 52 | 0.6% | 1.3% | ollama: 1 |
| dedup_rest | 488 | 36 | 0.5% | 0.7% | ollama: 1 |

Most request time: **format** (46.3%). Most tokens: **format** (48.1%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `0ec601a`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 5461
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `47aaee1b495a`, stock `13571dac3037`.

### Second seed

SEED=777, same team, same machine: **89.4% vs stock 55.3% (+34.1 points)**, 79/85 problems fixed,
0 duplicates kept, 0 junk kept, 124 requests in 1830s. The delta holds on both seeds.

## 2. Team

**locked-columns**: three jobs, and each one may only touch its own columns.

| Stage | What it does | Reply carries |
|---|---|---|
| `format` (map, batch 1) | Fixes date, amount and note; moves a number that landed in the category column back into amount | `id, date, amount, note` |
| `vendor` (map, batch 1) | Maps the vendor to one of the 31 vendors in the generator and sets category from that vendor | `id, vendor, category` |
| `bucket` (route by category) then `dedup_*` (map, one request per group) | Both copies of a duplicated id now share a category, so each group is about 6 rows; the model marks every copy of a repeated id and the referee keeps one | `id, drop` |

**Why this split.** The referee applies only the keys a model sends back. So a stage whose reply never
contains `date` cannot break a date: a column lock without the extra requests of a vote stage, and
replies about half as long, which matters on a CPU-only laptop. One row per request stops a 3B model
from copying rows back unchanged. Dedup runs last because a duplicated id left in the output scores
none of its repairs, and grouping by category keeps both copies inside one small request.

**The stage that made the difference, and the log that showed it.** On my first scored run the team got
74.1%. The fight log showed 14 of the 56 `vendor` requests replying with a 17-token answer: the
junk-row example (`{"id": "", "drop": true}`) copied from the end of the vendor prompt, so those rows
kept their messy vendor and category. Junk rows never reach that stage (the format stage already
drops them), so I removed that rule. Same seed, same machine:

| Metric | Before | After | Change |
|---|---|---|---|
| Net repair | 74.1 | 84.0 | +9.9 |
| Dirty cells fixed | 61 | 70 | +9 |
| Requests | 123 | 124 | +1 |

**Tried and fixed along the way (20-row runs, seed 946496):** the vendor stage lower-cased vendors
("noodle house") because the prompt said "category in lowercase" nearby, so the prompt now shows the
Title Case form explicitly; the amount/category swap was missed when its rule sat at the bottom of the
amount rules, so it moved to the top. Together: 90.5% to 92.9%, clean cells broken 1 to 0, duplicates
kept 1 to 0.

**Pound for pound.** One model (qwen2.5:3b, 1.93 GB), 44.8 net repair per GB versus 10.9 for stock, and
faster than stock in total request time (1627s vs 1696s) despite 124 small requests, because each
request is one row and a short reply. All runs on a 16 GB Windows laptop, Intel i5-10210U, no GPU.

## 3. Feedback (the friction log)

**Where did setup or the fight slow you down or break?**

I ran everything on a Windows 11 laptop (16 GB RAM, Intel i5-10210U, no GPU), and Windows hit four
problems a Mac or Linux entrant would never see:

1. **The referee crashed on a prompt with curly quotes.** `Runner.prompt()` in `pipeline.py` reads
   prompts with `Path.read_text()` and no encoding, so Windows falls back to cp1252 and fails with
   `UnicodeDecodeError: 'charmap' codec can't decode byte 0x9d`. To reproduce: put `“ ”` in any
   prompt and run on Windows. Fix: `read_text(encoding="utf-8")`. My workaround was ASCII-only prompts
   plus `PYTHONUTF8=1`.
2. **A normal `git clone` on Windows breaks the integrity check.** With Git's default
   `core.autocrlf=true`, the stock team files and the referee are checked out with CRLF endings. My
   card then showed stock sha256 `4114389c87b4` instead of `13571dac3037` (stock prompt bytes 1771
   instead of 1746) and a different referee hash, without me editing anything. An honest Windows
   entrant would fail `check-card` and never know why. Fix: add a `.gitattributes` with
   `* text eol=lf` to the template. My workaround: `git config core.autocrlf false`,
   `git rm -r --cached .`, `git reset --hard`.
3. **The first model pull failed with "digest mismatch"** after my connection dropped, and the fight
   stopped. Deleting the bad blob and running `ollama pull qwen2.5:3b` by hand fixed it.
4. **Disk space.** Docker Desktop, WSL and a 2 GB model filled my drive mid-pull ("There is not enough
   space on the disk"). A size estimate in the README, or a free-space check in `init-env`, would have
   saved an hour.

On a CPU-only machine the default `TIMEOUT_SECONDS=120` is too short: single stock requests took up to
347 s, so I raised it to 900. A full `ROWS=50` fight takes about 55 minutes here.

**What did you look for in Otari (dashboard, logs, config) and not find?**

Most of my debugging came from `fight-log.jsonl`, not from Otari itself: the per-request completion
token counts are what showed my vendor stage was answering with a 17-token junk-row reply. What I
wanted from the gateway was the request and response text for one call, filterable by team key, so I
could see what the model actually said without adding logging myself.

In the dashboard, Home split all 687 requests and 612.6k tokens by team key, which was handy, and the
trace view's context breakdown was the most useful thing I found: 389 of 851 input tokens in one
request were my system prompt, repeated on every one-row request, which is exactly the cost of
batch 1. But every request was its own session named "python-httpx" plus a random id, so I could not
filter by stage (format, vendor or dedup); the prompt text is not kept by default ("Its prompt is not
shown"), which is a sensible privacy default but meant I debugged from fight-log.jsonl; and "input
from cache" showed 0.0% even with the same system prompt sent 124 times per fight. A per-request
name or tag the referee could set (the stage name) would have made Otari my debugger.

**Would you put Otari in front of your own local models after this? Why or why not?**

Yes, for anything with more than one model or more than one caller. Per-key usage and the
provider header made the "100% local" claim provable without trusting my own code, and the
trace view showed exactly where my tokens went (most of each one-row request was the repeated
system prompt). It added no noticeable latency next to a 3B model on a CPU. For a single script
calling one local model I would still call Ollama directly, because the gateway is one more
thing to run.

## 4. Video

<!-- YouTube unlisted link -->


## Demo Video
https://youtu.be/56J1ilLhYnQ


## Live Site
https://otari-locked-columns.vercel.app/

