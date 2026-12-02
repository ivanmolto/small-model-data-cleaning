# Fight card: Otari Fight Night

**one-column-each** beat the stock team by **+50.6 points**: net repair 98.8% vs 48.2% on 50 rows (57 messy, 83 problems), preset `medium`. Generated 2026-11-28T23:06:57+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: macOS 14.8.3 (arm64)
- CPU: Apple M1 Max
- RAM: 64 GB
- GPU: Apple M1 Max (unified memory)
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 48.2% | **98.8%** (+50.6) |
| Problems fixed | 51 / 83 | 82 / 83 |
| Clean cells broken | 11 | 0 |
| Cells exactly right (reference) | 83.1% | 99.6% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 1 | 0 |
| Rows a model lost or garbled (kept as-is) | 14 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 40 | 95 |
| Request seconds (including failures) | 94.2 | 118.7 |
| Requests | 12 | 257 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 25.0 | 51.2 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 78.9%, vendor 14.3%, amount 72.2%, category 66.7%, note 62.5%

Repair rate per column, yours: date 100.0%, vendor 100.0%, amount 100.0%, category 100.0%, note 87.5%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 257 |
| Errors | 0 | 0 |
| Prompt tokens | 17418 | 136359 |
| Completion tokens | 6445 | 6346 |
| Avg gateway latency (ms) | 7817 | 430 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| dates | qwen2.5:3b | 57 | 57 | 31.8 | 0 | 0 |
| amounts | qwen2.5:3b | 50 | 50 | 23.0 | 0 | 0 |
| vendors | qwen2.5:3b | 50 | 50 | 21.2 | 0 | 0 |
| category | qwen2.5:3b | 50 | 50 | 20.1 | 0 | 0 |
| notes | qwen2.5:3b | 50 | 50 | 22.6 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| dates | 36815 | 1790 | 27.1% | 26.8% | ollama: 57 |
| amounts | 30215 | 1226 | 22.0% | 19.4% | ollama: 50 |
| vendors | 22760 | 1101 | 16.7% | 17.9% | ollama: 50 |
| category | 25141 | 1022 | 18.3% | 16.9% | ollama: 50 |
| notes | 21428 | 1207 | 15.9% | 19.0% | ollama: 50 |

Most request time: **dates** (26.8%). Most tokens: **dates** (27.1%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 7104
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=836417 PRESET=medium ROWS=50 make fight`. Messy file sha256 `17d0b4fd8b1b`. Team file sha256 `9188d285af3a`, stock `13571dac3037`.
