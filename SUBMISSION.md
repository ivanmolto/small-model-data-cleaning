# Submission

## 1. Fight card

Team `one-column-each`, team file sha256 `9188d285af3a`, commit `06e87f6` on `main`. The card
below is the unedited `fight-card.md` from that fight, with its headings moved down one level.

**one-column-each** beat the stock team by **+50.6 points**: net repair 98.8% vs 48.2% on 50 rows (57 messy, 83 problems), preset `medium`. Generated 2026-11-28T23:06:57+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

### Machine

- OS: macOS 14.8.3 (arm64)
- CPU: Apple M1 Max
- RAM: 64 GB
- GPU: Apple M1 Max (unified memory)
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

### Stock vs your team

|                                             | stock             | yours             |
| ------------------------------------------- | ----------------- | ----------------- |
| Team file                                   | `teams/stock.yml` | `team.yml`        |
| Models                                      | `qwen2.5:3b`      | `qwen2.5:3b`      |
| Net repair                                  | 48.2%             | **98.8%** (+50.6) |
| Problems fixed                              | 51 / 83           | 82 / 83           |
| Clean cells broken                          | 11                | 0                 |
| Cells exactly right (reference)             | 83.1%             | 99.6%             |
| Duplicates kept                             | 0                 | 0                 |
| Real rows dropped                           | 0                 | 0                 |
| Junk rows kept                              | 1                 | 0                 |
| Rows a model lost or garbled (kept as-is)   | 14                | 0                 |
| Failed requests (timeouts, gateway errors)  | 0                 | 0                 |
| Real rows a model tried to delete (refused) | 40                | 95                |
| Request seconds (including failures)        | 94.2              | 118.7             |
| Requests                                    | 12                | 257               |
| Model weights loaded                        | 1.93 GB           | 1.93 GB           |
| Net repair per GB                           | 25.0              | 51.2              |
| Requests served locally                     | 100%              | 100%              |

Repair rate per column, stock: date 78.9%, vendor 14.3%, amount 72.2%, category 66.7%, note 62.5%

Repair rate per column, yours: date 100.0%, vendor 100.0%, amount 100.0%, category 100.0%, note 87.5%

### Otari usage (from the gateway's own log, per team key)

|                          | stock | yours  |
| ------------------------ | ----- | ------ |
| Requests                 | 12    | 257    |
| Errors                   | 0     | 0      |
| Prompt tokens            | 17418 | 136359 |
| Completion tokens        | 6445  | 6346   |
| Avg gateway latency (ms) | 7817  | 430    |
| Cost                     | $0.00 | $0.00  |

### Your team, stage by stage

| Stage    | Model      | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
| -------- | ---------- | -------- | ---- | ------- | -------------------- | --------------- |
| dates    | qwen2.5:3b | 57       | 57   | 31.8    | 0                    | 0               |
| amounts  | qwen2.5:3b | 50       | 50   | 23.0    | 0                    | 0               |
| vendors  | qwen2.5:3b | 50       | 50   | 21.2    | 0                    | 0               |
| category | qwen2.5:3b | 50       | 50   | 20.1    | 0                    | 0               |
| notes    | qwen2.5:3b | 50       | 50   | 22.6    | 0                    | 0               |

#### Where the work went

| Stage    | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
| -------- | ------------- | ----------------- | ----------- | ------------------ | -------------------- |
| dates    | 36815         | 1790              | 27.1%       | 26.8%              | ollama: 57           |
| amounts  | 30215         | 1226              | 22.0%       | 19.4%              | ollama: 50           |
| vendors  | 22760         | 1101              | 16.7%       | 17.9%              | ollama: 50           |
| category | 25141         | 1022              | 18.3%       | 16.9%              | ollama: 50           |
| notes    | 21428         | 1207              | 15.9%       | 19.0%              | ollama: 50           |

