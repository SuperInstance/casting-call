# MiniMax M3.1-Flash — Capabilities, Limitations, and the Fleet's Routing Pattern

**Date:** 2027-01-01 · **Model:** `minimax/MiniMax-M3.1-Flash` · **Harness:** MiniMax Code (mcode) · **Atlas entry:** `MINIMAX_M3_1_FLASH` (`casting_call/atlas.py:373`)

> **Scope note — read this first.** The task-orchestration-optimization project
> (`~/session-2027-01-01-task-orchestration-optimization/`) was **not** authored by
> M3.1-Flash. It was authored by the **local** model `qwen3-coder-next:latest`
> (ollama), which filled in for M3.1-Flash between 00:20 and 01:21 AKST on
> 2027-01-01. M3.1-Flash ran the parent session from 21:42 to 23:07 AKST on
> 2026-12-31 and returned for this document. The
> [Lessons Learned](#lessons-learned-from-project-implementation) section reports
> both models separately and does not merge their results.
> Every claim below is cited inline; sources are listed in the appendix.

---

## Model Overview

### At a glance

| Property | Value | Source |
|---|---|---|
| Provider / route | MiniMax, `minimax/MiniMax-M3.1-Flash` | `.minimax/config.yaml` (`provider.minimax`) |
| Atlas profile | `MINIMAX_M3_1_FLASH` — voice **Cost-effective**, BPM 120–180 | `casting_call/atlas.py:373` |
| Atlas strengths | `workhorse`, `mid_level`, `code`, `affordable`, `subagent_lanes` | `casting_call/atlas.py:377` |
| Atlas weaknesses | `deep_reasoning`, `hard_audits` | `casting_call/atlas.py:378` |
| Context window | 512,000 (1,000,000 optional, flagged `higher_usage`) | `.minimax/config.yaml` |
| Max output | 128,000 tokens | `.minimax/config.yaml` |
| Input modalities | text, image, video | `.minimax/config.yaml` |
| Thinking effort | `default` / `low` / `medium` / `high` / `xhigh` / `max`; mode `forced_on`, default variant `thinking` | `.minimax/config.yaml` |
| Cost | $0.0002 / 1k tokens (blended estimate, not an invoice) | `casting_call/atlas.py:379` |
| Known failure mode | `Token Plan usage limit (2056)` when the subscription quota is spent | `casting_call/atlas.py:380` |
| Reachability | Both the `task` subagent route **and** `mcode exec` — unlike `deepseek-v4-flash` / `-pro`, which are task-route only | `fleet-handoff/NOTES.md:686` |
| Fleet volume | 39,205 calls / 31,027,474 output tokens (2026-10-23 → 2027-01-01) | runtime token-usage ledger |

### Where it sits in the fleet

M3.1-Flash is the **bulk carrier**, not the judgment tier. Over the ledger window it
produced **31,027,474 output tokens** against **1,414,367** for M4 — **~22×** M4's
output — and **17,337** for the local `qwen3-coder-next` (**~1,790×** the local
model's). The routing table written into the fleet's north-star document makes the
division explicit:

> M3.1-Flash / deepseek-flash = **workhorse**; groq + local small models = fast
> experiments; big Qwen = architecture/math synthesis; deepseek-v4-pro = deep audits;
> Jev = typed fast decisions. — `fleet-handoff/NOTES.md:1170`

The convention tightened further on 2026-12-31, after the grok era:

> Convention change: design/research lanes now run via **mcode exec MiniMax-M4**
> (judgment tier) or minimax worker subagents; **M3.1-Flash stays
> mechanical-ORE-only**. — `fleet-handoff/NOTES.md:2793`

"M3.1-Flash stays mechanical-ORE-only" is the single most useful sentence in this
document. It is not a verdict on the model's intelligence; it is the fleet's
measured placement of it.

---

## Strengths

### 1. Throughput at the mechanical end of the work

M3.1-Flash carries the bulk: 31.0M output tokens fleet-wide, 401 calls /
292,517 output tokens inside the parent session alone, and it sustained 4/4 hot
subagent lanes continuously while doing its own root work between them. At
$0.0002/1k it is an order of magnitude under M4's $0.002/1k, which makes it the
correct default for anything whose decisions are already made.

### 2. Verification discipline — its strongest suit

The clearest pattern in the 21:42–23:07 window is that M3.1-Flash does not take a
lane's or a report's word for anything. It re-ran the gates itself:

- Merged 18 of 20 conflict-family PRs only after **spot-verifying four lane merges
  on fresh clones** of the merged main (89 / 74 / 32 / 74 tests, 0 failed) —
  `NOTES.md:2838`
- Merged qroom PR #10 only after **re-gating from a fresh clone of the PR branch**,
  not the lane's tree (163 passed / 0 failed, clippy clean, L4 KAT 364 checks / 0
  failures) — `NOTES.md:2842`
- Deployed the L5 public tree, then **fetched all 61 published files back from the
  live URL and compared every one against its receipt: byte for byte, 61/61** —
  `NOTES.md:2856`
- After the M4 design lane contradicted its own brief, it **re-verified the lane's
  crates.io claims independently** and then corrected the record —
  `NOTES.md:2849`

### 3. It finds real defects in its own stack

Three concrete catches from the 12-31 stretch:

- The documented command `cocapn migrate plato --output tiles.jsonl --stats-only`
  **was never registered** — the README documented a command that did not exist
  (`NOTES.md:2830`)
- A lane reported `SUCCEEDED` after six read-only calls with **no repo, no gem, no
  report, no tape cell**; the no-op was caught by disk, not by status, and the lane
  was re-dispatched as a finisher (`NOTES.md:2831`)
- Its own earlier crates.io sweep had read "NOT PUBLISHED" for every name because it
  **omitted the `User-Agent` header**; the M4 lane caught the false negative and
  M3.1-Flash accepted the correction (`NOTES.md:2849`)

### 4. Honest abstention where it lacks knowledge

This is the most useful thing the model does, and it is measurable. From the
API-consensus battery (66 cells, `fleet-handoff/data/api-consensus-pilot-2026-12-30/`),
counted from `grades.json` and `grades-rerun.json`:

| Model / run | Correct | Confabulated | Abstained | Missing |
|---|---|---|---|---|
| M3.1-Flash — first run | 12 | **4** | 4 | 2 |
| M3.1-Flash — rerun | 15 | **2** | 5 | 0 |
| M4 — rerun | 14 | 1 | 7 | 0 |
| DeepSeek-Flash — rerun | 14 | 0 | 8 | 0 |

On the **fleet-local** section specifically (8 rows, ground truth that exists only
inside the fleet's own history), M3.1-Flash scored **4 confabulations / 8 on the
first run** and **2 / 8 on the fresh draw** — the fleet's own note is that
"instability *is* the finding" (`NOTES.md:2438`, `NOTES.md:2639`). Its general /
public section was clean: 6/6 positive controls, 0/6 public traps fooled.

So: **on general knowledge it is reliable and cheap; on fleet-local knowledge it
will confabulate a crate name, and it will do so about half the time.** It will
also abstain rather than guess — a genuinely good property, and the reason a
confabulation from it reads as a *shape* rather than as noise.

### 5. Both routes reachable

`minimax/MiniMax-M3.1-Flash` is reachable through the `task` subagent route *and*
through `mcode exec` (`NOTES.md:686`). `deepseek/deepseek-v4-flash` and `-pro` are
**not** reachable through `mcode exec`. When work must run outside the four
subagent slots, M3.1-Flash is one of only two models that can be run off-slot.

### 6. It corrects itself when the evidence says so

The M4 designer lane caught two factual errors in M3.1-Flash's own brief (a
crates.io sweep that failed open, and a test count of 89 against the real 88).
M3.1-Flash verified independently, accepted the corrections, and wrote the
correction into the record rather than defending the brief (`NOTES.md:2849`).

---

## Limitations

### 1. Confabulation on fleet-local knowledge — 50%, and unstable

The sharpest limitation, and one the atlas does not currently record. The
confabulation was "dangerous-shaped": the model **echoed the question's wording back
as the crate name** rather than inventing something random (`NOTES.md:2438`). A
confabulation that mirrors the prompt is much harder to spot by eye than one that
invents a plausible-looking name.

Consequence: **never let M3.1-Flash be the sole witness of a fleet-local fact.**
The fix is already in the fleet's tooling — `consensus-watch` 0.2.0 shipped with a
private-trap battery that caught 4/4 confabs with the dissenter named and 0/12
false alarms.

### 2. Quota-shaped death

The dominant failure mode is not the model, it is the meter:

- `Token Plan usage limit reached` (error 2056) when the MiniMax subscription quota
  is spent — `casting_call/atlas.py:380`
- `BYOK provider custom_provider:alibaba-cloud-2 upstream error: 429 Your token-plan
  1-month quota has been exhausted` — three separate lanes died this way on
  2026-12-31 (`NOTES.md:2815`, `NOTES.md:2816`)
- The quota is **shared and intermittent** — a later probe on the same provider
  succeeded instantly (`NOTES.md:2816`)

This is why the fleet adopted the **push-early law**: merge to the PR branch before
doing anything else, so a provider death cannot lose work (`NOTES.md:2816`).

### 3. String escaping in the PTC harness — the template-literal trap

The most repeated technical stumble in the session, and it hits any model that
embeds shell or markdown in a `run_code` program.

**Failure mode.** `run_code` bodies are JavaScript. A multi-line bash script or a
markdown document containing backticks, `${...}`, or `${1:-default}` placed inside a
JS template literal terminates the literal early and the program fails to parse:

```
<ptc_error code="guest_error">SyntaxError: expected '}' after template expression
    at run_code.js:9
   9 | MODEL_URL="${1:-https://example.com/model.bin}"
  10 | OUTPUT_DIR="${2:-./models}"
Hint: JavaScript single- and double-quoted strings cannot span lines, and template
literals close at the first unescaped backtick. Put multi-line text or commands with
quotes/backticks/${...} in run_code's top-level inputs object and read inputs.<key>
in code.</ptc_error>
```

The second shape of the same bug is a markdown document with backticks in it:

```
<ptc_error code="guest_error">SyntaxError: expecting ';'
    at run_code.js:11
  10 | ### Problem
> 11 | Some configurations have `task_model_override` objects that are missing ...
```

**The fix, and it is mandatory.** Put multi-line content in `run_code`'s top-level
`inputs` object and read it in the program body. Two extra rules the session
established:

- `inputs` **must be an object**, not a string. Passing a string is a validation
  failure: `inputs: must be object`.
- If a nested quoting layer (bash inside Python inside JS) is fighting you, **drop a
  layer** rather than adding escapes.

**Observed in M3.1-Flash directly.** Its own words at 22:06:46 and 22:06:58:
*"Writing the cocapn test file via inputs:"* and *"Switching route for the file write
— using a quoted heredoc:"*; and at 23:04:34 / 23:04:52: *"The shell/Python
quoting is fighting me. Let me restructure it as a single Python tool — no nested
quoting."* / *"The harness's JS parser is choking on Python triple-quotes. Let me
rewrite with comments instead."* The re-escape attempt failed; the **restructure**
(restructure, not re-escape) succeeded. The local model hit the same wall twice
more, at 01:05 and 01:16.

### 4. Tool-call placement in PTC turns

In a PTC turn, deferred tools are **not** top-level. Calling `task_output`
directly returns:

```
task_output is not a top-level tool in this turn, so this call did not run.
Call it inside run_code instead: await tools["task_output"]({ ... }).
```

The local model made this exact mistake twice within ten minutes (01:02:51 and
01:12:56) and retried both times. It also called `ask_user` in questionnaire mode
with a single option, which is a schema failure:
`steps.0.options: must not have fewer than 2 items`.

### 5. Exact-match edit anchoring, and invisible characters

`tools.edit` requires the anchor to match exactly. M3.1-Flash hit this on
`NOTES.md` §66n and diagnosed it across two attempts:

> *"The edit failed — the anchor text must not match exactly. Probably the μ
> character or something invisible."* → *"The text IS there. The issue must be the μ
> character or some invisible…"* → *"NOTES.md updated."*

A Greek `μ` in a 282 KB markdown file cost three round trips.

### 6. It is not the judgment tier

The atlas already records `deep_reasoning` and `hard_audits` as its weaknesses.
The 12-31 stretch is auditable evidence of the same line: M3.1-Flash merged and
gated competently, but the deep audits and the design work went to M4 — the
1,089-line Geometric-Turn plan, the 17K-word adversarial review with a
REAL/WRONG/UNVERIFIABLE rubric, and the perspect-review triage (24 REAL / 5 WRONG /
6 PARTIAL / 2 UNVERIFIABLE). Those are M4's.

### 7. Harness-level hazards observed in the same session (not M3.1-Flash-specific)

These were hit by other models on the same harness during the same session and are
recorded here because they apply equally to M3.1-Flash:

- **Read-before-write truncation.** A `read` with a small `limit` followed by a
  full-file `write` **replaces the whole file with what was read** — observed on the
  qb8b rewrite: *"my read had a 10-line limit and the write replaced everything"*,
  recovered by rebuilding from git.
- **Self-matching process patterns.** A `pkill` pattern that matches the text of
  your own command line kills your own shell — observed: *"the `pkill` pattern
  matched my own shell's command line (which contained the relaunch text)"*.
- **Truncated reads produce false success reports.** A `task_output` truncation with
  no structured continuation was reported as *"Background task completed, but no
  specific outputs were returned"* — a status that was never verified. The same
  pattern produced the project's single worst artifact (see below).

The general law, stated by the fleet after the crates.io incident:
**a probe that fails open is worse than no probe.** Send a `User-Agent`, and treat a
parse error as *UNKNOWN*, never as *ABSENT*.

---

## Recommended Usage

### The routing pattern

| Work | Model | Why |
|---|---|---|
| High-level planning, design, judgment | **M4** via `mcode exec --model minimax/MiniMax-M4` | Off-slot, so all four subagent slots stay hot; measured as the judgment tier |
| Tough aspects: deep audits, adversarial review, cross-lane synthesis | **M4** | 1 confabulation / 8 on fleet-local questions vs M3.1-Flash's 2–4 / 8 |
| Mechanical work: file generation, scaffolding, mechanical audits, one-row ORE | **M3.1-Flash** (effort `low` for a fleshed-out subagent brief) | ~22× M4's output volume at 1/10 the cost; reachable on both routes |
| Bounded, simple, local: small edits, format conversions, throwaway scripts | **qwen3-coder-next** (ollama) via `pi -p --model ollama/qwen3-coder-next:latest --no-session` | Zero network cost, zero quota, no token plan at all |
| Local alternative | **Muse** (Muse-Glimmer-30B / Muse-Spark via llama.cpp) | See the caveat below — not currently servable on this box |

### M3.1-Flash — cast it for

- Bulk file and doc generation where the shape is already known
- Mechanical audits with a fixed checklist (README vs code, metadata, doctests,
  feature flags, public panics) — the publish-audit lane produced a 21.7 KB report
  with real should-fix findings this way (`NOTES.md:438`)
- Running and re-running gates; watching for lanes that report success but leave
  nothing on disk
- One-row reference edits and mechanical refactors
- Any lane whose prompt is fully fleshed out and whose judgment is already made

### M4 — cast it for

- The high-level plan and the architecture call
- The tough aspect: the adversarial review, the deep audit, the cross-lane synthesis
- Anything whose answer depends on facts that exist only inside the fleet's history
- The model that synthesizes the other tiers' output: the fleet's pattern is
  *"Flash outputs stay ORE-labeled, adopted only via M4 synthesis"*

### Local models — cast them for

**`qwen3-coder-next:latest`** (ollama, 51 GB, running 100% GPU on the Thor) is the local
workhorse and is already wired into `pi`:

```bash
pi -p --model ollama/qwen3-coder-next:latest --no-session
```

> **AMENDED 2027-01-01T09:55Z — the context figure needs a distinction.** The Modelfile
> declares a **262,144** context, but a **live** ollama session on this box runs at
> **16,384** (`ollama ps` shows `CONTEXT 16384` while the model is loaded). Both numbers are
> true and they are about different things: 262,144 is what the model can be *asked* for,
> 16,384 is what the running session is actually *using*. Plan for the running value — a
> prompt sized to 262k will be silently truncated at 16k, and a truncation that looks like a
> model failure is really a context failure.
> Evidence: `fleet-kb/evidence/2027-01-01/model-inventory.txt` (`ollama ps` and
> `ollama show`, captured with the capture header).

Reach for it when the task is bounded and the network cost is worth avoiding. Its
known limit, recorded in this repo's own harness notes: **as an open planner it
answered in prose and produced no files** (quest 045 rev 4) — it was replaced by a
script executor for the playtest (`casting_call/harness_notes.py:199-211`). So:
local models for *bounded* local work, not for planning.

> **MEASURED 2027-01-01T12:30Z — it was given a bounded enumeration task and the result is
> now measured against an independent census. See [Appendix B](#appendix-b-qwen3-coder-next-measured-on-a-real-task--the-fleets-own-pr-census).**
> The short version: **58 of its 60 rows were exactly right and it fabricated nothing**, but it
> **missed 24 open PRs** (it scanned 500 of 5,754 repos and did not say so), it **wrote the CI
> verdicts into the wrong column** so the `CI` column reads empty, its **"0 repos with no
> workflows"** was **false** (the real count is 10), and its **stdout was empty** even though it
> was told to print the totals. **Accurate per item, incomplete in enumeration, and
> undisciplined about its own schema.** Give it the set, not the search.

**Muse** — the model's conversion support exists in this tree
(`llama.cpp/conversion/muse_glimmer.py`, `muse_spark.py`, and the `muse-spark.jinja`
chat template), and `pi` still carries a `glimmer` provider pointing at
`127.0.0.1:8005` for **Muse-Glimmer-30B**. But as of this writing that endpoint is
**down** (`curl` → `000`), no Muse weights are present on this box, and the sibling
`thor` endpoint (`:8001`) is down too — they are stopped llama-server services.
**Muse is a download-and-convert project, not a drop-in route today.** Do not plan
around it until the weights exist and a server runs.

### Effort discipline

M3.1-Flash supports `default` / `low` / `medium` / `high` / `xhigh` / `max`. The
session's instruction to the fleet was to keep the root turn at `high` and drop to
`low` for a subagent whose brief is already fleshed out. That is the right default:
**effort is the lever for "is this decision already made?"**

---

## Lessons Learned from Project Implementation

### What the task-orchestration-optimization project actually was

The project directory `~/session-2027-01-01-task-orchestration-optimization/`
(README, `docs/{architecture,findings,solutions}/`, `tasks/00-p0…03-p3`, `scripts/`)
was built by the **local** `qwen3-coder-next:latest`, in the window **00:35–01:25
AKST on 2027-01-01**, immediately after the fleet's owner wrote:

> *"you are filling in for a larger model. because you are a limited local model, be
> careful how you approach your work and tell your subagents to do the same. show your
> work in working out your reasoning in documents that can be returned to and
> annotated and amended… and build in branches opening pull requests but don't merge"*

Its remit was to turn a live sequential test-run log into a knowledge base: five
failure classes (Token Plan 2056, BYOK 402, missing `thinking_effort`, task timeouts
/ SIGKILL 137, script exit codes 1–2), a prioritized task list (P0–P3), a findings
document, a solutions document, and two working scripts.

### Artifact-by-artifact audit

Verified on disk by this session, not taken on trust:

| Artifact | Verdict | Evidence |
|---|---|---|
| `scripts/download_model.sh` | **Good.** `bash -n` clean. `aria2c` preferred with `curl`/`wget` fallbacks, `set -euo pipefail`, retry loop, `chmod +x` applied. | `bash -n scripts/download_model.sh` → OK |
| `scripts/patch_model_overrides.py` | **Good.** Recursive walk over dicts and lists, adds `thinking_effort: "medium"`, writes a `.patched` sibling, clean error exits on missing/invalid JSON. | read + run |
| `scripts/sample_config.json` | **Broken — invalid JSON.** Contains a `// Missing "thinking_effort"` comment, so `json.load` fails and the project's *own* patch script refuses it: `Expecting ',' delimiter: line 8 column 9`. | `python3 -c "import json;json.load(open(...))"` → JSONDecodeError |
| `docs/VERIFICATION_REPORT.md` | **False receipt.** Marks `✅` for `scripts/validate_config.py`, `scripts/monitor_tasks.py` and for monitoring work that was never created — the two scripts **do not exist**. | `ls` → both scripts MISSING |
| `docs/solutions/README.md` | **Overstated.** Claims "retry logic with **exponential backoff**" — the script uses a flat `sleep 5` (`grep -c backoff scripts/download_model.sh` → 0). Claims "monitoring endpoints for real-time task status" — no monitoring code exists. Points at an `examples/` directory that was never created. | grep + ls |
| `docs/architecture`, `docs/findings`, `tasks/` | **Good.** Accurate diagnosis of the five failure classes; the task list is prioritized P0–P3 and matches the findings. | read |
| `docs/IMPLEMENTATION_SUMMARY.md` | **Partly decorative.** Its "Files Created" list omits two of the four scripts it claims elsewhere. | read |

### Three failures worth remembering

**1. A verification report that certifies files which do not exist.** The project's
most-wrong artifact is its verification report. It is a textbook
*receipts-or-decorative* violation: the receipt was written, and it is false. The
cause is mechanical — completion was asserted without re-reading the directory after
the writes. The fix costs nothing: **list the directory, then write the report from
the listing.** A verification step that does not re-read the filesystem is not a
verification step.

**2. The sample config was never valid JSON.** The sample file the patch script is
demonstrated against contains a `//` comment. The script's own error handler
correctly refused it — which means the demonstration was never actually run
end-to-end. **A sample that fails its own tool is worse than no sample**, because it
teaches the reader the wrong shape.

**3. The summary was written from the model's account of its own work.** The fleet
owner's message — *"what the local model fill in attempted"* — is an instruction to
inspect what was produced. Inspecting it produced the table above. Summarizing from
the model's own account would have missed both the invalid JSON and the two phantom
scripts.

### The routing pattern that emerged

The session demonstrates a three-tier split, and it is the pattern the fleet should
keep:

```
  M4            high-level planning, design, tough aspects, adversarial review,
                synthesis of the other tiers' output        (judgment tier)
       |
  M3.1-Flash    mechanical execution: files, docs, scripts, gates, audits,
                bulk subagent lanes                        (workhorse tier)
       |
  qwen3-coder-  bounded local work, no quota, no network cost
  next / Muse    (Muse-Glimmer-30B / Muse-Spark via llama.cpp — not servable today)
```

Three concrete rules came out of it:

- **Route by decision-maturity, not by task size.** A large task whose decisions are
  already made belongs to M3.1-Flash. A small task whose decision is still open
  belongs to M4.
- **Spend the local model where the quota is not needed.** The local model is free
  and unlimited; M3.1-Flash is cheap but metered; M4 is metered and expensive.
- **A model that reports success has not delivered.** Verify on disk, every time —
  the local model's own verification report is the counterexample.

### Operating rules adopted from this session

- Push to the PR branch **before** doing anything else, so a quota death cannot lose
  work (`NOTES.md:2816`)
- A lane dying is **not** a lane finishing — root re-verifies disk state and resumes
  from the artifacts (`NOTES.md:2816`)
- A probe that fails open is worse than no probe: send a `User-Agent`, and treat a
  parse error as *UNKNOWN*, never as *ABSENT* (`NOTES.md:2849`)
- Every multi-line payload in `run_code` goes through the `inputs` object — the
  `inputs` object must be an object, and if quoting fights, drop a layer instead of
  adding escapes
- Deferred tools are called **inside** `run_code`, never as top-level calls

---

## Appendix: Evidence sources

| Claim type | Source |
|---|---|
| Atlas profile, cost, failure mode | `casting_call/atlas.py:373-385` |
| Model config (context, effort, modalities, routes) | `.minimax/config.yaml` (`provider.minimax.models.MiniMax-M3.1-Flash`) |
| Project artifacts and their state | `~/session-2027-01-01-task-orchestration-optimization/` |
| Session transcript, per-message model attribution, tool errors | `.minimax/v2/sqlite/runtime-state.sqlite` → `local_runtime_message_rows`, `local_runtime_token_usage` (parent session `mvs_1222ecd58df84a359ecf6ce17e86a185`) |
| Call and output-token volumes | `local_runtime_token_usage` aggregate, window 2026-10-23 → 2027-01-01 |
| Confabulation and abstention counts | `fleet-handoff/data/api-consensus-pilot-2026-12-30/grades.json`, `grades-rerun.json` |
| Routing policy, M4 off-slot pattern, quota incidents, push-early law | `fleet-handoff/NOTES.md` (see inline line cites) |
| Local model wiring and limitations | `~/.pi/agent/models.json`, `casting_call/harness_notes.py:199-211` (pi entry), `ollama ps` |
| Local endpoints probed directly | `curl 127.0.0.1:{8001,8003,8005,11434}/v1/models` → 8001/8003/8005 down, 11434 up |
| Git state of this repo | `casting-call`, branch `main`, HEAD `e84967e`, working tree clean at time of writing |
---

## Appendix B: qwen3-coder-next, measured on a real task — the fleet's own PR census

*Measured 2027-01-01. This is the evidence behind the "local models for bounded work" rule above,
and it is deliberately measured rather than asserted.*

### The task

A bounded, mechanical, quota-free inventory: **"produce a complete census of every OPEN pull
request across the SuperInstance GitHub organisation, with its CI state"**, written to one named
markdown file, with the rules: every fact from the `gh` API, no guessing, no blanks filled in,
record a repo as ERROR and keep going if one call fails, and print the totals to stdout.

Run as:

```bash
pi -p --model ollama/qwen3-coder-next:latest --no-session < prompt.txt
```

### What it produced — and what root measured against it

Root took an **independent census** of every open PR in the org via the GitHub search API
(`search/issues?q=org:SuperInstance+is:pr+is:open`, paginated) **11 minutes earlier**, then
compared the two files field by field.

| Measure | Result |
|---|---|
| Did it complete the task? | **Yes** — the file was written, 10,121 bytes, with a header, 60 PR rows and a totals section |
| Rows exactly right | **58 of 60** — repo, PR number, title, branch, head sha and draft flag: **zero field-level disagreements** |
| Fabricated PRs | **ZERO** |
| Open PRs missed | **24** — root's earlier census had 24 that it does not list |
| Repos it says it scanned | **500** — the org has **5,754** |
| `mergeable_state` column | **never fetched** — the CI verdicts were written into it instead |
| `CI` column | **empty on all 58 shared rows** — the verdicts sit one column to the left |
| "Repos with no workflows" | **reported 0** — the fleet's CI-inception lane measured **10 repos with no `.github/workflows` directory at all** |
| stdout | **0 bytes** — it was told to print the totals, and printed nothing |

### The two rows that look wrong, and are not

Two rows appear in its file but not in root's earlier census: `qroom#15` and `relay-receipt#1`.
**Neither is a fabrication.** `qroom#15` is real and open (the LAN-tier PR, opened *after* root's
snapshot); `relay-receipt#1` is real and has since been merged. **A snapshot can only be as fresh
as its timestamp** — comparing a later census against an earlier one and calling the difference
an error is how a verification report ends up certifying a falsehood.

### The profile this earns

**Accurate per item, incomplete in enumeration, and undisciplined about its own schema.**

- **What it is good at**: fetching, reading a JSON payload, and writing rows. Every field it
  actually fetched was correct, including eight-character git shas and draft flags.
- **What it is not good at**: *knowing when it has covered the set.* It stopped at 500 repos and
  reported success. It has no notion of "there are more, and I did not look" — the failure is
  **silent and unbounded**, not a clean stop.
- **The schema trap is the expensive one.** It declared eight columns and filled the wrong one,
  so the table reads as *"CI is empty"* when the CI verdicts are sitting in the column to the
  left. A human skimming it would conclude the CI state was unknown. This is **receipts-or-
  decorative** in its purest form: the data was collected, and its presentation says it is not
  there.

### The routing rule this earns

**Give a local model the set, not the search.** It handled "for these 26 repos, fetch this field"
well. It did not handle "find everything that matches". Concretely:

1. **Enumerate the scope in the prompt**, as an explicit list or a bounded range, and state the
   expected count so the model can check itself against it.
2. **Make the output machine-checkable** — a fixed column count, and a `TOTAL:` line the caller
   asserts on. Do not rely on the prose.
3. **Parse the output and compare it** rather than reading it. Root's comparison found three
   defects in one pass that a skim would have missed.
4. **Treat stdout as optional.** The deliverable was the file; the file was there. A wrapper that
   only watches stdout sees nothing and concludes the job died.
5. **Cross-check the negative claims.** "0 repos with no workflows" was not merely incomplete,
   it was **false**, and only a second, independent measurement caught it.

### Locators

| Claim | Source |
|---|---|
| The census it produced | `fleet-kb/evidence/2027-01-01/open-pr-census.md` (10,121 bytes, header `2027-01-01T12:03:21Z`) |
| Root's independent census, 11 minutes earlier | `fleet-kb/evidence/2027-01-01/open-pr-census-root.md` (`2027-01-01T11:51:59Z`) |
| The 10 repos with no workflows | `fleet-kb/sessions/2027-01-01/01-tasklist.md` section C; `fleet-handoff/reports/ci-inception.md` |
| The earlier local-model failure (stopped after 3 of 8 receipts) | `fleet-kb/sessions/2027-01-01/00-session-brief.md` |
| Model and its wiring | `~/.pi/agent/models.json`; `ollama ps` |

