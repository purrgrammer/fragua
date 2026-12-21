# Intent fold semantics

> **Authoritative.** What `foldIntents` does and why. Companion to [`ARCHITECTURE.md`](./ARCHITECTURE.md) §6 and [`handler-contract.md`](./handler-contract.md).

The daemon collects all unapplied intents (`seq > run_state.last_applied_seq`, `type LIKE 'intent.%'`) between dispatches and reduces them to a single decision via `foldIntents(intents, runStatus)`. The fold is a deterministic pure function: same inputs → same decision, no I/O, no clock dependence. The executor wires the decision into the next dispatch.

The fold has three jobs:

1. **Decide what happens this turn.** `cancel`, `proceed { shouldPause | shouldPauseAfterDispatch | dispatch }`, etc.
2. **Audit dropped intents** so an operator can debug "why didn't my pause take effect?". Every dropped intent ships out as an `intent.dropped` observability event.
3. **Advance `last_applied_seq`** past every intent in the batch so dropped + applied intents alike don't refire next turn.

### The run-start turn

The first turn of a freshly-claimed run emits `fact.run_started` before any handler dispatches. It folds the pre-claim intents (those queued while the run was `queued`) and applies their effects two ways:

- **`routingDelta` is committed.** Cap raises queued before the claim (`budget_adjusted` → `budget_override.*`, `priority`, `max_retries_override.*`, …) are merged into the run-start routing patch, so they land in `run_state.routing` instead of being dropped. The graph goal (`graph.goal`) wins where the keys collide.
- **A pre-claim steer is threaded through routing.** The fold populates `decision.steering` from `intent.steering_requested` as normal, and the executor stashes that text into `run_state.routing.internal.pending_steer` on the run-start routing patch. Every pre-claim intent — the steer included, plus the synthetic `intent.run_enqueued` marker and any co-arriving `budget_adjusted` — advances `last_applied_seq`, so the supervisor never mistakes one for a fresh operator intent mid-handler and never re-folds it. (`last_applied_seq` is a single watermark, so the steer's seq cannot be held back while a higher-seq non-steer intent advances — advancing past the later intent would bury the steer below the watermark.) On each subsequent dispatch the executor surfaces the pending steer as `ctx.steering` (merged with any steer the fold consumed from the intent log), and the llm handler bridge injects it at the head of the first user turn. The transition planner clears `internal.pending_steer` once an llm step consumes it (completes with a success outcome); a `tool`/`human` first node ignores `ctx.steering` and leaves the key in place, so the steer carries forward to the first llm step. This mirrors the `internal.operator_notes` gate-note path. A `parallel` first node delivers the pending steer to every branch handler before the planner's per-branch clear fires, so no branch dispatches blind. A steer that folds *mid-run* while the frontier reaches a parallel node reaches every branch the same way: when the frontier is already seeded the executor threads that turn's `decision.steering` into each branch's `ctx.steering` directly; when the steer folds on the seed superstep (its seq consumed by `takeFold` before any branch dispatches) `runFanout` stashes the text into `internal.pending_steer` on the `fact.fanout_started` commit, exactly as run-start does, so the next superstep's branch dispatch surfaces it rather than dropping it. When a pre-claim pause co-arrives with the steer the fold returns R3 (`shouldPauseAfterDispatch`); because run-start advances past both intents, the executor stashes an `internal.pause_after_dispatch` marker on the run-start routing patch and the first running-turn dispatch consults it exactly as later turns consult `decision.shouldPauseAfterDispatch`. The transition planner both effects the pause (its R3 swap of the success continuation for `fact.run_paused`) and clears the marker (`buildRoutingPatch`) once the pause lands, so the run does not re-pause on resume. A `parallel` first node honours the same marker at its join barrier: the fan-out join is that path's success continuation, so when the marker is live `runFanout` emits `fact.run_paused` in place of `fact.fanout_joined` and clears the marker in the same commit — resume re-drains to the join and advances past it cleanly.

Mid-flight steers (issued while a handler is running) ride pi-agent-core's steering queue via the supervisor's `onSteer` instead; the `ctx.steering` path is the pre-dispatch delivery mechanism. A mid-flight steer **broadcasts to every in-flight LLM branch** of the run — under a `parallel` fan-out the steer reaches all concurrent branches, not just whichever one registered last (they are independent sub-pipelines, so the steer applies to the run). Delivery is recorded as `fact.steering_applied` (`disposition: delivered|buffered`, `targets`, `intentSeq`), so `fragua runs steer` and `runs events` can report whether the model actually saw the text rather than only that the intent was appended.

### The wake-consumption invariant

`wakePending` emits `fact.run_resumed` for a resume/human wake but leaves the wake intent **unapplied** — `last_applied_seq` stays put so the next dispatch's fold can process it (and any earlier unapplied intent queued before it, e.g. a `budget_adjusted` that must land in `routing.budget_override.*`). This delegates a durable obligation to the woken turn:

> **A wake intent is consumed by the turn it wakes, whatever that turn decides.**

The dispatch that runs after a wake MUST advance `last_applied_seq` past the wake intent's seq on its commit — whether it proceeds, pauses again, or re-pauses on the *same* reason with no node progress. If it does not, `wakePending` sees the still-unapplied resume on the next tick and re-wakes the run, producing a hot loop that never makes progress (the paused → resumed → paused cycle). The fold's `appliedSeqs` (including the resume seq) therefore ride every terminal/pause commit via `advanceAppliedTo`, and the fold's `routingDelta` (the cap raise) rides the same commit via the routing patch — so a re-pause still lands the override and still consumes the intent.

This holds on both dispatch paths. The linear path applies the fold on its post-handler commit (and on the pause / abort commits). The `parallel` fan-out path (`runFanout`) applies it on the **first** commit of the turn, including the park/terminal disposition commit (`commitParkOrTerminal`) that lands a re-pause — so a budget raise + resume on a run paused at a parallel step advances the watermark and lands `budget_override` even when the barrier budget check immediately re-trips. The barrier budget check also reads its overrides from the fold-applied routing view (durable routing ⊕ this turn's uncommitted `routingDelta`), so a *sufficient* raise lets the join proceed instead of re-pausing on the pre-fold cap.

---

## Per-intent table

Each intent has a *required state* (a precondition) and an *effect*. If the precondition fails the intent is dropped with a typed reason — never silently discarded.

| Intent | Required state | Effect | If precondition fails |
|---|---|---|---|
| `intent.run_enqueued` | n/a | none — already projected at enqueue | n/a (never reaches the fold) |
| `intent.cancel_requested` | non-terminal | terminal cancel; short-circuits the fold | n/a (terminal runs have no fold turn) |
| `intent.pause_requested` | `queued` / `running` | `shouldPause = true` (or defers, see R3) | `paused_human` / `paused` / `paused_auto` → drop `already_paused`; `quarantined` / terminal → drop `wrong_state` |
| `intent.steering_requested` | `queued` / `running` / `paused_human` / `paused` / `paused_auto` | concat `text` into `steering` (commit-order, `\n`-separated); empty-text steers on a valid state are silently consumed (advance `last_applied_seq`) with no effect — no `steering` output, no `intent.dropped` event | `quarantined` / terminal → drop `wrong_state` |
| `intent.human_input` | `queued` / `running` (post-wake) / `paused_human` / `paused` / `paused_auto` | set `humanInput` (last-wins on multiple) | `quarantined` / terminal → drop `wrong_state` |
| `intent.priority_adjusted` | fold: any (accepted unconditionally — the fold only runs while the executor dispatches a turn, so terminal runs never reach it; no explicit per-state filter) | merge `newPriority` into `routingDelta` (last-wins) | n/a |
| `intent.budget_adjusted` | fold: any (accepted unconditionally) | merge `routing.budget_override.<scope>.<metric> = newLimit` into `routingDelta`; the next turn-boundary budget check reads this before the graph/node attr | malformed payload (bad `scope`/`metric` or `newLimit ≤ 0`) → drop `wrong_state` |
| `intent.unquarantine` | `quarantined` | handled outside the fold by `wakeUnquarantine` (`packages/daemon/src/wake-pending.ts`); resolves `cancel` / `retry` / `treat_as_done` (see *Pending-intent driver* below) | no-op if it reaches the fold: the fold marks it applied in any status and never emits `intent.dropped` for it |
| `intent.resume` | `paused` / `paused_auto` / `paused_human` / `quarantined` | handled outside the fold by `wakePending`; emits `fact.run_resumed` and re-queues the run — no-op if it reaches the fold | terminal → no fold turn |
| `intent.max_retries_adjusted` | fold: any (accepted unconditionally) | merge `routing.max_retries_override.<nodeId> = newLimit` into `routingDelta`; the next retry-policy check reads this before the node attr | malformed payload (bad `nodeId` or `newLimit ≤ 0`) → drop `wrong_state` |
| `intent.goal_gate_adjusted` | fold: any (accepted unconditionally) | merge `routing.max_goal_gate_retries_override = newLimit` into `routingDelta` | malformed payload (`newLimit ≤ 0`) → drop `wrong_state` |
| `intent.max_loops_adjusted` | fold: any (accepted unconditionally) | merge `routing.max_loops_override = newLimit` into `routingDelta` | malformed payload (`newLimit ≤ 0`) → drop `wrong_state` |
| `intent.accept_run` / `intent.discard_run` | terminal + `inbox_status='pending'` | handled outside the fold by `processOperatorActions` sweep — no-op if it reaches the fold | n/a |
| `intent.checkout_release` | terminal checkout run | committed by the CLI together with `fact.checkout_released` in one transaction (see ARCHITECTURE.md §3); the fold has no case for it, so it is marked applied with no effect if it reaches the fold | n/a |

---

## Combination precedence

| Rule | When it fires | Outcome |
|---|---|---|
| **R1** | any `intent.cancel_requested` in the batch | terminal cancel; every other intent in the batch (and any later cancels) → `dropped` with `superseded_by_cancel` (or `later_input_won` for the later cancels) |
| **R2** | multiple cancels | first-seq cancel wins for the recorded `reason`; the others drop with `later_input_won` |
| **R3** | pause + (steer OR human) on a dispatching run | **specific wins, pause defers.** Steer and/or human apply to this turn's handler dispatch; on success the executor commits `fact.run_paused{reason:"operator"}` instead of selecting the next edge. The pause IS effected (just on a different boundary), so it does NOT appear in `dropped` |
| **R4** | pause-only (no specific intent) on a dispatching run | `shouldPause` this turn — executor commits `fact.run_paused{reason:"operator"}` immediately, skips dispatch |
| **R5** | N steers (every steer is kept; identical texts are not deduplicated) | concat in seq-ascending order with `\n` separators; empty-text steers are a benign no-op (applied, not dropped) |
| **R6** | multiple `human_input` | last-seq's `input` wins; earlier inputs drop with `later_input_won` |
| **R7** | multiple `priority_adjusted` | last-seq's `newPriority` wins; earlier drop with `later_input_won` |

`shouldPause` and `shouldPauseAfterDispatch` are mutually exclusive — at most one is true on any decision.

---

## `intent.dropped` observability event

When the fold decides not to effect an intent (other than R3's *deferred-but-applied* case), it emits an audit trail entry:

```ts
{
  type: "intent.dropped",
  payload: {
    originalSeq: number,
    originalType: string,
    reason: "wrong_state" | "superseded_by_cancel" | "later_input_won" | "already_paused",
  }
}
```

The executor batches these via `appendObservabilityEvents` so they ride alongside facts in the same `seq` space. Consumers tailing `/runs/:id/events` see them interleaved in causal order.

---

## Pending-intent driver

The fold runs only while the executor is dispatching a queued / running run. State-changing intents on `paused_human` and `quarantined` runs (cancel, unquarantine, human_input) reach the daemon via `wakePending` (`packages/daemon/src/wake-pending.ts`), called at the top of every executor loop tick.

`wakePending` runs three sweeps in order:

1. **cancel** — any `paused_human` / `quarantined` run with an unapplied `intent.cancel_requested` → `fact.run_terminated{status:"aborted"}`. First, so cancel always wins (matches fold rule R1).
2. **human** — any `paused_human` run with an unapplied `intent.human_input` → `fact.run_resumed`. Intent stays unapplied so the next dispatch's fold consumes it as `decision.humanInput`.
3. **unquarantine** — quarantined runs with `intent.unquarantine`:
   - `cancel` → `fact.run_terminated{status:"aborted"}`
   - `retry` → `fact.run_resumed` (handler re-dispatches at the same iteration; provider dedups on the stable `idempotencyKey`)
   - `treat_as_done` → synthesise `fact.side_effect_done` for each orphan + `fact.run_resumed`. The synthetic dones match the orphans by `idempotencyKey`, so subsequent startup sweeps no longer flag them. This is the operator's safe escape hatch for providers without idempotency support.

Tests live at `packages/daemon/test/wake-pending.test.ts`.

---

## Property test

`P27` (in `packages/daemon/test/matrix.property.test.ts`) generates random batches of intents under all run statuses and asserts the rules R1–R7 plus per-intent preconditions. 200 random runs per CI execution.