Most request time: **dates** (26.8%). Most tokens: **dates** (27.1%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

### Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 7104
- Answer-key check: no dataset ids or golden rows found in prompts

### Reproduce

`TEAM=team.yml SEED=836417 PRESET=medium ROWS=50 make fight`. Messy file sha256 `17d0b4fd8b1b`. Team file sha256 `9188d285af3a`, stock `13571dac3037`.

### Second seed, same team

A second real fight of the submitted team (same team sha256 `9188d285af3a`) on another unseen
seed. Tables copied from that fight's `fight-card.md`.

**one-column-each** beat the stock team by **+50.5 points**: net repair 98.9% vs 48.4% on 50 rows (59 messy, 91 problems), preset `medium`. Generated 2026-11-28T23:16:06+00:00.

|                                             | stock             | yours             |
| ------------------------------------------- | ----------------- | ----------------- |
| Team file                                   | `teams/stock.yml` | `team.yml`        |
| Models                                      | `qwen2.5:3b`      | `qwen2.5:3b`      |
| Net repair                                  | 48.4%             | **98.9%** (+50.5) |
| Problems fixed                              | 54 / 91           | 90 / 91           |
| Clean cells broken                          | 10                | 0                 |
| Cells exactly right (reference)             | 81.6%             | 99.6%             |
| Duplicates kept                             | 0                 | 0                 |
| Real rows dropped                           | 0                 | 0                 |
| Junk rows kept                              | 1                 | 0                 |
| Rows a model lost or garbled (kept as-is)   | 4                 | 0                 |
| Failed requests (timeouts, gateway errors)  | 0                 | 0                 |
| Real rows a model tried to delete (refused) | 49                | 92                |
| Request seconds (including failures)        | 117.7             | 121.7             |
| Requests                                    | 12                | 259               |
| Model weights loaded                        | 1.93 GB           | 1.93 GB           |
| Net repair per GB                           | 25.1              | 51.2              |
| Requests served locally                     | 100%              | 100%              |

Repair rate per column, stock: date 76.9%, vendor 23.5%, amount 100.0%, category 29.2%, note 88.9%

Repair rate per column, yours: date 100.0%, vendor 100.0%, amount 100.0%, category 100.0%, note 88.9%

Integrity:

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 7104
- Answer-key check: no dataset ids or golden rows found in prompts

Reproduce: `TEAM=team.yml SEED=593026 PRESET=medium ROWS=50 make fight`. Messy file sha256 `a58119214751`. Team file sha256 `9188d285af3a`, stock `13571dac3037`.

### Does the delta hold on other seeds

Every real fight run during development, in order. The first seven rows are seven different
unseen seeds. The team changed between fights, so the team sha256 is shown; the last four rows are
the submitted team.

The first seven fights were run while this repo's history came from "Use this template", so their
cards show referee commit `2784068` (the template's own first commit) with the same referee code
sha256 `f8ffb651e804`. I then moved my commits onto this repo's upstream `main` history and fought
the submitted team's two seeds again. Those are the last two rows and the two cards above, with
referee commit `c90c3df`.

| Seed   | Team sha256    | What changed since the previous fight            | Stock | Mine   | Delta | Clean cells broken | Seconds (stock / mine) |
| ------ | -------------- | ------------------------------------------------ | ----- | ------ | ----- | ------------------ | ---------------------- |
| 554066 | `4a665639b0a3` | one column per stage, batches of 5               | 58.7% | 84.8%  | +26.1 | 3                  | 122 / 152              |
| 944656 | `7180df7d68cb` | one row per request, category-only stage         | 59.8% | 93.8%  | +34.0 | 0                  | 115 / 162              |
| 318204 | `7198fa7304fe` | amounts handles a blank swapped amount           | 49.5% | 100.0% | +50.5 | 0                  | 113 / 166              |
| 705113 | `57a7726e0bc6` | junk and duplicates dropped in the first stage   | 67.4% | 95.5%  | +28.1 | 0                  | 112 / 136              |
| 462890 | `ac2fdc88f736` | category becomes a single-voter vote             | 56.5% | 98.9%  | +42.4 | 0                  | 113 / 129              |
| 836417 | `9188d285af3a` | amounts and vendors become votes too (submitted) | 44.6% | 98.8%  | +54.2 | 0                  | 115 / 131              |
| 593026 | `9188d285af3a` | nothing: second fight of the submitted team      | 46.2% | 98.9%  | +52.7 | 0                  | 101 / 123              |
| 836417 | `9188d285af3a` | nothing: same seed again, on upstream history    | 48.2% | 98.8%  | +50.6 | 0                  | 94 / 119               |
| 593026 | `9188d285af3a` | nothing: same seed again, on upstream history    | 48.4% | 98.9%  | +50.5 | 0                  | 118 / 122              |

All nine cards showed 100% of requests served locally, stock sha256 `13571dac3037` and a clean
answer-key check. In the last five fights the only cells still wrong were notes the corruptor had
blanked, which no model can restore, so all five were at the maximum possible score for their
file.
The delta moves mostly with how the stock team fares (44.6% to 67.4%); my own score has
stayed between 93.8% and 100% since the second fight. The two repeated seeds show the same thing
on one file: my score was identical both times (98.8% and 98.9%), while stock moved from 44.6% to
48.2% and from 46.2% to 48.4%.

## 2. Team

`team.yml` is five stages on one model, `qwen2.5:3b`, one row per request:

| Stage    | Type            | Fixes                                      | Returns                                                |
| -------- | --------------- | ------------------------------------------ | ------------------------------------------------------ |
| dates    | map             | date                                       | id, date, and `"drop": true` for junk and repeated ids |
| amounts  | vote, one voter | amount (and a swapped amount and category) | only the amount is applied                             |
| vendors  | vote, one voter | vendor, from the list of 31                | only the vendor is applied                             |
| category | vote, one voter | category, looked up from the clean vendor  | only the category is applied                           |
| notes    | map             | note                                       | id, note, and `"drop": true` as a last safety net      |

**Why split the job this way.** A 3B model that is handed a whole row and asked to return it
breaks cells it was not asked about, and in a batch it copies values from one row into another.
So every stage reads one full row but is allowed to change exactly one column. The knowledge the
corruptor leaves behind (the 31 vendors, the vendor to category map, the date and amount formats)
goes into the one prompt that needs it instead of into a single long prompt.

**Which stage made the difference.** Two changes did most of the work, and one stage type made
it safe:

1. _One column per stage._ Putting the lookup tables into the shipped whole-row prompt fixed more
   cells (63 of 81) but broke 20 clean ones, for no net gain: 53.1% on seed 12345, the same as the
   shipped team. Splitting into one-column stages took the same seed to 81.5% and then 85.2%, and
   the first real fight to 84.8%.
2. _One row per request, plus a category-only stage that runs after vendors._ Most remaining
   misses were values leaking between rows in a batch, and the vendors stage skipping the category
   when the vendor was already right. With batch 1 and a separate lookup stage, seed 777 went
   from 87.1% to 97.6%. Category is the stage that moved most: 32% repaired with the shipped team,
   100% now.
3. _A vote with one voter as a column lock._ The referee adds a sentence about `"drop": true` to
   every `map` request, and the model sometimes wrote the word `drop` into the cell it was fixing.
   A `vote` request never mentions it, and the referee applies only the vote column, so a reply
   that echoes the whole row cannot touch other cells. On seed 705113 this took the same file from
   95.5% (three categories written as `drop`) to 98.9%. In the vendors stage it also removed the
   whole-row echoes: about 400 fewer output tokens and 4 to 11 seconds.

**Speed.** Time follows output tokens (about 20 ms each on this machine), not request count. The
biggest saving came from removing junk and repeated ids in the first stage instead of the last:
the later stages then handle 50 rows instead of 57 to 60, and they no longer answer a junk row
with a reply that runs to the token limit. That took the team from 160 to 166 seconds down to
119 to 131 in real fights, against 94 to 118 for stock, with no change in accuracy.

**What I tried and did not keep.** Each was measured against the team above on the same seed.

| Idea                                                | Result                                            | Why not                                                  |
| --------------------------------------------------- | ------------------------------------------------- | -------------------------------------------------------- |
| Merge vendors and category into one stage           | 93.8% against 96.9%, 30 s faster                  | confused two vendors (`Cable Depot` became `Desk Depot`) |
| Merge dates and amounts into one stage              | same accuracy, no time saved                      | writes almost as many output tokens as two stages        |
| Leave the date out of the answer when already right | no change                                         | the model writes the date anyway                         |
| Tell the category stage `drop` is not a category    | 87.6% against 95.5%                               | naming the word made the leak worse                      |
| Notes as a vote stage too                           | same accuracy, 2 to 6 s faster                    | gives up the last safety net for junk rows               |
| `qwen2.5:1.5b`, same prompts                        | 71.1%                                             | leaves cells unchanged                                   |
| `qwen2.5-coder:1.5b`, same prompts, then tuned      | 69.1%, then 75.3% and 80.9%                       | invents notes for empty cells, keeps junk rows           |
| `gemma2:2b`, same prompts                           | 64.9%, 295 s                                      | verbose, invents values                                  |
| `granite3.3:2b`, same prompts                       | stopped at 53.6% after 427 s                      | keeps inventing rows until the token limit               |
| `exaone3.5:2.4b`, same prompts                      | 78.4%                                             | does not flag duplicates                                 |
| `qwen2.5-coder:3b`, same prompts                    | 96.9%, slower                                     | same size, no gain                                       |
| `qwen2.5:3b` at Q3_K_M (1.59 GB)                    | stopped at 17.5%                                  | mangles ids and invents rows                             |
| `qwen2.5:3b` at Q4_K_S (1.83 GB)                    | equal on three seeds, one cell behind on a fourth | 5% better per GB was not worth a missed cell             |

The model screens all used seed 944656, where the submitted team scores 96.9% (that file's
maximum). Only the 3B Qwen builds at 4-bit precision held the accuracy with these prompts, so the
team stayed on one model: 1.93 GB, about 51 net repair per GB against 23 to 35 for stock.

**Known limits.** A note the corruptor blanked cannot be restored, which caps the score at
roughly 96% to 100% depending on the file. Duplicates are removed because the dates stage flags
every row and the referee keeps the last copy of each real id; that shows on the card as "real
rows a model tried to delete (refused)".

## 3. Feedback (the friction log)

Specific beats polite.

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

**What did you look for in Otari (dashboard, logs, config) and not find?**

**Would you put Otari in front of your own local models after this? Why or why not?**

## 4. Video

Screen recording, up to 3 minutes: `make fight` running, fight card, and what changed in `team.yml` and why.
