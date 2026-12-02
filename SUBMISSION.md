# Submission

## 1. Fight card

Team `one-column-each`, team file sha256 `9188d285af3a`, commit `06e87f6` on `main`. Five
fights of that team on five different seeds, `PRESET=medium ROWS=50`, on one Apple M1 Max:

| Card    | Seed   | Stock | Mine   | Delta | Clean cells broken (stock / mine) | Seconds (stock / mine) |
| ------- | ------ | ----- | ------ | ----- | --------------------------------- | ---------------------- |
| 1       | 836417 | 48.2% | 98.8%  | +50.6 | 11 / 0                            | 94 / 119               |
| 2       | 593026 | 48.4% | 98.9%  | +50.5 | 10 / 0                            | 118 / 122              |
|         | 271943 | 54.1% | 100.0% | +45.9 | 5 / 0                             | 90 / 120               |
|         | 608215 | 63.7% | 98.0%  | +34.3 | 9 / 0                             | 115 / 122              |
|         | 150937 | 46.3% | 100.0% | +53.7 | 15 / 0                            | 98 / 118               |
| Average |        | 52.1% | 99.1%  | +47.0 |                                   |                        |

Card 1 below has the same content as `fight-card.md` from that fight, with its title line
removed, its headings moved down one level and its tables realigned. Card 2 is under "Second
seed, same team". The other three seeds are in the table under "Does the delta hold on other
seeds".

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
seed. The main table and the integrity lines are copied from that fight's `fight-card.md`.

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

Every real fight of the team that became the submission, in order. Not shown: three early fights
on seed 12345 (see "Which stage made the difference"), one fight of the Q4_K_S build and five
fights of the amounts experiment (both in the table of ideas I did not keep). The first seven rows
are seven different unseen seeds. The team changed between fights, so the team sha256 is shown;
the last seven rows are the submitted team.

