---
name: operate
description: Drive AND diagnose a fragua run — enqueue, steer, land, and debug. Load this when the user says "run workflow X", "kick off change", "enqueue work", "start a run against …", "steer this run", "pause/cancel/resume run …", "send HITL input", "unquarantine <run>", "bump priority on …", "raise the retry/loop/goal-gate cap", "land/accept this run", "what's the status of run …", "tail/follow this run", "why did run X fail/hang/halt/pause", "what happened to <run>", "debug/diagnose this run", "is it stuck", "export this run", "import a run bundle", "inspect a CI run locally", or otherwise asks to operate on or investigate a run. Teaches pre-flight (provider credentials + a running harness so runs execute), enqueue (`fragua run`), watch + review (`fragua runs ls|inbox|status|tail|diff`), the operate verbs (`fragua runs steer|pause|cancel|resume|respond|unquarantine|priority|budget|max-retries|goal-gate|max-loops|release`, and `fragua runs wait` to block on a set of runs) with post-conditions, landing work (`fragua runs accept|discard`), moving runs between stores as a portable secret-free bundle (`fragua runs export` / `fragua show` / `fragua import`), and the HITL + quarantine protocols. Everything is a `fragua` CLI verb — no direct queries. Deep forensics on a failed/stuck run (the failure-mode playbook, transcript, per-call cost, artifacts) live in the load-on-demand reference `references/forensics.md`. Assumes the `fragua` CLI (on PATH, or `bun run fragua` in a checkout).
---

# operate — enqueue, watch, and control a live run

Go from a workflow (a bare name under `~/.fragua/workflows/` or `<cwd>/.fragua/workflows/`, or a literal `.yaml` path) to a running, observable run you can steer, land, and debug — **entirely through the `fragua` CLI, no direct queries**. Every action below is a `fragua` subcommand. When a run fails or hangs and the summary isn't enough, read the forensics reference (§10) — the failure-mode playbook + deep `--json` reads — loaded on demand.

Authoritative references: [`docs/cli.md`](../../../docs/cli.md) (every verb + flag + exit codes), [`docs/SPEC.md`](../../../docs/SPEC.md) §3 (primitives + control plane), [`docs/ARCHITECTURE.md`](../../../docs/ARCHITECTURE.md) §3 (event taxonomy).

---

## Fast path

```sh
fragua runs ls          # lists runs (reads the local store; no harness needed)
fragua providers ls     # at least one provider shows ✓

# Run. --input name=value (repeatable) binds the typed inputs declared in the
# workflow's `inputs:` block; --title sets the run title.
fragua run change --input task="rename foo() to bar() in packages/core"
fragua run deploy --input ticket=BUG-1 --input env=prod
```

`fragua run` saves the workflow, enqueues, and tails its event log until terminal. Terminal facts: `fact.run_terminated{status:"completed"}` (run completed), `fact.run_terminated{status:"errored"}` (run halted), `fact.run_terminated{status:"aborted"}` (run cancelled), `fact.run_paused{reason:"human"}` (HITL gate), `fact.run_paused` (any operator-resumable pause), `fact.run_quarantined`. Its exit code reflects the outcome — `0` completed, non-zero banded by halt / pause / quarantine reason (the same `cliExitCode` map `fragua ci` uses; full table in [`docs/cli.md`](../../../docs/cli.md#exit-codes)). A `paused_human` gate prompts you inline (on a TTY — answer and it keeps following) or exits `60` for `fragua runs respond`; `paused_auto` resumes itself on the retry timer.

> `fragua` and `bun run fragua <args…>` are interchangeable on a checkout; this doc uses the bare binary.

If the fast path works, nothing else here matters.

---

## 1. Pre-flight

The harness is one foreground process that runs the daemon (which executes runs). CLI verbs act directly on the local store — `~/.fragua/fragua.db`, or `--db <path>` for another instance — so they work even with the harness down; but a queued run only *makes progress* while the harness is running.

```sh
fragua runs ls          # lists runs (store read; succeeds with or without a harness)
fragua providers ls     # configured providers; ✓ = credentialed
```

`fragua runs ls` is not a liveness check — it reads the store and succeeds whenever the store exists. The harness's only job is *executing* runs; you can't tell it's down by listing — the symptom is a run that never leaves `queued`.

Common failures:

- **`fragua runs ls` errors** — no store at this path. `fragua harness` creates `~/.fragua/fragua.db` on first start; or check `--db`.
- **Runs stuck `queued`** — no harness running (or its daemon died / heartbeat stale): nothing is executing the queue. Start/restart `fragua harness` — but the user should run it themselves (don't start it on their behalf without asking; it attaches to the current shell).
- **Provider not credentialed** — enqueue fails `provider_unavailable`. Fix: `fragua providers add <provider>` or `fragua providers login <provider>`. A workflow with `type: judge` steps additionally needs a judge provider — `fragua providers add typesafe` (CI: `TYPESAFE_API_KEY`); missing, the run halts at its first judge with "provider typesafe is not credentialed". A judge step can name another backend with `provider:`, and one whose record marks auth optional (a local runtime) needs no credential at all.
- **`checkout_busy`** — `fragua run --checkout <path>` (or `--dirty`, or `runs accept`) refuses because another run still holds that checkout. The message names the holder and its status: wait for it to finish, or — once it is terminal — `fragua runs release <id>`. A halted or cancelled checkout run keeps holding until released.
- **`wrong_branch`** — `fragua runs accept` refuses because the checkout is not on the branch the run was based on (`runs status`'s `base:`). Switch to that branch, or confirm the current one with `--onto <branch>` (it must be checked out), or skip the check with `--force-branch`.
- **Model not registered** — enqueue fails `model_unresolved`. Register it (`fragua providers add-model <provider> <id> [--context-window N --max-tokens N --reasoning --input text,image --cost-input X --cost-output X --yes]`, or the full `fragua providers add --custom` wizard for a new provider) or switch the workflow's `model:`.

---

## 2. Enqueue — `fragua run`

```sh
fragua run <workflow>  \
  [--input name=value]   # typed input; repeat for several (gh-style)
  [--title "…"]          # set the run title now (suppresses the auto-titler)
  [--priority 10]        # higher runs first (queue tie-breaker)
  [--base <ref>]         # pin the base to a branch/tag/sha (resolved now); default: cwd HEAD, resolved now
  [--dirty]              # base the run on your uncommitted tree (captured now; untracked included, ignored excluded; not with --base)
  [--checkout <path>]    # run inside this existing checkout (no worktree; changes land in it directly); `.` = current one; not with --base/--dirty
  [--no-follow]          # enqueue and exit; print only the run id
  [--db path/to/db]      # target a specific store (default ~/.fragua/fragua.db)
```

`<workflow>` resolves: bare name → `~/.fragua/workflows/<name>.yaml` first, then `<cwd>/.fragua/workflows/<name>.yaml`; anything with `/` or ending `.yaml` is a literal path. `--input name=value` binds typed inputs (`${{ inputs.name }}`; a value `@path`/`@-` reads a file/stdin); a missing required input or out-of-range `choice` is rejected at enqueue. The run id prints immediately; terminal facts stream colorised (follow by default; `--no-follow` to opt out). Before `run queued` it prints the base the run will execute against — `base: <branch> @ <short sha> (clean | dirty: N files | detached)` — and the base is recorded on the run (`runs status` shows it while queued). If that is not the project's default branch and you didn't pass `--base`, a yellow `note: basing on <branch>, not <default>; pass --base <default> to pin` follows: the run is still enqueued, so if you meant the default branch, cancel it and re-run with `--base <default>`.

> **A multi-line or punctuation-heavy value → `@file`/`@-`, never an inline `--input x="…"`.** Your *shell* expands the quoted string before `fragua` sees it: backticks run as command substitution (silently deleting the wrapped words), `$(…)` / `$VAR` get evaluated, and embedded quotes truncate it — so a long task prompt arrives mangled, and the run executes against corrupted text. Write the prompt to a file and pass `--input task=@prompt.txt` (or pipe it via `--input task=@-`). This is purely about getting the bytes past the shell intact; the workflow's `${{ inputs.x }}` substitution is a separate, safe step.

`--checkout <path>` runs in an existing checkout of the same repository instead of a fresh worktree — the run's changes land directly in it, and its base is captured when it first starts. **Busy rule:** one run holds a checkout from enqueue until it is released (automatically on a recorded completion or if it never started; otherwise `fragua runs release <id>`). While held, another `--checkout` run on it, a `--dirty` run over it, and an `accept` into it refuse `checkout_busy`. The PR-review pattern: `git worktree add ../feature-wt feature` once, then repeated `fragua run … --checkout ../feature-wt`. See `docs/execution-model.md` § Checkout runs.

Every `bash` call and `tool` step in the run sees `$FRAGUA_RUN_ID` (the run's id, engine-set, shell-only) — see `docs/execution-model.md` § Per-run branches.

---

## 3. Watch a run

```sh
fragua runs ls [--status queued,running,…] [--limit N] [--summary]   # one line per run: id · status · title; --summary: fleet status rollup
fragua runs inbox                                        # runs awaiting an operator decision (2 sections)
fragua runs status <id>                                  # one run: lifecycle + outcome + the why (pause/halt reason, quarantine orphans, HITL gate)
fragua runs tail <id> [--full]                           # follow an existing run's event log to terminal (live; backfills the last 200 events, --full for the whole log)
fragua runs wait <id...> | --workflow <name> | --all-running   # block until a SET of runs settles; one line per run per change
     [--timeout <dur>] [--settle terminal|blocked]       #   exit 0 (all completed) / banded (halt 10–18, paused 30–39, quarantine 50–51) / 60 (paused_human) / 75 (timeout)
fragua runs diff <id> [--against base|previous|<eventIdx>] [--snap <eventIdx>] [--path <p>]   # review the change
```

`fragua run` tails the run it enqueues; to watch a run you *didn't* just start, `fragua runs tail <id>` (live event log to terminal, same renderer + inline HITL picker); for a one-shot snapshot, `fragua runs status <id>` (which also prints a "requeued after daemon crash" line when the startup sweep recovered the run). `inbox` is the operator's worklist: **NEEDS INPUT** (blocked: HITL / paused / quarantined) and **READY TO LAND** (terminal runs with recoverable work + diffstat).

**Two status words, don't conflate.** Lifecycle (`queued | running | completed | halted | cancelled | paused | paused_human | paused_auto | quarantined`) answers "still going?"; outcome (`success | fail | null`) answers "did it succeed?" once terminal. `fragua runs ls` shows the lifecycle status.

**Move a run between stores (experimental).** A run that executed elsewhere — a CI `.fragua` artifact, a teammate's box — imports into your store so you can inspect it here:

```sh
fragua runs export <id> --to <file.fragua>   # write a run as a portable, secret-free bundle (warns on liveLiteralHit — treat such a bundle as secret-bearing; rotate the implicated credential before sharing)
fragua show <file.fragua>                     # validate + summarize a bundle (no store needed)
fragua import <file.fragua> [--db <target>]   # merge its runs into a store (default: the harness store)
```

A bundle is its own entity: it carries each run's raw **event log**, transcript, workflow, and artifact blobs — **never credentials** (secret-free by construction), and **no `run_state`** (that's a projection, re-derived on import by replaying the log). `fragua ci --export <file.fragua>` writes the same bundle for the run it just executed. `import` is a store-client like the other verbs — it lands in an **existing** store (never creates or migrates one); the imported run is **inert** (its derived `cwd` is null, so the daemon never picks it up), and `runs status|events|messages <id>` work against it. A bundle from a newer engine still imports for inspection — only *resume* would gate on the contract version, and resume of an imported run isn't supported (inspect, not resume). The format and verbs are release-gated and may change.

```sh
# Block until a set of runs settles — replaces a hand-rolled `runs ls | grep` loop.
# Polls the read plane (no HTTP), prints one line per run per lifecycle change, and
# exits through the shared cli-exit map: 0 when all completed, the halt/quarantine
# band on a failure, 60 when any run is blocked awaiting input, 75 on --timeout.
fragua runs wait "$RID"                          # one or more ids
fragua runs wait --workflow nightly-sweep        # every currently-active run of a workflow
fragua runs wait --all-running --timeout 30m     # the whole fleet, with a deadline
```

A run is *settled* when terminal (completed/halted/cancelled/quarantined) or — under the default `--settle blocked` — when blocked (paused/paused_human): an operator wait should stop the moment a run needs them. `--settle terminal` keeps polling through a pause; `paused_auto` is never settled (the daemon owns its wake), so `wait` polls through it in both modes.

**Lifecycle states beyond `running`/`completed`:**

- `queued` — waiting for a dispatch slot. Not broken; no daemon = no dispatch.
- `paused_human` — a `human` node yielded. Answer with `fragua runs respond` (§5).
- `paused` — operator-resumable. `fragua runs status <id>` surfaces the reason: `operator` / `provider_error` (fix creds/request) / `payment_required` (top up the provider) / `budget` (raise via `fragua runs budget`, then `resume`) / `max_retries` / `goal_gate` / `max_loops` (raise the cap via `fragua runs max-retries|goal-gate|max-loops`, then `resume` — §4) / `abort_loop` / `provider_exhausted` (naked `resume` only) / `engine_incompatible` (daemon version mismatch; heals when a capable daemon runs).
- `paused_auto` — daemon owes a clock tick (`provider_retry`, `handler_retry`, or `timeout_retry`); frees its slot and re-queues itself when the backoff passes. A `provider_retry` wait can last hours when the provider's `Retry-After` asks for it (honoured up to the 6h cap, config `provider-retry-after-max-ms`; above it the run pauses as `provider_error` with a `detail` naming both durations) — `fragua runs status` shows `retrying at <time> (provider asked for 3h25m)`. No action unless the timer never fires (check the harness). Short-circuit with `fragua runs resume`.
- `quarantined` — orphan side effect; resolve with `fragua runs unquarantine` (§6).
- `halted` / `cancelled` — terminal. `fragua runs status <id>` shows the halt `reason` + detail; for deep failure analysis (transcript, the failing step), the forensics reference (§10).

If the last event is `fact.node_started` with no follow-up past the node's `maxMs` and the watchdog hasn't fired, the daemon is wedged — run `fragua doctor`, then the forensics reference (§10).

---

## 4. Control plane — `fragua runs <verb>`

Each verb appends an `intent.*` event the daemon folds on its next tick (~50ms); intents are **always appendable** (no OCC), so a verb succeeds even if the daemon hasn't acted yet. Each prints the intent `seq` — quote it so the user can find the action in the stream.

| Command | Intent | Post-condition |
|---|---|---|
| `fragua runs steer <id> "<text>"` | `intent.steering_requested` | Handler is not aborted: the text is injected into the running agent's steering queue (`fact.steering_applied`). If no handler is dispatched, or a pause/cancel arrives with it, the next dispatch sees the text instead. |
| `fragua runs pause <id>` | `intent.pause_requested` | Handler aborts (`cause:"pause"`); → `paused` (`reason:"operator"`). |
| `fragua runs cancel <id> [--reason <t>]` | `intent.cancel_requested` | Handler aborts; terminal `fact.run_terminated{status:"aborted"}`. No resume path. |
| `fragua runs resume <id> [--note <t>]` | `intent.resume` | Any `paused_*` run → `queued`. |
| `fragua runs respond <id> [route] [--note <t>]` | `intent.human_input` | Answers a `paused_human` gate; route must be in the gate's enum (§5). |
| `fragua runs unquarantine <id> --resolution treat_as_done\|retry\|cancel` | `intent.unquarantine` | Resolves an orphan side effect (§6). |
| `fragua runs release <id>` | `intent.checkout_release` (+ `fact.checkout_released`, written in the same transaction — synchronous, no daemon) | A terminal `--checkout` run stops holding its checkout: `runs status` drops `held — release with …`, and new `--checkout` / `--dirty` / `accept` on that checkout proceed. Refuses `not_checkout_run` / `not_terminal` (cancel first) / `already_released`. Right after a completion the terminal snapshot may still be recording; release doesn't wait (the message says so). |
| `fragua runs priority <id> <n> [--note <t>]` | `intent.priority_adjusted` | Re-orders the queue; running runs unaffected. |
| `fragua runs budget <id> --scope <s> --metric <m> --new-limit <n> [--note <t>]` | `intent.budget_adjusted` | Raises a cap; doesn't wake on its own — pair with `resume`. |
| `fragua runs max-retries <id> <n> --node <nodeId> [--note <t>]` | `intent.max_retries_adjusted` | Raises one node's handler-retry cap on a `paused{reason:"max_retries"}` run; pair with `resume`. |
| `fragua runs goal-gate <id> <n> [--note <t>]` | `intent.goal_gate_adjusted` | Raises the goal-gate retry cap on a `paused{reason:"goal_gate"}` run; pair with `resume`. |
| `fragua runs max-loops <id> <n> [--note <t>]` | `intent.max_loops_adjusted` | Raises the per-run dispatch ceiling on a `paused{reason:"max_loops"}` run; pair with `resume`. |

The last four (`budget` / `max-retries` / `goal-gate` / `max-loops`) only raise a ceiling — they never wake the run. Always follow with `fragua runs resume`.

### Steering

Injects text into the running agent's steering queue without aborting the handler (a steer-only batch never trips the abort). Use small, specific nudges. After `fragua runs steer`, expect `fact.steering_applied { intentSeq: <seq>, disposition: "delivered" | "buffered", targets }`. `delivered` means the model saw the text. `buffered` means the agent had not registered yet. If a pause or cancel arrives in the same batch, the handler is aborted and the steer text is replayed from the fold on the next dispatch. Long essays are the wrong tool — prefer `cancel` + a fresh run with a better prompt.

### Pause / cancel

`pause` is steer-without-text (resume later); `cancel` is terminal (no resume). When unsure, `pause` and decide later.

---

## 5. Human resume protocol

A `paused_human` run waits for input. `fragua runs respond <id>` (no route) renders an arrow-key menu of the gate's routes (human-readable labels) and reads your choice; `fragua runs respond <id> <route>` answers directly (scriptable). The route must be one of the gate's declared options — the CLI rejects an off-list route. A followed `fragua run` shows the same picker inline when it reaches the gate, then keeps following.

Present the decision to the user — don't answer on their behalf unless they've explicitly delegated it.

---

## 6. Quarantine resolution

A run lands in `quarantined` when the startup sweep finds a side-effect intent with no matching done/failed. The external effect may have succeeded, failed, or never landed — fragua can't tell, so the operator decides:

```sh
fragua runs unquarantine <id> --resolution treat_as_done|retry|cancel --note "<evidence>"
#   treat_as_done — assume it completed (strong provider idempotency)
#   retry         — replay (verified external state matches a re-try)
#   cancel        — stop the run (blast radius unclear)
```

For a `--checkout` run, `treat_as_done` and `retry` are refused with `[checkout_replay]` (both replay from the start over a tree the operator also owns) — `cancel` is the only resolution.

Inspect the orphaned intents first — `fragua runs status <id>` lists them (the `quarantined:` line) — and present options + evidence to the user. Never auto-choose.

---

## 7. Landing work — the inbox

A terminal run that left recoverable agent work sits in `fragua runs inbox` under **READY TO LAND**. Land or drop it:

```sh
fragua runs accept <id>    # replay the run's commits onto your current branch (HEAD in the run's cwd)
                           # + stage the uncommitted tail → `git commit` when ready
  [--onto <branch>]        # land on this checked-out branch even though the run was based on another
  [--force-branch]         # skip the base-branch check (not with --onto)
fragua runs discard <id>   # drop the run's refs/fragua/{snapshots,heads}/<id> (final)
```

`accept` runs synchronously: it first prints `target: <branch> @ <short HEAD>`, then `accepted (run <id>, replayed N; tail staged …)`. It refuses with a non-zero exit + reason on `wrong_branch` (the checkout is not on the run's recorded base branch — switch, or pass `--onto <branch>` / `--force-branch`; a base recorded as a sha, tag or `HEAD` is not checked), `conflict` (doesn't merge cleanly), `dirty_tree` (uncommitted local changes — stash/commit first), or `no_work`. The web accept does not check the branch. Review with `fragua runs diff <id>` before accepting. `discard` is terminal — a later `accept`/`discard` on a discarded run exits non-zero with `discarded`.

A run that commits on its own branch (`agent/$FRAGUA_RUN_ID`) lands through that branch, not the inbox: it never shows under READY TO LAND and `accept` refuses it, so merge or PR the branch, and prune it yourself (`docs/execution-model.md` § Per-run branches).

**Dirty-base runs** (`fragua run --dirty`; `runs status` shows `dirty base over <sha>`) land differently: `accept` writes the run's effect as **unstaged changes** in the run's checkout, touching only the paths the run changed and leaving HEAD and the index alone, and prints `landed as unstaged changes in <cwd>: … ; undo: git restore --source=<S> --worktree -- <paths>` (plus `plus delete: <paths>` for files it created). It needs no clean tree; `--autostash` is ignored. It refuses — writing nothing — with:

- `relocated_base` — the run moved its HEAD off its base; land by hand from the printed `git diff <S> <P>`;
- `checkout_moved` — your HEAD moved since the capture, or a path the run changed no longer holds its captured content;
- `checkout_unsafe_path` — a submodule, a fragua state path, a `.gitattributes`, or a path the capture never saw that now holds something (e.g. an ignored `.env`).

S, the captured base, stays at `refs/fragua/bases/<id>` — the undo and restore source if a land is interrupted. `discard` never deletes it; `fragua gc --snapshots` does.

**Checkout runs** (`fragua run --checkout`; `runs status` shows `in checkout <path>`) **never enter the inbox** — their changes are already in that checkout. `accept`/`discard` refuse `not_in_inbox`; commit the changes there, or undo the run with `git restore --source=<base> --worktree -- :/` (the base is `runs status`'s `base:` sha). Then `fragua runs release <id>` if it still shows `held`.

---

## 8. Schedules — recurring runs

A schedule fires a workflow on a fixed interval (`30m` / `1h` / `6h` / `24h` / `3d` / `7d`; cron is out of scope). Each fire enqueues a normal run carrying `schedule_id` lineage. Skip-on-overlap is the default; one coalesced catch-up after downtime.

```sh
fragua schedule add <workflow> --every 1h                 # create + fire immediately
fragua schedule add change --every 24h --input "sweep deps" --no-fire-on-create
fragua schedule list [--cwd <dir>]                         # tabular health view
fragua schedule pause | resume | rm <sch_id>               # resume: no catch-up; next fire = now + interval
```

If a schedule's workflow goes missing/unparseable at fire time, the dispatcher records `fact.schedule_invalid_workflow` and auto-pauses it — fix the file and `fragua schedule resume`. Transient run failures don't pause the schedule (maintenance workflows are idempotent).

---

## 9. Anti-patterns

- **Don't spam steer.** 5 aborts without progress pauses the run (`fact.run_paused{reason:"abort_loop"}`, operator-resumable); usually `cancel` + re-enqueue with a better prompt is right.
- **Don't write intents the user didn't ask for.** Steer / pause / cancel / unquarantine can lose work or change external state. Present evidence, let the user decide.
- **Don't `accept` a commit-base run over a dirty tree.** Commit/stash local changes first, or it refuses with `dirty_tree`. (Dirty-base runs from `--dirty` land per path as unstaged changes and don't need a clean tree.)
- **Don't `--checkout .` the checkout you are editing in unless you mean it.** Everything that changes there between the run's first start and its terminal snapshot is attributed to the run — including your own edits while it is paused — and the checkout is held until release.
- **Don't assume one daemon.** Parallel fraguas (different `--db`) coexist; pass `--db` to target one.
- **Don't treat `queued` as broken.** No daemon = no dispatch. Check the harness first.

---

## 10. Forensics — `references/forensics.md`

`runs status` + `runs events` answer most "why" questions. When they don't — a run failed or hung and you need the deep evidence — **read [`references/forensics.md`](references/forensics.md)** (load it on demand). It's the diagnosis playbook on CLI verbs: the failure-mode table (every halt/pause `reason` → the fix), the fact-event taxonomy, and the deep reads — `fragua runs events --json`, `runs steps --json`, `runs messages --json`, `runs artifacts`/`artifact`, and `fragua doctor` for instance/daemon liveness. All `fragua` verbs; SQLite appears only for the two reads with no verb yet (schedule audit trail, raw provider creds).