The first seven fights were run while this repo's history came from "Use this template", so their
cards show referee commit `2784068` (the template's own first commit) with the same referee code
sha256 `f8ffb651e804`. I then moved my commits onto this repo's upstream `main` history and fought
the submitted team's two seeds again. Those are the two cards above, with referee commit
`c90c3df`. The last three rows are three more unseen seeds for the submitted team, fought after
that move, with the same referee commit.

| Seed   | Team sha256    | What changed since the previous fight            | Stock | Mine   | Delta | Clean cells broken | Seconds (stock / mine) |
| ------ | -------------- | ------------------------------------------------ | ----- | ------ | ----- | ------------------ | ---------------------- |
| 554066 | `4a665639b0a3` | one column per stage, batches of 5               | 58.7% | 84.8%  | +26.1 | 3                  | 122 / 152              |
| 944656 | `7180df7d68cb` | one row per request, category-only stage         | 59.8% | 93.8%  | +34.0 | 0                  | 115 / 163              |
| 318204 | `7198fa7304fe` | amounts handles a blank swapped amount           | 49.5% | 100.0% | +50.5 | 0                  | 113 / 167              |
| 705113 | `57a7726e0bc6` | junk and duplicates dropped in the first stage   | 67.4% | 95.5%  | +28.1 | 0                  | 112 / 136              |
| 462890 | `ac2fdc88f736` | category becomes a single-voter vote             | 56.5% | 98.9%  | +42.4 | 0                  | 113 / 129              |
| 836417 | `9188d285af3a` | amounts and vendors become votes too (submitted) | 44.6% | 98.8%  | +54.2 | 0                  | 115 / 131              |
| 593026 | `9188d285af3a` | nothing: second fight of the submitted team      | 46.2% | 98.9%  | +52.7 | 0                  | 101 / 123              |
| 836417 | `9188d285af3a` | nothing: same seed again, on upstream history    | 48.2% | 98.8%  | +50.6 | 0                  | 94 / 119               |
| 593026 | `9188d285af3a` | nothing: same seed again, on upstream history    | 48.4% | 98.9%  | +50.5 | 0                  | 118 / 122              |
| 271943 | `9188d285af3a` | nothing: another unseen seed                     | 54.1% | 100.0% | +45.9 | 0                  | 90 / 120               |
| 608215 | `9188d285af3a` | nothing: another unseen seed                     | 63.7% | 98.0%  | +34.3 | 0                  | 115 / 122              |
| 150937 | `9188d285af3a` | nothing: another unseen seed                     | 46.3% | 100.0% | +53.7 | 0                  | 98 / 118               |

All twelve cards showed 100% of requests served locally, stock sha256 `13571dac3037` and a clean
answer-key check. In seven of the last eight fights the only cells still wrong were notes the
corruptor had blanked, which no model can restore, so those seven were at the maximum possible
score for their file. The exception is seed 608215, where the amounts stage turned `18.19 USD`
into `18.20`: one real mistake, one point under that file's maximum of 99.0%.
Over the five different seeds fought by the submitted team on upstream history, the average is
99.1% against 52.1% for stock, a delta of +47.0, with no clean cell broken in any of them.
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
with a reply that runs to the token limit. That took the team from 160 to 167 seconds down to
136 in the next real fight, and to 118 to 131 once the vote stages came in, against 90 to 118 for
stock, with no change in accuracy.

**What I tried and did not keep.** Each was measured against the team of that time on the same
seed.

| Idea                                                   | Result                                            | Why not                                                  |
| ------------------------------------------------------ | ------------------------------------------------- | -------------------------------------------------------- |
| Merge vendors and category into one stage              | 93.8% against 96.9%, 30 s faster                  | confused two vendors (`Cable Depot` became `Desk Depot`) |
| Merge dates and amounts into one stage                 | same accuracy, no time saved                      | writes almost as many output tokens as two stages        |
| Leave the date out of the answer when already right    | no change                                         | the model writes the date anyway                         |
| Tell the category stage `drop` is not a category       | 87.6% against 95.5%                               | naming the word made the leak worse                      |
| Notes as a vote stage too                              | same accuracy, 2 to 6 s faster                    | gives up the last safety net for junk rows               |
| `qwen2.5:1.5b`, same prompts                           | 71.1%                                             | leaves cells unchanged                                   |
| `qwen2.5-coder:1.5b`, same prompts, then tuned         | 69.1%, then 75.3% and 80.9%                       | invents notes for empty cells, keeps junk rows           |
| `gemma2:2b`, same prompts                              | 64.9%, 295 s                                      | verbose, invents values                                  |
| `granite3.3:2b`, same prompts                          | stopped at 53.6% after 427 s                      | keeps inventing rows until the token limit               |
| `exaone3.5:2.4b`, same prompts                         | 78.4%                                             | does not flag duplicates                                 |
| `qwen2.5-coder:3b`, same prompts                       | 96.9%, slower                                     | same size, no gain                                       |
| `qwen2.5:3b` at Q3_K_M (1.59 GB)                       | stopped at 17.5%                                  | mangles ids and invents rows                             |
| `qwen2.5:3b` at Q4_K_S (1.83 GB)                       | equal on three seeds, one cell behind on a fourth | 5% better per GB was not worth a missed cell             |
| Amount examples moved outside the real 2 to 2400 range | 99.1% average on the same five seeds, same as now | fixed one mistake, made another (see below)              |

The model screens started on seed 944656, where the submitted team scores 96.9% (that file's
maximum); the tuned coder-1.5b was also run on 705113 (80.9%) and Q4_K_S on four seeds. Only the
3B Qwen builds at 4-bit precision held the accuracy with these prompts, so the team stayed on one
model: 1.93 GB, about 51 net repair per GB against 23 to 35 for stock.

The last row of the table deserves a word. On seed 608215 the amounts stage turned `18.19 USD`
into `18.20`. Sending that row alone ten times gave `18.20` every time, and so did `76.39`
(`76.40`) and `88.29 USD` (`88.30`): each amount one cent below a number the prompt uses as an
example answer. The model snaps to an example it has just read. So I added a rule for two
decimals and moved every example number outside the range the generator uses, which fixed all of
those cases in a probe of 108 rows. In five real fights it reached 99.0% on 608215, but on seed
150937 it left `USD 66.01` unchanged on one row, which the current prompt gets right; that row
failed ten times out of ten with the new prompt, for a reason I could not find. Both prompts
averaged 99.1% over the same five seeds, so I kept the one whose weak spot I understand.

**Known limits.** A note the corruptor blanked cannot be restored, which caps the score at
roughly 96% to 100% depending on the file. Duplicates are removed because the dates stage flags
every row and the referee keeps the last copy of each real id; that shows on the card as "real
rows a model tried to delete (refused)".

## 3. Feedback (the friction log)

Specific beats polite.

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

- **"Use this template" produces a card that fails `check-card`.** The README says to submit a
  repo "made from this template". A template copy has no upstream history, so the card records
  the template's own first commit as the referee commit (`2784068` in my case), and
  `verify_card` rejects it with "referee commit is not on origin/main" before it compares the
  code hash, which was identical (`f8ffb651e804`). To reproduce: create a repo with "Use this
  template", run `make fight`, then run `check-card` on that card from a clone of
  `mozilla-ai/otari-fight-night`. I fixed it by rebasing my commits onto upstream `main` and
  fighting again. A fallback that accepts a matching code sha256, or telling entrants to fork,
  would avoid it.
- **`check-card` passes in the entrant's own repo.** It compares against `origin/main`, which in
  an entrant's repo is their own history, so the same card that fails for the organizers passes
  locally. I confirmed it on one card: PASS against my old template history, FAIL against
  upstream. I only found the failure by reading `integrity.py`.
- **`fight-card.json` is git-ignored, but it is what `check-card` reads.** The submit steps ask
  for a repo, a video and an email, so there is no stated way to hand over the JSON. I asked,
  and the organizers answered: `git add -f fight-card.json fight-card.md` from the final run,
  same names, at the repo root; the ignore rule is only there to keep practice runs out of
  commits. That is what this repo does. One line with that command in the README's submit
  steps would save the next entrant the question.
- **Stock is noisy on the same file.** The stock team gave 44.6%, 48.2% and 54.2% on seed
  836417, and 54.1% then 43.5% on seed 271943: up to 10.6 points apart on an identical file,
  while my team scored the same on repeats. The 54.2% and the 43.5% come from fights of the
  amounts experiment, which are not in the table above; the stock team is the same in every
  fight. Temperature is fixed at 0.1 in the referee, so a single fight's delta can move by
  several points with no change on either side. A stock baseline averaged over a few runs, or
  temperature 0, would make deltas comparable.
- **The `drop` sentence added to every `map` request leaks into cells.** The model sometimes
  wrote the word `drop` as a category. On seed 705113 that cost three cells; switching the
  stage to a single-voter `vote` fixed it.

**What did you look for in Otari (dashboard, logs, config) and not find?**

- **Which model each key used.** Home, "Where it went", API keys tab shows tokens per key
  (stock 532.5k, team 7.9M) but "Top model" and "Share" stay as dashes for both, although
  every request went to `qwen2.5:3b`.
- **One fight as one unit.** Every request is its own session named `python-httpx <id>`:
  700 sessions in a day, with no way to group the 257 requests of one fight or the 50 of
  one stage. The fight log has the stage; Otari has no field for it. A session or tag
  header that the referee could send would fix this.
- **The model's reply.** A request's page is detailed: tokens, provider, key, timing and a
  split of the context (the system prompt is 585 of 683 tokens). But it says "Its prompt is
  not shown", and the reply is not there either. While tracking down one wrong amount
  (`18.19 USD` became `18.20`), the reply was the one thing I needed. Keeping content is a
  setting; for a local debugging kit I'd have it on by default, or point to it in the README.
- **Keys and people.** A request's page shows "User team", but People lists only the operator,
  with 0 keys and 0 tokens, and Home says "0 of 1 people active" after 13,839 requests. The
  users made from the kit's keys never show up in the people views.
- **Model details.** Every model page shows dashes for modalities, context, max output,
  release and knowledge ("No capability metadata for this model"), though Ollama reports
  context length, parameter count and quantization for each model. `qwen2.5:3b` and its
  `q4_K_S` and `q3_K_M` builds look identical apart from the name, so the dashboard cannot
  tell me which is smaller, which mattered for net repair per GB. The provider shows as
  "Ollama · hosted" for a model on my own laptop, and latency is a dash even for
  `qwen2.5:3b` after thousands of requests. A request's context view adds "This model's
  window is unknown".

**Would you put Otari in front of your own local models after this? Why or why not?**

Yes, for anything with more than one model or more than one consumer. What I'd keep: one
OpenAI-style endpoint in front of Ollama, a scoped key per pipeline with its own token totals,
and the provider header on every response, which is what lets the card prove that 100% of
requests stayed on my laptop. Switching a stage to a hosted model would only be a model name
change. What would make it my default: a way to group requests into one run or one stage,
keeping a request's prompt and reply by default on a local setup, and model pages that show what
Ollama already knows (size, quantization, context).

## 4. Video

Screen recording, up to 3 minutes: `make fight` running, fight card, and what changed in `team.yml` and why.
