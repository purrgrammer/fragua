# fragua — Architecture

> **Authoritative.** The design the codebase implements. Companion to [`SPEC.md`](./SPEC.md) (goals), [`handler-contract.md`](./handler-contract.md) (writing handlers), and [`execution-model.md`](./execution-model.md) (filesystem layout for workflow authors).
>
> SQLite-backed event store with projection-in-transaction, intent/fact split, hard-abort semantics, content-addressed blob storage. No filesystem coordination surface.

---

## 0. Context and decisions

### What we're committing to
- **Single coordination surface: one SQLite database.** All state, events, queue, locks, and artifact metadata. The harness supervises a daemon subprocess + in-process HTTP server against `~/.fragua/fragua.db` by default; both halves read and write. WAL mode handles multi-process access. Artifact *content* lives on the filesystem under `blobsDir`, keyed by sha256 — keeping raw bytes out of the WAL. The CI primitives (`fragua daemon --db <path>` + `fragua serve --db <path>`) hit the same store contract against an explicit DB path.
- **Event sourcing with projection-in-transaction.** Events are the immutable log of truth. A materialized projection (`run_state`) is updated inside the same transaction as the event append. Reads of current state are one row; event fold is only used for migration/debug.
- **Intent/fact split.** Web writes intents (always-appendable, no OCC). Daemon writes facts (OCC-checked against `run_state.version`). 90% of retry pressure disappears.
- **Hard abort for all interrupts.** Pause, cancel, and steer all trip a single `AbortSignal`. Handlers unwind, emit `fact.node_aborted` with partial metrics, executor re-enters (or halts) based on new state. A steer is the one exception to the trip: it rides pi-agent-core's steering queue instead and **broadcasts to every in-flight LLM branch** of the run (fan-out branches are independent sub-pipelines, so the steer applies to the run, not to whichever branch registered last); delivery is recorded as `fact.steering_applied`.
- **Durable HITL via unwind-and-rehydrate.** `kind=human` nodes return `yield_human`, the executor emits `fact.run_paused{reason:"human"}`, the process is free. Human input (`intent.human_input`) wakes the daemon; it rehydrates from the projection and resumes at the route-matched edge.
- **Content-addressed blobs on disk.** Tool outputs never inline in event payloads or the WAL. Handlers write raw content to `<blobsDir>/<first2>/<sha256>`; a metadata row in `blobs` points at it. Events carry a ref + bounded preview. File-then-row commit ordering: a crash can leave orphan files (GC sweeps), never dangling rows. The same CAS backs **spilled run inputs**: when a `routing.inputs` string value exceeds `PER_VALUE_SPILL_BYTES` (1 KiB) or the total routing JSON exceeds `ROUTING_SPILL_MARGIN_BYTES` (3 KiB), the value is written to the blob CAS and replaced in the genesis event with a `{ "$fragua_blob": "<sha256>", "bytes": N }` reference object. `materializeRouting` resolves these refs on read (executor substitution, auto-titler). `gcBlobs` treats every sha found in any `run_state.routing` column, any `outputs` row that is itself a spilled-struct ref, and the spilled-struct ref of every `fact.node_completed` in the log (`events.outputs_blob_sha`, schema v10) as a GC root (alongside artifact-referenced blobs). The event root is what keeps a re-completed node's earlier output blob alive: the outputs index is last-write-wins per `(node, iteration)`, but the log still names the older blob and export ships it; the roots are resolved inside the orphan `DELETE` statement, so a blob spilled while the sweep runs is already protected by the snapshot the delete reads under. Both GC passes unlink files under the same write lock as their row + root check (the file-side pass re-checks its listed candidates inside that transaction), and every blob writer (`enqueueRun`, the `appendFact` output spill, `putArtifact`, bundle import) re-puts its file after its row commits — so a writer in another process whose pre-transaction `put()` deduped onto an orphan file GC was reaping still ends with both row and content. The file-side pass skips files younger than a short grace window, since every writer lands the file before its row. Bundle export/import support is pending (proposal §8, item B5).
- **Orphan-side-effect quarantine.** External tools use provider idempotency keys; on crash-replay, orphaned `SIDE_EFFECT_INTENT` without matching `DONE` quarantines the run for operator review. No blind retry.
- **No IPC.** Daemon↔web coordination is SQLite polling (50ms daemon supervisor, 100ms SSE). No unix socket. No stale `.sock` cleanup. No `EADDRINUSE`.
- **Singleton daemon via `daemon_lock` row with heartbeat.** Zombie detection on reclaim + startup sweep of mid-flight runs. The heartbeat is also the holder's own liveness check: an `UPDATE` that touches no row means the lock was evicted or taken over, and the daemon shuts down (`daemon.stopped{reason:"lock_lost"}`) rather than keep executing beside the replacement. The harness reaper never evicts its own live child (a host that slept past the TTL wakes with every heartbeat stale); instead, on readiness and on every reaper tick it re-asserts the heartbeat for that child's pid and stamps its own pid into `daemon_lock.harness_pid`, so a child whose own tick is starved (long GC, blocked loop) does not read as stale. The re-assert is an `UPDATE … WHERE pid = <child>` — it never inserts, so a child that lost its lock still sees the loss and shuts down. A harness refuses to start beside a live holder on the same host, and `fragua daemon stop` refuses to signal a child whose `harness_pid` is alive (the harness would just respawn it). `fragua doctor` reports liveness from the processes and the rows together: it probes each pid it reports with `kill(pid, 0)` (same host only — a foreign-hostname row is taken at its word) and distinguishes alive/fresh, alive/stale, dead-with-row, and no-row-but-a-live-`daemon.started`-pid; it never writes. Where to reach the HTTP server lives in a separate `server_endpoint` row (written by whoever binds the listener — the harness's in-process server or a standalone `fragua serve`), so CLIs discover the running URL by opening the DB read-only — one `open()` + one `SELECT` per invocation, no JSON rendezvous file.
- **Web UI works daemon-down.** Reads hit SQLite directly; intents queue; SSE continues polling. No daemon required for observability or control-plane writes.

### Invariants (the contract)

| # | Invariant | Enforced by |
|---|---|---|
| **I1** | Every write is one SQLite transaction; events + projection updated together | Store module API; AST lint (`packages/store/test/lint.test.ts`): no `await` / `JSON.stringify` / `JSON.parse` / `fetch` / TypeBox `Value.Check` inside a `writeTxn`/`db.transaction()` callback (including each of the startup sweep's per-run `BEGIN IMMEDIATE` transactions), a `SAVEPOINT`-wrapped closure (the startup sweep's `sweepRun`), or any helper reachable from one to full transitive depth — same-file OR imported from a `*-queries.ts` module, followed across the import graph, plus `StoreCtx` method calls (`ctx.validatePayload` flagged outright; `ctx.<m>` / `ctx.store.<m>` / `ctx.blobs.<m>` / `ctx.metrics.<m>` followed into their implementing class methods); callees resolve through the shared `normalizeCallee` (literal-key element access `JSON["stringify"]`, global receivers `globalThis.JSON.stringify`, local aliases / destructurings `const { stringify } = JSON`, `.call` / `.apply`), and any other computed member access on `JSON` / `Value` / the global object / `ctx` in a txn scope is flagged |
| **I2** | No handler state outside the projection | HandlerContext API; pure-function handler signature |
| **I3** | Intents always-appendable (except on an imported run, which is inert — I14); facts OCC-checked | Two distinct store methods (`appendIntent`, `appendFact`); `appendIntent` / `appendIntentWithFact` throw `ImportedRunError` inside the txn when `imported_runs` holds the run |
| **I4** | Handlers receive `AbortSignal`; respecting it is contract | HandlerContext carries signal; pre-wired LLM/HTTP clients auto-propagate |
| **I5** | External side effects carry a provider idempotency key; orphan `INTENT` quarantines the run on crash-replay | `SideEffectEnvelope.idempotencyKey`; startup sweep emits `fact.run_quarantined` |
| **I6** | `run_state.routing` ≤ 8KB; payload lives in messages/artifacts; every dispatch-driving read/write routes through the typed `@fragua/core` routing.ts accessors | `CHECK (length(routing) < 8192)` column constraint; AST routing-index lint (`packages/daemon/test/routing-index-discipline.test.ts`) flags element access / destructuring on any routing-named or `RoutingDict`-typed binding outside the accessor module |
| **I7** | Event payloads ≤ 4KB | `store.ts::validatePayload` (binding 4 KiB-**byte** guard via `utf8ByteLength` = `Buffer.byteLength(s, "utf8")`); the `CHECK (length(payload) < 4096)` column constraint is a coarse code-point backstop only |
| **I8** | Raw tool output addressed by sha256 on the filesystem under `blobsDir`; `blobs` row holds metadata only; artifacts are named refs scoped by `(run, node, iteration, key)`; replay-safe by default — same-content rewrite is a no-op, different-content rewrite at the same scope throws `ArtifactCollisionError` unless the caller passes `{ replace: true }` | Store API writes file→row in that order so orphans are always files, never dangling rows; `putArtifact` checks existing ref and either matches sha (no-op), throws collision, or overwrites with explicit replace |
| **I9** | LLM-visible preview (`messages`) is distinct from system-recorded raw (`artifacts`); individual messages < 1,048,576 characters | Handler API exposes `messages.append()` and `artifacts.put()` separately; `CHECK (length(content) < 1048576)` + pre-check throws `MessageTooLargeError` |
| **I10** | Seq assignment is O(1) via per-run counter on `run_state.next_seq`; never scanned | Store module; `UPDATE run_state SET next_seq = next_seq + 1 RETURNING ...` inside append txn |
| **I11** | A `parallel` region is single-entry/single-exit: `wait_all` is its only join, pause is run-global (one shared `AbortSignal`), the per-branch active set is a log-derived **diagnostic** (the scalar `run_state.status` stays sole lifecycle authority), and branches commit through the one daemon writer (commit unit = branch-step, not a synchronised superstep) | Validator E036–E045; `runFanout` single-writer commit lane (§6.2); the fan-out property suite (P28–P32) |
| **I13** | At most one fiber writes to a run per claim epoch | `run_state.claim_epoch` bumped by `claimNextRun` / the startup sweep / any `fact.run_requeued_after_crash` append; every claim-holder write — `appendFact`, `appendMessage`, `putArtifact`, `appendObservabilityEvents` — checks its `claimEpoch` inside the write txn and throws `ClaimLostError` before writing; `runOne` binds its epoch to all four (`claim-bound-store.ts`), §1.6 |
| **I15** | A handler's spend is committed exactly once on every exit, and no run stays `running` without a live claimer | `spendFactsFor` (`result-to-facts.ts`) turns a discarded batch into spend-bearing `fact.node_aborted`; the `occ_exhausted` halt (`planOccExhausted`), the crash halt (`planCrashHalt`), the fan-out disposition split, the bail settlement and the un-replannable commit all lead with it; `commitCrashHalt` releases the claim in a `finally`; `claimNextRun({ claimerPid })` requires `daemon_lock.pid = claimerPid` (`packages/daemon/test/executor.settlement.test.ts`, `executor.lock-gated-claim.test.ts`), §6.2 |

---

## 1. Adversarial review — findings and resolutions

### 1.1 Orphan `SIDE_EFFECT_INTENT` after crash
**Attack.** Daemon crashes after `fact.side_effect_intent` is committed but before `fact.side_effect_done`. The external API call actually happened (credit charged, PR merged). On replay, absence of `DONE` is not proof of non-execution — blindly re-running doubles the effect.

**Resolution.**
1. **Provider-level idempotency keys.** External tool envelope carries `idempotencyKey = sha256(runId + nodeId + iteration + argsHash + attempt)`. Handler passes this as `Idempotency-Key` header (or provider-equivalent). Provider dedupes server-side; jointly we achieve at-most-once.
2. **Pre-commit recorder.** `fact.side_effect_intent` is committed in its own short SQLite transaction *before* the handler invokes `fn(idempotencyKey)`. The recorder (`packages/daemon/src/recorder.ts` — `CommittingRecorder`) advances `run_state.version` synchronously on each commit; the executor's terminal `node_completed` / `node_aborted` append uses the recorder's evolved version. This makes the intent durable even if a hard crash (SIGKILL / OOM / panic) destroys the process before `fn` returns — an in-memory buffer would be lost; a committed row is not. `fact.side_effect_done` / `fact.side_effect_failed` are committed the same way, on completion.
3. **Startup quarantine.** On daemon start, scan for `fact.side_effect_intent` events without a matching `fact.side_effect_done`/`fact.side_effect_failed` (joined by `idempotencyKey`). The scan is one anti-join (`LEFT JOIN … WHERE d.seq IS NULL`) whose probe side is the partial `idx_events_side_effect_key` index, so each intent costs one index lookup; it is restricted to runs that are neither settled nor imported, the only ones the sweep can act on. Any run with such an orphan enters `quarantined` status. Run does not resume until a human writes `intent.unquarantine { resolution: "treat_as_done" | "retry" | "cancel", note }`.
4. **Retry uses the same key.** If operator chooses `retry`, the handler re-executes with the same `idempotencyKey`. If the provider already processed the prior attempt, it returns the cached response. Safe under operator error.
5. **Tools without provider dedup** get a warning label at registration; operator is the only safety net. Documented as handler-author responsibility.

### 1.2 Artifact key collision under loops
**Attack.** Node `A` runs in iteration 1 of a graph cycle, calls `artifacts.put("result", ...)`. On iteration 2, same node, same user key → `UNIQUE` constraint violation.

**Resolution.** `artifacts` PK becomes `(run_id, node_id, iteration, key)` explicitly — no string encoding. The handler API auto-scopes: `put`/`get` use the implicit current `(nodeId, iteration)`, while `getFrom` takes an explicit `{ nodeId, iteration, key }` for cross-scope reads (see `packages/core/src/handler/types.ts`). `iteration` is the per-node retry counter, bumped each time a backward edge re-enters a node after a non-success outcome (0 on first entry). Downstream nodes receive `ArtifactRef { runId, nodeId, iteration, key }` through routing, never raw strings.

### 1.3 Unix socket IPC is net-negative
**Attack.** `.sock` cleanup, `EADDRINUSE`, permission errors, reconnect bookkeeping — hundreds of lines for something SQLite already does in <0.1ms per query.

**Resolution.** `packages/ipc` is deleted from the plan.
- **Daemon supervisor fiber** ticks every 50ms, inside one short transaction:
  - `heartbeat()` — UPDATE `daemon_lock.heartbeat_at` (the supervising harness re-asserts the same row for its live child on each reaper tick)
  - `detectNewIntents()` — for every registered abort controller, check if there are unapplied intents; trip abort if yes
  - `detectStuckNodes()` — watchdog for handlers that exceeded `maxMs + LEAK_GRACE_MS`. Skipped for nodes whose `HandlerSpec.maxMs` is `undefined` (llm opt-out via `max_ms=0`).
- **Web SSE streams** poll `events WHERE seq > ?` every 100ms per subscribed run. At 10 concurrent subscribers, ≈100 qps of indexed reads; <1ms each.
- **No `.sock` file.** Nothing to clean up on crash. Nothing to reconcile on restart.

### 1.4 Crash-recovery limbo
**Attack.** Daemon hard-crashes while runs were `running`. On restart, those rows still say `running`; the executor only claims `queued`; runs sit dead until watchdog fires a minute later.

**Resolution.** The **startup sweep** runs before the executor loop. Read-only scans gather the work and pre-serialize payloads outside any write; then each affected run is healed in its **own `BEGIN IMMEDIATE` transaction** (`ctx.writeTxn`). Taking the write lock before the run's row is read means a concurrent writer (a CLI intent, the harness) makes the heal wait out `busy_timeout` rather than fail a deferred read→write upgrade with `SQLITE_BUSY` and leave the run `running`. A heal that still reports BUSY is retried up to `SWEEP_BUSY_ATTEMPTS`; a non-BUSY throw (a corrupt or missing `run_state` row) or a spent budget rolls back that run alone (recorded as a `daemon.sweep_run_failed` observability event) and can neither abort the sweep of any other run nor crash-loop the daemon at boot. The quarantine arm credits the open dispatch span to `metrics.activeMs` through the same helper the `fact.run_quarantined` fold uses (`dispatchIntervalActiveMsDelta`), so the swept projection equals a replay. It requeues crash-interrupted `running` rows (resetting `ready_at`, bumping `version`, appending `fact.run_requeued_after_crash`) while **preserving `current_node`** so each resumes on the in-flight node rather than re-emitting `fact.run_started` and re-running from the start node; it quarantines orphan side-effects (§1.1); and it leaves `paused`, `paused_human`, and `quarantined` rows untouched. `SweepResult.quarantined` (and `daemon.sweep_completed.quarantined`) counts only runs whose `fact.run_quarantined` landed in that sweep, so a settled run carrying an old orphan is never re-reported. Rerun-from-start was never the intended recovery semantics — partial-side-effect safety lives in the orphan quarantine, not in re-execution. See `packages/store/src/sweep.ts`.

Combined with the watchdog (1.10) and zombie detection (1.6), recovery is immediate rather than minute-delayed.

### 1.5 `MAX(seq)` write-path contention
**Attack.** `INSERT ... SELECT COALESCE(MAX(seq), 0) + 1 FROM events WHERE run_id=?` adds a B-tree seek inside every write txn. Under load, the extra latency amplifies `SQLITE_BUSY` across both processes.

**Resolution.** A per-run `next_seq` counter on `run_state` is bumped atomically inside each append (the bumped value seeds the event's `seq`) — no scan — and combined with `BEGIN IMMEDIATE`, concurrent appends serialize cleanly without index pressure. I10 captures this.

### 1.6 Zombie daemon after lock reclaim
Daemon lock has TTL; on takeover another daemon TTL-reclaims it and re-dispatches the run. The reclaimed (zombie) daemon does **not** re-read `daemon_lock` inside a run's turn loop — there is no loop-internal lock check for a run it already holds; it is stopped at its *next* fact commit. It cannot pick up *new* work, though: the daemon passes its pid to every claim, and `claimNextRun({ claimerPid })` lands only while `daemon_lock` is held by that pid, so an evicted daemon claims nothing even before its heartbeat notices the eviction (the executor also re-checks its shutdown signal right before each claim). Until then the zombie keeps running its current node and may keep burning provider tokens, an accepted trade. That commit is fenced by the **claim epoch** (`run_state.claim_epoch`). `claimNextRun` bumps the epoch and returns it. The startup sweep's requeue and quarantine bump it, and so does any `appendFact` batch carrying `fact.run_requeued_after_crash`. `runOne` wraps the store once (`packages/daemon/src/claim-bound-store.ts`), so every write the fiber makes carries the epoch it was claimed under. The epoch-checked writes are: `appendFact` (linear turn, fan-out lane, side-effect recorder, terminal snapshot), `appendMessage` (handler transcript via `ctx.messages`), `putArtifact` (`ctx.artifacts`, including the oversized-message spill), and `appendObservabilityEvents` (telemetry flushes, OCC warnings, snapshot captures). Each compares its `claimEpoch` with `run_state.claim_epoch` inside its write transaction and rejects a stale one with `ClaimLostError` (a `ConcurrencyError` subclass) before any row lands — a fenced `putArtifact` may leave an unreferenced blob file, which blob GC reclaims. The commit primitives classify that as `claim_lost`, so the fiber exits **without halting**: the run belongs to the fiber holding the current epoch, which drives it to completion. A version-only fence could not do this: the zombie re-reads `run_state` every turn, so its next `fact.dispatch_started` would carry a fresh version and run the node's handler a second time. Within a single claim, status is still the only fence against a bailed fan-out branch that outlives its drain grace. The fence is uniform across *every* fact-choosing commit path: the linear pre-dispatch pauses/halts (engine-incompatible, unparseable, worktree, `max_loops`, leak, abort-loop) and the fan-out dispositions all commit through the single `commitParkOrTerminal`, so a lost OCC race re-drives the turn or escalates to `occ_exhausted` instead of silently dropping the fact. If even the `occ_exhausted` halt cannot land, the fiber gives its claim back (`releaseClaim`, §6), so the run never stays `running` with no executor until the next daemon-restart sweep.

### 1.7 Heartbeat outlives stuck executor
Consolidated into the supervisor fiber (1.3). Heartbeat, intent detection, and stuck-node detection share one 50ms tick. If the executor fiber wedges in a tight sync loop, the event loop is blocked — supervisor also stops, lock stales, another daemon reclaims. Belt and suspenders via handler-level `AbortSignal.timeout()` (§5).

### 1.8 LLM provider ignores `AbortSignal`
Unchanged. `Promise.race` with hard timeout bounds damage; leaked handlers emit `fact.handler_timeout_leaked` for accounting honesty.

### 1.9 Mid-flight abort replay
Covered by provider idempotency keys (1.1) and per-node iteration scoping (1.2). Handlers with `side_effect: "none" | "idempotent"` can replay freely; `external` handlers rely on the provider key.

### 1.10 LLM provider transport error mid-stream
**Attack.** The LLM provider returns 402 (insufficient balance), 429 (rate limit), 5xx, or the network drops mid-stream. pi-ai surfaces this as `AssistantMessageEvent { type: "error" }`; without intervention the llm handler converts it into `outcome.status = "fail"`, indistinguishable from a deliberate `abort` tool call. The run halts and all completed work in the transcript is abandoned even though it survives in the `messages` table.

**Resolution.**
1. **HTTP-status capture.** `PiLlmBackend` registers `StreamOptions.onResponse` to record the last `ProviderResponse.status` per LLM call. On stream `error`, the captured status (or `null` for pre-response network failures) is paired with the provider's `errorMessage` and bubbled out as a new outcome shape.
2. **Handler-result kind `pause_provider`.** The handler-bridge translates the provider-error outcome to `HandlerResult.kind = "pause_provider"` carrying `{ httpStatus, provider, errorMessage }`. The executor commits `fact.run_paused` with `reason: "payment_required"` for 402 (top-up off-ledger) or `reason: "provider_error"` otherwise, and transitions the run to `paused`.
3. **Generic resume intent.** Operator writes `intent.resume`. The daemon wakes the run back to `queued` and re-dispatches the same `(nodeId, iteration)` with the rehydrated transcript loaded as `priorMessages`. Worktree, branch, and message ordering all survive — same path as `paused_human` rehydration.
4. **Manual + auto classes.** 408 / 429 / 5xx / 529 / network errors emit `fact.run_paused{reason:"provider_retry"}` (with `attempt`, `resumeAt`) and project to `paused_auto` for timer-driven wake. An Anthropic `overloaded_error` envelope is auto-retryable regardless of the captured HTTP status — a mid-stream overload returns 200, so the backend normalises it to the canonical 529 before classification. 400 / 401 / 402 / 403 / 404 / 413 / 422 stay manual (`paused{reason:"provider_error"}`, or `paused{reason:"payment_required"}` for 402); auto-retry against a busted account would burn money.

### 1.11 Remaining concerns
- **sha256 oracle for blobs** — deferred to optional encryption later; single-user local tool has DB read = full read anyway.
- **SSE push ordering** — not an issue in polling model. Consumers read `seq > lastSeen`, always consistent.
- **Intent-flood DOS** — retry-storm ceiling (abort-loop detector emits `fact.run_paused{reason:"abort_loop"}` after K=5 consecutive aborts without progress; operator-resumable per Stage 3 of recoverable-budget-pause.md). HTTP rate-limit at web layer.
- **WAL bloat from large artifacts** — `blobs` holds metadata only; content lives on the filesystem so multi-MiB writes never frame into the WAL. Live SSE readers can't pin large blob bytes in the WAL as a result. See §2.
- **Contract drift across long pauses** — `contract_version` pinned per run (`EVENT_CONTRACT_VERSION` at enqueue), the run-resume gate. It is a SEPARATE axis from the DB-migration counter `schema_version`: it bumps only on real `FactEvent`/`IntentEvent`/reducer changes, so projection-only migrations never trip the gate. The daemon resumes any pin in `[MIN_COMPATIBLE_CONTRACT_VERSION, EVENT_CONTRACT_VERSION]` and **pauses** (recoverable) an out-of-range pin with `fact.run_paused { reason: "engine_incompatible", pinnedVersion, supportedMin, supportedMax }`. The payload's window distinguishes the arms: `pinnedVersion > supportedMax` (too new — a downgraded daemon, or a newer-producer import) heals once a capable daemon runs; `pinnedVersion < supportedMin` (too old) needs an operator rebuild-from-source or cancel. Both project to `paused` (operator-resumable) — capability-gated auto-wake for the too-new arm is deferred. **Backward-compat invariant:** a daemon at contract version `V` folds-correctly every stream pinned in `[MIN_COMPATIBLE, V]`; only the *downgrade* direction parks (an older daemon meeting a newer pin) — a current daemon never parks on an older run, and may not delete reducer paths for any contract version ≥ `MIN_COMPATIBLE` until the floor ratchets past it. `MIN_COMPATIBLE_CONTRACT_VERSION` ratchets only by deliberate act (it strands every run below it). Parallel fan-out drove the first real bump: `EVENT_CONTRACT_VERSION = 2` (new `fact.fanout_started` / `fact.fanout_joined` + the active-set reducer fold), `MIN_COMPATIBLE_CONTRACT_VERSION = 1` — so the gate is now live but backward-compatible: a v2 daemon folds every pin in `[1, 2]` (pre-fan-out runs replay unchanged), and only a v1 daemon meeting a v2 pin parks (too-new). The v4 fact-taxonomy collapse (fact-taxonomy.md §3.1–3.2 — three terminal facts → one `fact.run_terminated { status }`, `fact.run_paused_human` → `fact.run_paused { reason: "human" }`) is an **emission-only** cut: new runs emit the v4 facts, but the retired `fact.run_{completed,halted,cancelled,paused_human}` types stay read-only, never-emitted members of `FactEvent` with their fold paths intact, so `MIN_COMPATIBLE_CONTRACT_VERSION` stays `1` and runs pinned `< 4` keep folding. `EVENT_CONTRACT_VERSION = 5` added `fact.steering_applied` (a steer's delivery receipt; observability-only, folds to `next` unchanged). `EVENT_CONTRACT_VERSION = 6` made `fact.run_requeued_after_crash` PRESERVE `currentNode` (it used to null it) so the pure fold agrees with the crash-recovery sweep — which always left `current_node` untouched — and added an optional `title` to the genesis `intent.run_enqueued` payload that `genesisToInitialState` seeds onto `run_state.title` (the operator run title, folded into the log rather than written out-of-band after enqueue). Both kept `MIN_COMPATIBLE_CONTRACT_VERSION` at `1`. `EVENT_CONTRACT_VERSION = 7` added the optional genesis `baseHeadSha` (a `fragua run --dirty` run's marker: the operator HEAD its synthetic base was captured over, seeded onto `run_state.base_head_sha`) and the optional `landedUnstaged` on `intent.accept_run` / `fact.run_accepted`; a v6 daemon would drop the marker and land a dirty-base run through the commit-base accept. It too kept `MIN_COMPATIBLE_CONTRACT_VERSION` at `1` — pre-v7 genesis carries no `baseHeadSha`, so those runs seed it null and fold unchanged. The floor ratchets — stranding runs below it — only when a historical format becomes genuinely un-foldable, never as an emission cleanup (bumping it in lockstep with `EVENT_CONTRACT_VERSION` bricks every in-flight run pinned lower). Two discipline tests guard it: a contract-surface hash snapshot (`packages/store/test/contract-version.test.ts`) and the `reducers.ts` touch-gate (`scripts/check-contract-bump.sh`) — both force a conscious bump-or-resnapshot. **Bump iff** a daemon at the prior contract version, folding a stream with the change, would produce a different/erroneous `run_state`: new/removed fact or intent type → yes; new field a fold path reads → yes; new pause/halt reason → yes; reducer behaviour change → yes; new observability event or projection column → no (off the fold path). Separately, the DB-migration `schema_version`: `migrate()` creates the baseline on a fresh DB and walks an existing DB forward through `SCHEMA_MIGRATIONS` (keyed by target version) up to CURRENT. The *automatic* open paths still refuse a store newer than the binary (`checkVersion`) — nothing downgrades by surprise. Each step is `{ up, down? }`: a schema downgrade is a first-class but **explicit operator action** via `fragua db migrate --to <lower>`, which walks the `down` inverses (descending), backs up first, and refuses to cross an irreversible step or to race a live daemon. It is run by the *newer* binary (the one that defines the `down` steps), after which the older binary opens the store cleanly. This is the schema axis only — orthogonal to the `contract_version` resume gate above. See `packages/store/src/pragmas.ts`, `packages/store/src/migrations.ts` (`migrateTo`/`planMigration`), and `docs/proposals/archive/reversible-migrations.md`.
- **Replay determinism under LLM non-determinism** — determinism is a property of the **folded event log, not of re-execution**. Reconstructing `run_state` is a pure fold over recorded `fact.*` (`deriveRunState`, `reducers.ts`), so a given log always reaches exactly one state; recorded turns rehydrate from the `messages` table as `priorMessages` (1.10) rather than re-running. Durability is **turn-grained**: a turn whose response was recorded before a crash is never re-issued, but the *un-recorded tail* — a call in flight when the process died — re-executes on resume and may return different bytes. So forward re-execution is not bit-identical; only the fold is. External-call safety across that boundary is the provider idempotency key (1.1); pure/idempotent handlers replay freely.

---

## 2. Schema

All tables are `STRICT`. The append-mostly per-run tables (`events`, `messages`, `artifacts`) and the global content-addressed `blobs` table additionally use `WITHOUT ROWID` for compact PK-clustered storage; the lifecycle and singleton tables (`schema_version`, `workflows`, `run_state`, `daemon_lock`, `daemon_events`) use the default rowid layout (`daemon_events` in particular relies on `INTEGER PRIMARY KEY AUTOINCREMENT`, which is incompatible with `WITHOUT ROWID`). (`blobs` is a global CAS keyed by `sha256` — no `run_id` FK, no cascade on run deletion; `artifacts` FKs into it and cascades; orphan blob files are reclaimed by `gcBlobs`.) Every table is narrow — the only "big" data (artifact content) lives on the filesystem under `blobsDir`, keyed by sha256. Per-run tables cascade on run deletion.

The authoritative DDL is `packages/store/src/schema.sql`; connection pragmas (WAL, `synchronous=NORMAL`, `busy_timeout=5000`, `foreign_keys=ON`, `temp_store=MEMORY`, 64 MB `cache_size`, 256 MB `mmap_size`, `wal_autocheckpoint=1000`, and the creation-only `page_size=8192`) live in `packages/store/src/pragmas.ts`. Every write transaction opens `BEGIN IMMEDIATE`, grabbing the write lock up front. Per-run tables cascade on run deletion. The table rundown — load-bearing columns and the invariant each enforces:

| Table | Purpose | Load-bearing columns / constraints |
|---|---|---|
| `schema_version` | DB-migration counter (singleton row). | `version`; the migration axis only — orthogonal to a run's `contract_version`. |
| `workflows` | Workflow catalog, keyed by source `sha`. | `ir` (parsed Graph serialised with `loc` stripped) + `ir_version` (the IR contract version, distinct from `schema_version` / `contract_version` / the sha), both NOT NULL — every workflow is parsed once at mint. |
| `run_state` | Projection + queue + seq counter (one row per run). | `version` (OCC token, I3); `status` CHECK over the nine `RunStatus` values (the `@fragua/types` predicates `isTerminal = {completed,cancelled,halted}` gate resume/accept, `isSettled = isTerminal ∪ {quarantined}` gates SSE-close + schedule overlap-skip); `current_node`; `contract_version` (the `EVENT_CONTRACT_VERSION` pin and run-resume gate, NOT the DB counter); `routing` with the 8 KB CHECK (I6); `next_seq` (per-run counter, I10); `last_applied_seq` (the intent-fold watermark: every intent with `seq` ≤ it has been folded, so the daemon's `getUnappliedIntents` scan starts after it; a wake intent is deliberately left above it until the woken turn commits — see `docs/intent-fold.md`); `priority` + `ready_at` (queue ordering, reset on every transition into `queued`); `enqueued_at` (immutable); `dispatch_started_at` (activeMs accounting); `claim_epoch` (schema v8 — dispatch-ownership fence, §1.6: bumped by the claim, the sweep's requeue/quarantine and any `fact.run_requeued_after_crash` append; bookkeeping like `version`, never folded); generated `total_cost_usd` / `billed_tokens` columns folded off `metrics`; project-identity `project_id` (stable UUIDv7 from `.fragua/config.yaml`, decoupled from `cwd`) + `project_name`, both NOT NULL; workflow-resolution metadata `workflow_name` (the resolved bare name, NULL when the caller passed a path), `workflow_scope` (CHECK over `global` / `local` / `path` / `ephemeral`) and `workflow_path` (the resolved `.yaml` path, diagnostic only — the daemon contract keys on `workflow_sha`); `node_started_at` (when the current node began, alongside `dispatch_started_at`); `title` (operator-supplied via the genesis `intent.run_enqueued`, or set by the auto-titler outside the fold); `cwd` (per-machine location binding: the resolved project root, NULL for runs without a filesystem context and for imports); `schedule_id` (informational lineage to `schedules.id`, no FK); `metrics` (JSON, the source of the generated `total_cost_usd` / `billed_tokens`); worktree-snapshot + inbox projection columns (`base_git_sha`/`base_git_ref`/`base_head_sha` — set only for a `--dirty` run: the operator HEAD its synthetic `base_git_sha` was captured over (`base_git_sha^`), seeded from genesis and immutable; its presence routes accept to the dirty-base land/`final_git_sha`/`final_head_ref`/`diff_base_sha` HEAD-relocation-honest diff base, `change_stat` < 1024 CHECK, `inbox_status` enum CHECK, `accepted_sha`). Indexes: the partial `idx_run_state_queue (priority DESC, ready_at ASC) WHERE status='queued'` is the queue in disguise (O(log N) claim); the partial `idx_run_state_inbox WHERE inbox_status='pending'`; plus status / workflow / updated / cwd / project_id indexes and the partial `idx_runs_by_schedule (schedule_id) WHERE schedule_id IS NOT NULL`. Checkout runs (schema v7): `in_checkout` (folded from the portable genesis `inCheckout`), `checkout_path` (the checkout key — a local binding like `cwd`, written by enqueue outside the payload, NULL on import), `checkout_released` (fold-written: a recorded `completed` snapshot, a never-started termination, or `fact.checkout_released`); the partial index `idx_run_state_checkout(checkout_path) WHERE checkout_path IS NOT NULL AND checkout_released = 0` serves `CHECKOUT_HELD_SQL`, which `getCheckoutHolder(key)` / `ReadPlane.checkoutHeld(key)` expose and which backs `checkout_busy`. The index is created by the v7 migration step (and on every bootstrap), not by `schema.sql`, which re-runs before the walk-forward steps. |
| `events` | Append-mostly per-run event log (`intent.*` / `fact.*`). | PK `(run_id, seq)`; `payload` 4 KB CHECK (I7); `writer` deliberately unconstrained so the provenance value space can evolve without a rebuild (convention: `daemon` for facts, `client` for intents). Generated VIRTUAL `outputs_blob_sha` (schema v10): the `$fragua_blob` sha of a `fact.node_completed`'s spilled `outputs`, NULL for every other row — a blob GC root. Indexes: `idx_events_type (type, run_id, seq)`, `idx_events_ts (ts, run_id, seq)` for cross-run time-ordered Home-feed scans (the global cursor is the `(ts, run_id, seq)` tuple — per-run `seq` carries no global order), and the partial `idx_events_outputs_blob (outputs_blob_sha) WHERE outputs_blob_sha IS NOT NULL` that the GC root scan walks. That index is created by the v10 migration step (and on every bootstrap), not by `schema.sql`, which re-runs before the walk-forward steps. Since schema v11, the partial `idx_events_side_effect_key (run_id, json_extract(payload,'$.idempotencyKey'), type) WHERE type IN (done, failed)` the orphan anti-join probes (the trailing `type` makes it covering, so the planner picks it over the clustered PK without ANALYZE stats). |
| `messages` | Append-mostly conversation transcript; never rewritten. | PK `(run_id, ordinal)`; `content` (pi-agent-core `AgentMessage` JSON, round-trips losslessly) with the 1 MiB CHECK (I9); generated `role` column so UI filters skip `json_extract` on hot paths, indexed by `idx_messages_role` (the judge-answer reader selects one role across the whole corpus and would otherwise full-scan); `pass` (goal-gate re-entry epoch — a gate retarget resets per-node retry counters, so a threadless node's resume hydration scopes to `(node_id, iteration, pass)` for a clean fresh-pass transcript); `content_hash` backs the opt-in replay dedup path (default OFF — transcripts carry per-call timestamps that legitimately differ across attempts). |
| `blobs` | Content-addressed metadata only; bytes live at `<blobsDir>/<first2>/<sha256>` on disk. | PK `sha256` + `size_bytes`. |
| `artifacts` | Per-`(run, node, iteration, key)` named refs into `blobs` (I8). | PK `(run_id, node_id, iteration, key)` (the loop-scoping fix, §1.2); `blob_sha` FK; `idx_artifacts_blob` for GC. |
| `daemon_lock` | Pure liveness — one daemon per store (singleton row). | `pid` + `hostname` + `started_at` + `heartbeat_at` (TTL reclaim, §1.6); `harness_pid` (nullable) names the supervising harness, stamped by its re-assert and cleared by every acquire/takeover. |
| `server_endpoint` | HTTP-server discovery rendezvous (singleton row). | `url`/`port`/`pid`/`hostname` (nullable; the host the pid lives on, so `doctor` only probes a local pid), written by whoever binds the listener (harness in-process server or standalone `fragua serve`), cleared on shutdown; separate from `daemon_lock` so "is the daemon alive" and "where is the server" stay distinct. |
| `daemon_events` | Daemon-level audit log (lifecycle, sweeps, reaper takeovers, GC, leak/provision). | `seq INTEGER PRIMARY KEY AUTOINCREMENT` (rowid layout, incompatible with `WITHOUT ROWID`); same 4 KB payload cap; optional `run_id` FK `ON DELETE SET NULL` (NULL for global entries). Disjoint from the per-run `seq` space so global entries never interleave into the reducer's projection. Indexes: `idx_daemon_events_ts (ts, seq)`, `idx_daemon_events_type (type, ts)`, and the partial `idx_daemon_events_run (run_id, seq) WHERE run_id IS NOT NULL`. |
| `imported_runs` | Local inert marker — one row per `fragua import`, never carried in a bundle. | PK `run_id`; its presence is the AUTHORITATIVE inert gate that holds the run permanently out of dispatch, concurrency capacity, and the crash sweep (dispatch keys on this marker, not on the also-null `cwd`), and makes the store refuse every intent on it (`ImportedRunError`). |
| `schedules` | Recurring-run primitive. | `(workflow_ref, cwd, interval_ms)` + `interval_text` (the operator's original interval string, e.g. `6h`), optional `title`, and the `next_fire_at` / `last_fire_at` cursors; the dispatcher fires rows where `next_fire_at <= now AND paused_at IS NULL` once per minute, then advances `next_fire_at` anchored to actual fire time. `workflow_ref` is a name/path string (NOT a sha) so resolution at fire time survives workflow edits; an unresolvable ref records `fact.schedule_invalid_workflow` and auto-pauses. `overlap_policy` enum CHECK; `last_run_id` / `run_state.schedule_id` are informational (no FK — schedule deletion is hard DELETE while runs persist). `idx_schedules_due WHERE paused_at IS NULL` + cwd / project_id indexes. |
| `provider_credentials` | Built-in pi-ai provider credentials plus the `typesafe` judge provider, one row per provider id. | PK `provider`; `payload` is the full `AuthCredential` JSON; `kind` denormalises `payload.type` for post-mortem SELECTs. No indexes (<20 rows; PK is the only access pattern). The agent's `SqliteAuthStorageBackend` rebuilds the in-memory blob on read and applies a returned `next` blob by full-replace. |
| `provider_config` | Custom-provider definitions, one row per provider id. | PK `provider`; `config` is the `ProviderConfigSchema` body (`baseUrl`/`headers`/`compat`/`models`/`modelOverrides`) minus `apiKey` (credentials always come from `provider_credentials`). Per-row TypeBox `Value.Check` validation in the agent layer skips one corrupt row without poisoning siblings; no SQL CHECK on `api`/`provider` shape since pi-ai's types are extensible. |
| `mcp_oauth` | Remote (HTTP) MCP server OAuth state — one row per MCP server URL. | PK `url`; `payload` is an opaque JSON blob (OAuth client registration + token set) round-tripped verbatim — the store never models its internal shape. Secret-bearing and excluded from run bundles exactly like `provider_credentials`. `json_valid` CHECK ensures the column is always well-formed JSON. No indexes (PK is the only access pattern). Written and read by `@fragua/workspace/src/mcp/oauth.ts` via the store-backed OAuth provider bridge. |
| `outputs` | Structured-step-outputs index, rebuildable from `fact.node_completed.payload.outputs`. | PK `(run_id, node_id, iteration)`; `INSERT OR REPLACE` gives last-write-wins for re-entrant nodes, so the index holds only the latest struct per `(node, iteration)` — the history (every pass's struct or spilled ref) stays in the `fact.node_completed` log, which is why `events.outputs_blob_sha` and not this table is what keeps an earlier pass's spilled blob rooted; `struct` JSON validated at write, bounded by the 4 KB cap. OFF the `run_state` fold — the reducer never reads it; it is a re-snapshot. `idx_outputs_run`. |

**Size targets:**
- `run_state` row: ~500 bytes; thousands of rows negligible.
- `events` row: ~300 bytes; partial indexes small.
- `messages` rows: < 1,048,576 characters per row (enforced; large values spill through `ctx.artifacts.put`).
- `blobs` row: ~100 bytes (metadata only). Content files up to 16 MiB apiece live under `blobsDir`.

### 2.1 `run_state.routing` — flat dotted bytes, typed read surface, fold-rebuildable

`routing` is a flat, dotted JSON dict carrying load-bearing per-run state: the typed run inputs under `inputs` (with `$fragua_blob` spill refs, §0), the fan-out frontier under `internal.active_nodes` (I11), operator budget overrides under `budget_override.<scope>.<metric>`, retry/pacing counters (`internal.retry_count.<nodeId>`, `internal.timeout_retries.<nodeId>`, `internal.provider_retry.attempt`), and the auto-wake timer `internal.auto_resume_at`. The on-disk serialization is unschematized — there is no per-key column schema. The 8 KB size CHECK (I6) is a defense-in-depth tripwire (it catches a payload leaking into a variable-length namespace), not a budget the code is designed against — reads go through bounded, typed accessors. That shape is deliberate; the trust model:

**Typed-routing contract (read surface).** The on-disk bytes stay flat + dotted; namespaces are a *typed view*, not a reshape (docs/proposals/archive/typed-routing-struct.md §6). This is deliberate, not a migration dodge: the column has no struct to be lifted to, because its load-bearing keys are *dynamic* — keyed by runtime values (`internal.retry_count.<nodeId>`, `budget_override.<scope>.<metric>`, `goal_gates.<nodeId>`, `max_retries_override.<nodeId>`). A map keyed by arbitrary node ids is intrinsically an open string-keyed record; the struct-shaped thing is the *decoded* namespaced view (`inputs` / `frontier` / `budget` / `retry` / `goalGate` / `limits` / `timer` / `context`), and that view is what gets typed. A single accessor module (`packages/core/src/routing.ts`) is the source of truth for the dotted-key vocabulary (the key constants / builders) and the READ surface: eight validate-and-degrade accessors (`getInputs`, `getFrontier`, `getBudget`, `getRetry`, `getGoalGate`, `getLimits`, `getTimer`, `getContext`) that fold each family of dynamic keys into a typed lookup (`getRetry(routing).count(nodeId)`, `getBudget(routing).override(scope, metric)`) — the accessors, plus the documentary `RoutingStruct` schema, *are* the lift. Each generalises a former ad-hoc inline cast and degrades to the conservative authored default — never pausing — so a mis-folded key or a tampered import bundle yields a safe default, never a wrong dispatch decision (budget override → the lower authored cap; frontier → no fan-out; counters → 0). Retyping the view needs no `EVENT_CONTRACT_VERSION` bump and no schema migration — and not as cost-avoidance: `routing` is a `run_state` projection, not an emitted event payload, so the fold-all-versions rule (ground rule 11, which governs the append-only log) does not govern its in-memory type; the bytes don't move and, because routing only ever grows additively, every historical blob reads identically. A discipline lint bans raw `routing[…]` indexing outside the accessor module (the one sanctioned exception beyond the reducer's frontier write).

**Two sanctioned eventless projection writes.** `run_state` is otherwise a pure fold of the event log — `deriveRunState` reconstructs it from the raw log and must agree with the live projection (bundle import and `fragua show` depend on it). The first deliberate exception is the queue claim: `claimNextRun` flips `status` `queued → running` and bumps `version` in one OCC-guarded UPDATE **without** appending a fact. This is scheduling state, not audited truth — which run a daemon picked up next is not a causal fact about the workflow; the audited truth is `fact.run_started` / `fact.dispatch_started`, which the claimed daemon emits immediately after and which the fold *does* project. The claim also bumps `claim_epoch` (§1.6) — dispatch-ownership bookkeeping that is not part of `RunState` and never folded. A consequence: a derived `run_state`'s `version` never equals the live `version` (the live one carries the extra claim bump), so `deriveRunState`-vs-`getState` comparisons normalise `version` away; `claim_epoch` is outside the projection entirely. The second is the auto-titler's `setRunTitle`: a generated display title lands on `run_state.title` with no fact, so a replayed run has no title unless the operator supplied one (that title rides the genesis `intent.run_enqueued` and folds). Every *other* transition — including crash requeue (`fact.run_requeued_after_crash`, which preserves `currentNode` exactly as the startup sweep leaves it) — rides a fact, so the two projections agree field-for-field modulo that version/seq bookkeeping.

**Trust model.** `routing` is a projection cache, not a second source of truth. It is written only inside the same transaction as an event append (I1), through exactly two seams: the reducer fold (`reducers.ts` — the genesis `intent.run_enqueued` seeds `inputs`, facts evolve `internal.active_nodes` via the relocated `getFrontier`) and the `routingPatch` option on `appendFact` (the daemon materializing applied intents and retry/abort bookkeeping into the projection it just evolved, through the key-wise spread). There is no out-of-band writer — the web/CLI write plane only appends intents; the single daemon writer is the only process that folds them into `routing`. Validation runs on READ, in the accessors, never in the write txn (I1) — the txn body stays pure SQL + the key-wise spread, with no TypeBox `Check`/`Compile` reachable from `writeTxn`. The accessors are exactly the typed form of the prior casts, so a pre-wrapper run's flat dotted bytes read identically and legacy runs never brick.

**Rebuild path.** Corruption is recoverable, not load-bearing: the whole `run_state` row, `routing` included, is disposable. `deriveRunState` (`packages/store/src/reducers.ts`) reconstructs it by replaying the run's event log — genesis seed + pure fact fold — and bundle import does exactly this on every import (bundles carry no projection). The fan-out property suite (P28) asserts replay-equivalence for the fold-derived keys. The `routingPatch` keys (budget overrides, retry counters, the auto-resume timer) are operational pacing state rather than fold outputs; the pure fold does not re-materialize them, but their provenance stays in the log — the `intent.budget_adjusted` / abort facts that produced them are recorded. Nothing lives *only* in `routing`.

**Why not normalize.** Promoting these keys into typed columns or side tables was considered and rejected. The key set is small, heterogeneous, and churns with engine features — the fan-out frontier and the provider-retry counter both landed without a schema migration precisely because `routing` absorbed them. A column or table per key would mean a DB migration per engine feature and multi-table writes for what is cache state. The size CHECK (I6) plus the blob-spill path (§0) keeps the dict bounded, and the event log — not the dict — remains the thing that must be correct.

---

## 3. Event taxonomy

### Intent events (writer: `client`, no OCC)
| Type | Payload fields | Semantics |
|---|---|---|
| `intent.run_enqueued` | `workflowSha`, `priority?`, `projectId`, `projectName`, `routing`, `contractVersion`, `workflowName?`, `workflowScope?`, `workflowPath?`, `scheduleId?`, `title?`, `baseGitSha?`, `baseGitRef?` (set by every CLI `fragua run` except `--checkout`: the `--base` ref, the `--dirty` capture, else cwd HEAD at enqueue; absent for ci / schedule / web enqueues), `baseHeadSha?` (v7 — a `--dirty` run's synthetic-base marker; see the accept paragraph below), `inCheckout?: true` (v7 — a `--checkout` run's portable marker; the checkout path is never in the log) | Queue a new run |
| `intent.steering_requested` | `text: string` | Inject steering without aborting the handler. A steer issued mid-flight is forwarded to every in-flight LLM branch's steering queue, and `fact.steering_applied` records delivery. A steer that arrives with no handler dispatched, or alongside a pause or cancel (which does abort the node), is folded into `routing.internal.pending_steer` and surfaced as `ctx.steering` on the next dispatch (see `docs/intent-fold.md`) |
| `intent.pause_requested` | — | Abort current node; transition to `paused` |
| `intent.cancel_requested` | `reason?` | Abort current node; transition to `cancelled` |
| `intent.human_input` | `route: string`, `note?: string` | Wake a `paused_human` run; `route` is one of the node's declared `routes=` names chosen by the operator |
| `intent.resume` | `note?: string` | Generic wake for any `paused_*` run; re-dispatches the same `(nodeId, iteration)` |
| `intent.unquarantine` | `resolution: 'treat_as_done'\|'retry'\|'cancel'`, `note?: string` | Operator acknowledgement for a quarantined run |
| `intent.priority_adjusted` | `newPriority: number`, `note?: string` | Operator bump |
| `intent.budget_adjusted` | `scope: 'node'\|'run'`, `metric: 'cost'\|'tokens'`, `newLimit: number` (>0), `note?: string` | Operator raises a budget ceiling on a `paused{reason:'budget'}` run; folded into `routing.budget_override.<scope>.<metric>` so the next turn-boundary budget check uses the new ceiling. Web bundles a follow-up `intent.resume` ("Raise & Resume"); intents stay separate at the protocol level |
| `intent.max_retries_adjusted` | `nodeId: string`, `newLimit: number` (>0), `note?: string` | Operator raises a node's `max_retries` cap on a `paused{reason:'max_retries'}` run; folded into `routing.max_retries_override.<nodeId>`. Stage 3 of recoverable-budget-pause.md |
| `intent.goal_gate_adjusted` | `newLimit: number` (>0), `note?: string` | Operator raises the failing gate's retarget cap on a `paused{reason:'goal_gate'}` run; folded into `routing.max_goal_gate_retries_override` (takes precedence over the gate's `max_retries`) |
| `intent.max_loops_adjusted` | `newLimit: number` (>0), `note?: string` | Operator raises the per-run dispatch ceiling on a `paused{reason:'max_loops'}` run; folded into `routing.max_loops_override` |
| `intent.accept_run` | `sha`, `replayed: number`, `tailStaged: boolean`, `landedUnstaged?: true` | Records a completed accept: the request path (server route / CLI) already replayed the run's commits onto the operator's HEAD + staged the tail **synchronously**; this intent carries the result and is folded into `fact.run_accepted`. Inbox `pending → acted` `landedUnstaged` marks a dirty-base land (unstaged working-tree changes; HEAD and index untouched, `sha` = HEAD at accept). |
| `intent.discard_run` | `refs: string[]` | Records a completed discard: the request path already deleted `refs/fragua/{snapshots,heads}/<runId>` (never `bases/<runId>`); this intent carries the deleted refs and is folded into `fact.run_discarded`. Inbox `pending → discarded` (terminal-terminal) |
| `intent.checkout_release` | — | Operator released a terminal checkout run's hold on its checkout (`fragua runs release`). Synchronous in the CLI (no server route): the intent plane's `buildCheckoutRelease` refuses `not_checkout_run` / `not_terminal` / `already_released`, then `commitCheckoutRelease` appends this intent **and** `fact.checkout_released` in one OCC-checked transaction (`IEventWriter.appendIntentWithFact`, advancing `last_applied_seq` to the intent's seq only when no earlier operator intent — e.g. a cancel or an `intent.accept_run` — is still awaiting its fold; otherwise the watermark stays put so the daemon's fold still sees it). |

Post-terminal operator actions run **synchronously in the caller** (intent-plane §3.7): the git executes via `@fragua/workspace`'s shared `applyAccept`/`applyDiscard` — the CLI runs it directly (store-client), the Web UI via the `POST /runs/:id/{accept,discard}` route — with the state gate (terminal / in-inbox / has-worktree) folded into that one action, so a conflict / dirty tree / bad-state refusal surfaces immediately (CLI exit code, HTTP 4xx) and writes nothing. On success the result is recorded as the intent above **through the intent plane**; the daemon's `processOperatorActions` sweep then **projects** it into its `fact.run_*` (OCC lockstep with `inbox_status`) — no second git run. This keeps facts daemon-written while the operator's experience is synchronous.

**Checkout runs at the gate.** `RunActionGate` also carries `inCheckout`, `checkoutPath` and the precomputed `checkoutBusy` (the holder of `run.cwd`'s checkout via `checkoutHeld`). `checkGate` refuses an in-checkout run `not_in_inbox` (message names the path and the `git restore --source=<base_git_sha> --worktree -- :/` undo); after the gate, `applyAccept` refuses `checkout_busy` while `checkoutBusy` is set; `applyDiscard` ignores it. When the caller passes `branch: { expected, onto?, force? }` (the CLI does, from `run_state.base_git_ref`; the server route does not), `applyAccept` then refuses `wrong_branch` when the checkout's current branch differs from `onto ?? expected`; `force` skips the check, and an `expected` that is not a branch name (a sha, tag or `HEAD`) is not checked. `buildUnquarantine(body, { inCheckout })` refuses `retry` / `treat_as_done` for a checkout run with code `checkout_replay` (server 409, CLI non-zero).

**Dirty-base accept.** A run with `run_state.base_head_sha` set (`fragua run --dirty`) takes a separate accept path after the shared gate. S = `base_git_sha` (the synthetic commit, kept reachable by `refs/fragua/bases/<runId>`), P = `refs/fragua/snapshots/<runId>`, D = the paths `git diff --no-renames -z --raw S P` reports. The land refuses `relocated_base` when `diff_base_sha ≠ base_git_sha` (the reviewed range is not S→P), `checkout_moved` when HEAD ≠ `base_head_sha` or a path in D no longer holds its S entry on disk (lstat + `git hash-object`, no ignore rules), and `checkout_unsafe_path` for a gitlink in D, a path under run.cwd's fragua state pathspecs, a `.gitattributes`, or a path absent from S that holds anything on disk. Otherwise it unlinks the D paths P lacks, then writes the rest with `git --literal-pathspecs restore --source=P --worktree` — HEAD and the index untouched, paths outside D never read or written — and records `intent.accept_run { sha: HEAD, replayed: 0, tailStaged: false, landedUnstaged: true }`. `--autostash` does not apply. There is no partial-land resume or post-write verify yet: an interrupted land is restored by hand from `refs/fragua/bases/<runId>`, which `discard` never deletes and `fragua gc --snapshots` reclaims with the run's other refs. The operator-concurrency hazard (an editor write between the compare and the write) is not closed.

### Fact events (writer: `daemon`, OCC-checked)
| Type | Payload fields | Semantics |
|---|---|---|
| `fact.run_started` | `workflowSha`, `contractVersion`, `startNode`, `baseGitSha?`, `baseGitRef?`, `baseHeadSha?` | Run enters `running`. A base recorded at enqueue wins and is re-stamped unchanged (the worktree is provisioned at that sha); otherwise `baseGitSha` / `baseGitRef` are the source repo's HEAD and branch at provision — the post-run merge/commit target default. For a checkout run, the base captured at first start (`baseGitRef` = the checkout's branch; `baseHeadSha` (v7) set when the base is a synthetic commit over a dirty checkout, seeding `run_state.base_head_sha`) |
| `fact.dispatch_started` | `nodeId`, `iteration`, `pass?`, `resumeOf: 'fresh'\|'crash'\|'paused'\|'paused_human'\|'paused_auto'\|'quarantined'` | Stamps `dispatchStartedAt` for activeMs accounting; lets analytics distinguish "ran straight through" from "had to be woken up" |
| `fact.node_started` | `nodeId`, `iteration`, `pass?` | Node dispatched. `pass?` (here and on the other lifecycle facts) is the goal-gate re-entry epoch — `goal_gates.__retries` at dispatch, omitted when 0; a retarget pass resets per-node retry counters, so `(nodeId, iteration)` alone collides across passes |
| `fact.node_completed` | `nodeId`, `iteration`, `pass?`, `tokens`, `costUsd`, `inputCostUsd?`, `outputCostUsd?`, `cacheReadCostUsd?`, `cacheWriteCostUsd?`, `inputTokens?`, `outputTokens?`, `cacheReadTokens?`, `cacheWriteTokens?`, `modelName?`, `nextNode`, `outcomeStatus?: 'success'\|'fail'\|'retry'`, `route?: string` (present iff the source node declared `routes=` and either the llm agent exited via the synthesised `route` tool or a `judge` step's `decide.route` chose it), `outputs?: Record<string, unknown>` (present iff the node declared `outputs:` and emitted a value — an `llm` step via `emit_output`, a `tool` step via the `$FRAGUA_OUTPUT` file — or is a `judge` step whose answers derive them; written to the `outputs` index table in the same transaction — a judge fact carries both `route?` and `outputs?`) | Node succeeded. Cost / token splits are optional for back-compat; the run-level reducer defaults missing fields to 0. The four-bucket cost split (`inputCostUsd` / `outputCostUsd` / `cacheReadCostUsd` / `cacheWriteCostUsd`) sums to `costUsd` for llm handlers; tool / human handlers leave them unset. `outcomeStatus` lets the UI distinguish "completed OK" from "completed with outcome=fail" without walking edges |
| `fact.node_aborted` | `nodeId`, `iteration`, `pass?`, `cause`, `partialTokens`, `partialCostUsd`, `partialInputCostUsd?`, `partialOutputCostUsd?`, `partialCacheReadCostUsd?`, `partialCacheWriteCostUsd?`, `partialInputTokens?`, `partialOutputTokens?`, `partialCacheReadTokens?`, `partialCacheWriteTokens?` | Mid-flight abort. Partial cost / token splits cover work done before the abort; optional for back-compat with pre-split runs. Under a `parallel` region a branch sub-node aborts here (operator pause / shutdown / abort-loop / per-branch backstop) and **stays in the active set** (the reducer's `node_aborted` is a no-op on the set), so it re-dispatches next turn via a fresh `fact.dispatch_started{resumeOf:"paused"}` |
| `fact.fanout_started` | `nodeId` (the `parallel` node), `iteration`, `pass?`, `branches: string[]` | A `parallel` region opened: seeds the active set (`routing["internal.active_nodes"]`) with the branch entry sub-nodes. The live frontier is a pure fold of this fact plus each branch's `dispatch_started` / `node_completed` / `node_aborted` |
| `fact.fanout_joined` | `nodeId`, `iteration`, `pass?`, `nextNode` (the join), `branchesCompleted: number` | All branches reached the `wait_all` barrier (active set drained to empty), so `current_node` advances to the join. One per region completion |
| `fact.intents_folded` | `intentSeq`, `folded` | Operator intents (steer / human input / priority / pause) merged into routing/messages by the fold |
| `fact.steering_applied` | `intentSeq`, `disposition: 'delivered'\|'buffered'`, `targets: {nodeId, iteration}[]` | Observability-only record of a mid-flight steer the supervisor forwarded: `delivered` broadcast into every in-flight LLM branch (`targets` lists them), or `buffered` when the handler was dispatched but its agent had not registered yet. That race is the only thing the in-process buffer covers — a steer issued while nothing is dispatched never reaches the steering registry at all, because the intent fold stashes it in `routing.internal.pending_steer` and the executor surfaces it as `ctx.steering` on the next dispatch (see `docs/intent-fold.md`). The buffer is therefore cleared when the run's live-agent set EMPTIES, not when it is first drained: under fan-out the window holds N racing branches, and draining into whichever one registers first would hand the steer to one branch and drop it for the rest. Projection-neutral (reducer no-op); joins to the originating `intent.steering_requested` via `intentSeq` so `fragua runs steer` / `runs events` can report whether the model saw the text |
| `fact.side_effect_intent` | `nodeId`, `iteration`, `toolName`, `argsHash`, `attempt`, `idempotencyKey` | External tool about to run |
| `fact.side_effect_done` | `idempotencyKey`, `artifactKey`, `tokens?`, `costUsd?` | External tool completed |
| `fact.side_effect_failed` | `idempotencyKey`, `errorCode`, `retriable: bool` | External tool failed cleanly |
| `fact.tool_completed` | `toolName`, `argsHash`, `artifactKey`, `preview`, `summary?` | Non-external tool result |
| `fact.message_appended` | `ordinal`, `role`, `nodeId: string\|null`, `iteration` | Message metadata. `nodeId` is null for messages appended outside a node turn (e.g. seed messages) |
| `fact.run_paused` | `reason: 'human'\|'operator'\|'provider_error'\|'payment_required'\|'budget'\|'provider_retry'\|'handler_retry'\|'timeout_retry'\|'max_retries'\|'goal_gate'\|'max_loops'\|'abort_loop'\|'provider_exhausted'\|'engine_incompatible'`, plus reason-specific fields. **HITL arm** (status `paused_human`): `human` (`nodeId`, `text`, `routes: string[]`, `routeLabels?: Record<string, string>`, `snapshot?`) — yielded for human input on a workflow `kind=human` node; `routes` is the closed enum of route names declared on the source node (one button per route in the web UI; button label comes from the matching outgoing edge's `label=` override in `routeLabels`, falling back to `humanize(route)`); `snapshot` embeds the worktree diff for the operator's first paint, absent for bare-cwd runs. Operator-resumable arms (status `paused`): `operator` (`nodeId`), `provider_error` (`nodeId`, `httpStatus`, `provider`, `errorMessage`, `detail?` + `retryAfterMs?` when an auto-retryable error's Retry-After exceeded the daemon cap), `payment_required` (`nodeId`, `provider`, `errorMessage`), `budget` (`nodeId`, `scope`, `metric`, `limit`, `actual`), `max_retries` (`nodeId`, `currentLimit`, `attempts`), `goal_gate` (`gateNodeId`, `currentLimit`), `max_loops` (`currentLimit`, `dispatches`), `abort_loop` (`nodeId`, `consecutiveAborts`), `provider_exhausted` (`nodeId`, `attempts`, `cumulativeMs`), `engine_incompatible` (`pinnedVersion`, `supportedMin`, `supportedMax` — arm inferred: too-new if `pinnedVersion > supportedMax`, else too-old). Auto-wake arms (status `paused_auto`): `provider_retry` (`nodeId`, `httpStatus`, `provider`, `errorMessage`, `attempt`, `resumeAt`, `retryAfterMs?` when the provider chose the delay), `handler_retry` (`nodeId`, `attempt`, `delayMs`, `resumeAt`, `maxRetries`), `timeout_retry` (`nodeId`, `attempt`, `delayMs`, `resumeAt`, `maxAttempts`, `attemptedMs`). | Unified pause fact (fact-taxonomy.md §3.2). Status follows reason 1:1: `human` → `paused_human` (a workflow question, answered via `intent.human_input`); reasons in `AUTO_WAKE_PAUSE_REASONS` (`provider_retry`, `handler_retry`, `timeout_retry`) → `paused_auto` (wake-pending sweep auto-resumes at `resumeAt`); everything else → `paused` (operator must `intent.resume`, optionally preceded by a cap-adjustment intent: `intent.budget_adjusted`, `intent.max_retries_adjusted`, `intent.goal_gate_adjusted`, `intent.max_loops_adjusted`). The cross-engine `signal` reason value (external wait) is NOT emitted yet (fact-taxonomy.md §6.2). `timeout_retry` re-categorises a watchdog `maxMs` overrun as system-initiated pause-retry — partial-spend metrics still accrue via a paired `fact.node_aborted{cause:"timeout"}` |
| `fact.provider_retry_attempted` | `nodeId`, `attempt`, `httpStatus: number\|null`, `delayMs` | One per attempt in an auto-retry chain — separate fact rather than mutated payload preserves I3 (fact immutability) |
| `fact.run_resumed` | `fromStatus: RunStatus`, `inputIntentSeq?` | Left a paused/quarantined state |
| `fact.run_completed`, `fact.run_halted`, `fact.run_cancelled`, `fact.run_paused_human` | (legacy payloads, ≤ contract v3) | **LEGACY — never emitted.** Fold-only: the reducer and read plane still fold them so old runs replay. The daemon now emits `fact.run_terminated{status}` for completed / errored (halted) / aborted (cancelled) and `fact.run_paused{reason:"human"}` for the human gate |
| `fact.run_terminated` | `status: 'completed'\|'errored'\|'aborted'` discriminant. **completed**: `finalNode`. **errored**: `reason: 'budget'\|'error'\|'aborted_exit'\|'occ_exhausted'\|'timeout_exhausted'\|'route_not_picked'\|'route_call_not_isolated'\|'edge_no_match'\|'worktree_error'`, `detail?`, `occContext?` (set when reason="occ_exhausted"), `nodeId?` + `partialTokens?`/`partialCostUsd?` (+ optional per-bucket token/cost splits, set when the halt terminated a turn whose spend never reached `fact.node_completed`/`fact.node_aborted` — the reducer folds them into `run_state.metrics`, mirroring `fact.node_aborted.partial*`). **aborted**: `intentSeq`. | Unified terminal fact (fact-taxonomy.md §3.1) — one per run. The reducer projects `run_state.status`: `completed` → `completed` (sets `currentNode=finalNode`), `errored` → `halted`, `aborted` → `cancelled`. The errored `reason` set is genuinely-terminal only; operator-recoverable failure modes (`max_loops`, `abort_loop`, `goal_gate`, `max_retries`, `provider_exhausted`, and version mismatch via `engine_incompatible`) are `fact.run_paused` reasons instead. `timeout_exhausted` lands when the per-`(nodeId)` watchdog-retry counter saturates (default 3 attempts) — see `paused_auto{reason:"timeout_retry"}` for the recoverable side. The three `route_*` reasons land when a routing node fails to commit a route via the synthesised `route` tool or chose a route the graph doesn't handle. |
| `fact.snapshot_recorded` | `eventIdx`, `treeSha`, `commitSha`, `parentSnap`, `headSha`, `headRef`, `diffBaseSha`, `committed`, `uncommitted` | Terminal worktree snapshot. Once per worktree-backed run, after the terminal status fact. Reducer projects `change_stat` / `inbox_status` / `final_*`. Per-step + HITL snapshots are the `snapshot.captured` observability event, not facts. |
| `fact.run_quarantined` | `reason: 'orphan_side_effect'\|'other'`, `orphanedIntents?: seq[]` | Awaiting operator |
| `fact.run_requeued_after_crash` | `prevNode?`, `lastAliveAt?` | Startup sweep requeued, or the executor gave its claim back (`releaseClaim`) after every `occ_exhausted` halt append lost its race. `lastAliveAt` is the dying daemon's last heartbeat (the release time for a `releaseClaim`). The reducer credits `lastAliveAt − dispatchStartedAt` to `activeMs`. Its writer also bumps `run_state.claim_epoch`, which fences out the fiber that held the run (§1.6) |
| `fact.handler_timeout_leaked` | `nodeId`, `leakedAt` | Accounting truth |
| `fact.daemon_takeover` | `reclaimedFrom: pid`, `at: ts` | Lock reclaim |
| `fact.run_accepted` | `sha`, `replayed: number`, `tailStaged: boolean`, `landedUnstaged?: true` | Daemon-folded from `intent.accept_run`: replayed the run's commits onto the operator's current branch and staged the uncommitted tail. Sets `run_state.accepted_sha`; inbox `pending → acted`. `landedUnstaged` (dirty-base land) is carried through; the fold reads only `sha`. |
| `fact.run_discarded` | `refs: string[]` | Operator (`intent.discard_run`): deleted the run's `refs/fragua/{snapshots,heads}/<id>` (never `bases/<id>`). Inbox `pending → discarded` (terminal-terminal). |
| `fact.checkout_released` | — | (v7) Sets `run_state.checkout_released = 1`. The only fact not written by the daemon: the CLI's synchronous `fragua runs release` commits it with `intent.checkout_release`. Two more fold rules release a checkout run without it: `fact.snapshot_recorded` on a `completed` in-checkout run, and `fact.run_terminated` on an in-checkout run whose `base_git_sha` is null (never started). `fact.snapshot_recorded` on any in-checkout run leaves `inbox_status` null. |

All payloads ≤ 4KB. Content references are `artifactKey`.

### Observability events (writer: `daemon`, no OCC)

Anything emitted via `ctx.emit` from a handler — `agent.message_start/end`, `llm.text_delta`, `llm.thinking_delta`, `llm.toolcall_delta`, `cost.recorded`, `tool.execution_start/end`, `budget.warn` / `budget.stop`, etc. — plus the executor's own `intent.dropped` (an intent it could not apply, see `docs/intent-fold.md`) and the judge handler's `judge.requested` / `judge.answered`. Best-effort streaming telemetry, not transactional bundle: no version bump, no decision logic reads them, consumers are SSE tails and projections. Written via `appendObservabilityEvents` (`packages/store/src/store.ts`): **no OCC** and **no reducer fold** (zero `run_state` projection impact), but they draw from the same per-run `seq` counter (`bumpRunSeq`) as facts, so they land in the same `seq` space and stay causally ordered against facts. An event whose payload exceeds the 4 KB cap is **truncated to a routing-preserving marker (`nodeId`, `iteration`) and logged, not rejected** — one oversize event never tanks the rest of the batch (full llm-turn content already lives in the `messages` table).

The executor flushes the in-handler buffer to the store on a soft 50ms timer or when 64 events accumulate, whichever first, so the conversation view streams mid-LLM-call. The handler's tail (`edge.selected`, post-handler budget warnings) is drained synchronously before the terminal `fact.node_*` so consumers see the trail in causal order.

`snapshot.captured` (payload: `SnapshotCapturedData` — `runId`, `eventIdx`, `nodeId`, `treeSha`, `commitSha`, `parentSnap`, `headSha`, optional `headRef` / `diffBaseSha` / `committed` / `uncommitted`) is the executor-emitted per-step + HITL worktree snapshot, feeding the Diff scrubber. Delta-suppressed (no event when the tree is unchanged on a step boundary). The terminal snapshot is the OCC-checked `fact.snapshot_recorded`, not this.

`llm.start.skills[]` carries one `SkillCatalogRecord` (see `packages/types/src/skills.ts`) per skill the model saw on this call. Each record includes `name`, `location`, `sha256`, `bytes`, `scope`, `source_dir`, optional `compatibility`, and — for `scope === "project"` — `project_cwd` so replay can correlate which project's skills were active for this run after per-run filtering at llm dispatch. When a run executes in a worktree (exec cwd ≠ project root), project-scope records are re-anchored from the discovery checkout to the run's own tree (`reanchorSkillsToRunTree`): `location`/`skill_dir`/`source_dir`/`project_cwd` point at the worktree copy of the same files when it exists there, so the advertised `<location>` — and every bundled resource path (`references/`, `scripts/`, `assets/`) the agent resolves against it — stays inside the run's cwd and passes the environment's path gate. A stale worktree that predates a skill keeps the discovery path and is still refused by the gate.

### Daemon events (writer: `daemon`, separate `daemon_events` table)

Process-lifecycle and infrastructure events. Persisted in the dedicated `daemon_events` table — disjoint from the per-run `seq` space because many entries are global (no run scope) and they must not interleave into the per-run reducer's projection. Same 4 KB payload cap as fact events.

| Type | Payload fields | Semantics |
|---|---|---|
| `daemon.started` | `pid`, `hostname` | Daemon acquired the lock and started the executor |
| `daemon.stopped` | `pid`, `reason: 'clean'\|'leak_limit'\|'lock_lost'\|'signal'\|'error'`, `detail?`, `leaked?: {runId, nodeId}[]` | Daemon exiting; emitted before lock release. `leaked` carries the handler-leak sites (leak order, producer-capped) when `reason='leak_limit'`. `fragua doctor` reads the newest `daemon.started`/`daemon.stopped` row to print a "last exit:" line when no live daemon holds the lock — a `daemon.started` with no later stop means the prior daemon crashed hard |
| `daemon.reaper_took_over` | `priorPid`, `priorHostname`, `priorHeartbeatAt`, `staleForMs` | Lock TTL exceeded; this daemon force-acquired |
| `daemon.sweep_completed` | `requeued: number`, `quarantined: number`, `durationMs` | Startup sweep finished |
| `daemon.sweep_run_failed` | `runId`, `error: string`, `attempts: number` | A single run's startup-sweep transaction failed: a non-BUSY throw (corrupt/missing `run_state` row) on the first attempt, or `SQLITE_BUSY` on every one of `SWEEP_BUSY_ATTEMPTS`. That run's transaction was rolled back and the sweep continued. One poisoned row or a long-held lock can't abort the sweep or crash-loop the daemon at boot |
| `daemon.blob_gc_completed` | `deleted: number`, `durationMs` | Orphan-blob GC sweep finished |
| `daemon.blob_gc_failed` | `reason: string`, `durationMs` | Orphan-blob GC sweep threw (permission error, race, …); loop survives. Leaves a queryable trace instead of stderr-only |
| `daemon.leak_detected` | `runId`, `nodeId`, `count`, `ceiling` | A handler leaked past `maxMs + leakGrace`; per-process counter advanced. Only fires for nodes with a numeric `HandlerSpec.maxMs` — unbounded llm (`max_ms=0`) skips the watchdog. |
| `daemon.worktree_provisioned` | `runId`, `ok: boolean`, `errorDetail?` | Provisioner result; `ok: false` records why a run halted at provision time |
| `intent.schedule_create` | `scheduleId`, `workflowRef`, `cwd`, `intervalMs`, `intervalText`, `title?`, `overlapPolicy`, `fireOnCreate` | Operator created a schedule (writer: web/CLI). Audit only — the row in `schedules` is the canonical state |
| `intent.schedule_pause` | `scheduleId` | Operator paused a schedule |
| `intent.schedule_resume` | `scheduleId` | Operator resumed a schedule (no catch-up: `next_fire_at = now + interval_ms`) |
| `intent.schedule_delete` | `scheduleId` | Operator hard-deleted a schedule |
| `fact.schedule_fired` | `scheduleId`, `runId` | Dispatcher enqueued a run for the schedule (also writes `run_id` on the row) |
| `fact.schedule_skipped` | `scheduleId`, `reason: 'overlap'\|'paused'` | Dispatcher skipped a due fire because the prior run is non-terminal under `overlap=skip` (`reason: 'overlap'`, the only value the dispatcher emits today; `'paused'` is declared in the event type but has no emitter) |
| `fact.schedule_late` | `scheduleId`, `missedIntervals`, `lastTargetAt` | Emitted *before* the catch-up fire when ≥1 slot was missed; one fire per resume window per proposal §Catch-up policy |
| `fact.schedule_invalid_workflow` | `scheduleId`, `error` | Workflow ref failed to resolve / parse / validate; schedule auto-paused |

Schedule events ride `daemon_events` (not the per-run `events` table; the `intent.schedule_*` rows are written by the web/CLI, the `fact.schedule_*` rows by the dispatcher) because the dispatcher writes them outside any one run's lifecycle: `intent.schedule_create` arrives before any run exists, `fact.schedule_skipped` may not produce a run at all, and `fact.schedule_fired` carries the new run id on the row's `run_id` column for join-back. The `schedules` table itself is the canonical state; the events here are a queryable audit log.

`run_id` on the row is set for run-scoped daemon events (leak_detected, worktree_provisioned, fact.schedule_fired); global lifecycle / sweep / GC events leave it NULL.

---

## 4. Store interfaces

The store contract is segregated into ten sub-interfaces along the
fault lines that actually matter (write vs read, run-state vs analytics
vs daemon coordination vs the two per-provider stores, plus the
orthogonal MCP-OAuth / bundle / metrics / judge groups). `IEventStore` is
preserved as a composite type alias so existing callers don't break, but
new code should depend on the narrowest interface that fits its needs —
analytics routes need `IAnalyticsReader`, the supervisor needs
`IDaemonCoordinator`, the daemon executor needs the full set.

`SqliteStore` implements all ten in a single class today. Splitting
them by surface is **necessary but not sufficient** for any future
shared or out-of-process backing — say, the reader interface fronted by
a Postgres replica or the analytics one by DuckDB. It removes one
blocker (a backing could vary per surface without disturbing the
writer), but it does **not** make such a backing reachable today: the
binding constraint is that all four interfaces are **synchronous**
(matching `bun:sqlite`), and a networked store is inherently async.
Reaching a shared backing would require async-ifying every method and
every callsite — a structural change this segregation does not perform.
SPEC §5 is authoritative here: multi-machine / shared deployment is out
of scope by design, and this split is groundwork, not a drop-in seam.
See §12.

The composite `IEventStore` is preserved as `IEventWriter & IEventReader & IAnalyticsReader & IDaemonCoordinator & IProviderCredentialStore & IProviderConfigStore & IMcpOAuthStore & IBundleStore & IMetricsReader & IJudgeReader` in `packages/store/src/types.ts`, where every method signature is authoritative.

### 4.1 IEventWriter

The single-transaction mutation surface (shares the SQLite writer connection, runs under `BEGIN IMMEDIATE`): event-log appends (`appendFact` OCC-checked against `run_state.version`, `appendIntent` always-appendable except on an imported run (`ImportedRunError`), observability events outside OCC), run-lifecycle mutations (`enqueueRun`, the atomic OCC-protected `claimNextRun(maxInFlight, { claimerPid? })` — which bumps and returns the run's `claim_epoch`, and with a `claimerPid` claims only while `daemon_lock` is held by that pid —, `releaseClaim` — the executor's guarded requeue of a run it can no longer commit to —, `startupSweep`, `setRunTitle`; `appendFact` takes an optional `claimEpoch` and throws `ClaimLostError` when it is stale), message + artifact writes (`appendMessage` with opt-in dedup, `putArtifact` scoped + replace-guarded — both, like `appendObservabilityEvents`, take the same optional `claimEpoch` fence), workflow save, and maintenance (`vacuum`, `gcBlobs` — whose orphan-file unlinks run inside its transactions —, `close`). See `packages/store/src/types.ts`.
The single-transaction mutation surface (shares the SQLite writer connection, runs under `BEGIN IMMEDIATE`): event-log appends (`appendFact` OCC-checked against `run_state.version`; it spills an oversized `outputs` struct into a copy of the event and never mutates the caller's events, so a retry after a `ConcurrencyError` spills again and commits the blob row with its ref, `appendIntent` always-appendable except on an imported run (`ImportedRunError`), observability events outside OCC), run-lifecycle mutations (`enqueueRun`, the atomic OCC-protected `claimNextRun` — which bumps and returns the run's `claim_epoch` —, `releaseClaim` — the executor's guarded requeue of a run it can no longer commit to —, `startupSweep`, `setRunTitle`; `appendFact` takes an optional `claimEpoch` and throws `ClaimLostError` when it is stale), message + artifact writes (`appendMessage` with opt-in dedup, `putArtifact` scoped + replace-guarded, with the collision check made inside its write txn (insert-if-absent, then read the stored sha), so of two writers racing different content at one scope exactly one wins and the other gets `ArtifactCollisionError` — both, like `appendObservabilityEvents`, take the same optional `claimEpoch` fence), workflow save, and maintenance (`vacuum`, `gcBlobs` — whose orphan-file unlinks run inside its transactions —, `close`). See `packages/store/src/types.ts`.

### 4.2 IEventReader

Read-only run-level reads — run state + enumeration (`getState`, `listRunIds`, `listRunSummaryRows`, `runStateCounts`), the event log (per-run, by-type, snapshot-scrubber feed, the three global-feed cursor variants, unapplied intents, the bounded `getLatestHumanPause` gate read), messages (full + the narrow wire shape + thread listing), per-run cost/step aggregates, the outputs index, raw blob reads, scoped artifact reads, and the workflow catalog + emergent-paths project/cwd listings. Includes the daemon's wake-pending sweep helpers (`getWakeCandidates`, `getNextPendingIntent`, `findOrphanSideEffects`, `getInboxActionCandidates`, `getGcEligibleSnapshotRuns`) so the daemon never reaches for `db` directly. See `packages/store/src/types.ts`. HTTP run-read clients don't consume this surface directly: the run-read route handlers project through the shared read plane (`@fragua/core/read-plane`), and a read-discipline lint (`packages/server/test/read-plane-discipline.test.ts`) fails the build on a raw `deps.store.<reader>()` call inside a run-read route body unless it carries the `read-discipline-allow:` marker — so the read plane is the enforced seam, not a convention.

**Step aggregates (`getStepAggregates`).** One row per step opener (`llm.start` / `judge.requested`); a step's window runs from its opener to the next opener for the same `nodeId`, which is where tool-using turns land their `cost.recorded` events (often after `llm.done`). The query is a single pass: read the run's opener / cost / done events through `idx_events_type`, tag each with the latest opener seq for its node via a running `MAX(…) OVER (PARTITION BY nodeId ORDER BY seq)`, then fold every sum, `endedAtMs` and the last `stopReason` in one `GROUP BY` on that tag — O(n log n) in the run's step events, with no correlated subqueries. Windows key on the opener, not on `iteration`, because cost and done events do not reliably carry the opener's iteration.

**Read-plane projections (`@fragua/core/read-plane`).** Beyond the summary / detail / steps / messages / events / snapshots / diff / streaming projections, the plane fronts the control surface with three bounded reads so the routes stop scanning raw state: `pauseRoutes(runId)` recovers a paused run's declared route enum from `getLatestHumanPause` (folds the v4 `fact.run_paused{reason:"human"}` and the LEGACY `fact.run_paused_human`) for the `POST /runs/:id/human` enum precheck; `controlState(runId)` returns the lean `{status, inboxStatus, cwd, baseGitSha}` slice backing the accept/discard gate, the SSE close-check, and the HITL status precheck; `projects()` fronts the identity projection. `globalMetrics` / `globalModelBreakdown` front `GET /metrics/global` when the plane is built with an optional `analytics` reader. The `worktreePath` on `RunDetail` is resolved at the `GET /runs/:id` HTTP boundary (which probes the filesystem), NOT in the projection — the read plane stays pure so every read client fans out through it without a hidden syscall.

### 4.3 IAnalyticsReader

Dashboard aggregations — `enqueued_at`-anchored windows, bucketed time
series, distributions, drilldown. Distinct from `IEventReader` because
the queries are more expensive (window functions, `json_each` pivots,
multi-row aggregations) and warrant their own connection tuning when
we eventually split workloads — a fat `cache_size` and consistent-read
transactions are appropriate here in a way they aren't on the hot
event-log path.

The methods cover KPI totals over an `enqueued_at`-anchored window, the bucketed time series (runs / spend / tokens / cache by bucket), distributions (halt-reason, model), top workflows + the workflow directory, the first-run anchor, the cursor-paginated drilldown, and the global metrics totals + model breakdown. See `packages/store/src/types.ts`.

### 4.4 IDaemonCoordinator

The `daemon_events` and `daemon_lock` surface — orthogonal to the rest
because no transaction overlaps with run state; the tables are
independent. This is the cleanest interface to extract first if you
ever want a separate process holding the daemon lock.

It covers the `daemon_events` append/read, the `daemon_lock` lifecycle (`acquire` / `forceAcquire` TTL-reclaim / `heartbeat` / `release` / `forceDeleteDaemonLock` / `evictDaemonLockIfStale` / `currentDaemonLock`), and schedule CRUD + the two daemon-side advancers (`recordScheduleFire`, `recordScheduleSkipped`). See `packages/store/src/types.ts`. `forceDeleteDaemonLock()` is the low-level eviction primitive — a single `DELETE FROM daemon_lock WHERE id = 1` that drops whatever lock row exists in one transaction, taking no pid; the server reaper calls it after its own TTL check. `evictDaemonLockIfStale({ ttlMs, isHolderAlive? })` wraps it with the gate: it deletes the row only when the heartbeat is past `ttlMs` OR the supplied liveness probe reports the holder dead, runs `startupSweep` first (crediting the dead heartbeat as `priorHeartbeatAt`), and never evicts a live daemon — the harness supervisor calls it (with a `kill(pid, 0)` probe) so a still-live orphan from a SIGKILLed sibling harness keeps its lock (SPEC I4).

Schedule methods are CRUD over the `schedules` table plus two
daemon-side advancers (`recordScheduleFire`, `recordScheduleSkipped`)
that the dispatcher fiber calls atomically inside its tick. They
bypass OCC because schedules don't ride the per-run reducer: a
schedule's only state transitions are paused/resumed/fired/deleted,
all single-row updates with no cross-table invariants. Audit rows live
on `daemon_events` (see §3).

### 4.5 IMcpOAuthStore / IBundleStore / IMetricsReader / IJudgeReader

Four small, orthogonal groups that previously hung off `SqliteStore` with no
sub-interface (so consumers reached them only through the concrete class or an
`as unknown as {…}` cast). Now first-class members of the composite:

- **`IMcpOAuthStore`** — the `mcp_oauth` token table (`getMcpOAuth` /
  `listMcpOAuth` / `upsertMcpOAuth` / `deleteMcpOAuth`). Opaque per-URL payloads
  written by the CLI's OAuth provider seam; secret-bearing and instance-scoped
  (dropped by `retainPortableTables`).
- **`IBundleStore`** — portable `.fragua` export/import plus the CI pruning
  primitive (`exportRunBundle` / `importRunBundle` / `retainPortableTables`).
  `exportRunBundle` emits a scrubbed, replayable, manifest-first tar;
  `importRunBundle` re-derives `run_state` by replaying the log. It verifies
  before writing: each workflow source must hash to its sha (the IR is
  re-derived from source, never taken from the bundle), a run that exists
  locally without the import marker is refused, and a re-import of an imported
  run must extend its stored log as a prefix — the projection and `next_seq`
  are then re-derived over the merged log. The imported `title` is the
  replayed one (the genesis `title`, when the enqueue set it). Classifying a
  run (new / identical / extension) parses its stored log, so it runs outside
  the write txn; the txn re-checks each run's fence under the lock — no row for
  a new run, otherwise the imported row at the classified `version` and
  `next_seq`. An import that loses that race to a concurrent import of the same
  run re-classifies (up to three passes), so a concurrent import of one bundle
  yields one insert and no-ops for the rest instead of a UNIQUE or OCC failure.
- **`IMetricsReader`** — the process-local write-path metrics snapshot
  (`metricsSnapshot`), backing `GET /metrics/store`.
- **`IJudgeReader`** — recorded `judge_node` message history
  (`getJudgeMessages`), backing `fragua judge calibrate`.

### 4.6 Errors and shared types

`ArtifactScope` is `{ runId, nodeId, iteration, key }` and `ArtifactRef` extends it with `{ sha256, sizeBytes, mime }`. The store throws typed errors — `ConcurrencyError` (OCC conflict), `ClaimLostError` (stale claim epoch), `ImportedRunError` (intent on an inert imported run), `ArtifactCollisionError` (same-scope rewrite with differing content), `ArtifactTooLargeError`, `SchemaDriftError`, `QuarantineError`. These plus `SweepResult`, `EnqueueRunParams`, `GetEventsOpts`, `GetMessagesOpts`, `GetDaemonEventsOpts`, `NarrowMessage`, `StepAggregateRow`, `RunCostTotalsRow`, `Project`, the analytics row types, and the global-feed cursor option types all live in `packages/store/src/types.ts`. SQL strings are split per-table across `event-queries.ts`, `run-state-queries.ts`, `message-queries.ts`, `artifact-queries.ts`, `workflow-queries.ts`, `daemon-queries.ts`, `schedule-queries.ts`, `provider-credentials-queries.ts`, `provider-config-queries.ts`, `mcp-oauth-queries.ts`, `outputs-queries.ts`, `bundle-queries.ts`, and `analytics-queries.ts` — each file owns its table's reads + writes (`bundle-queries.ts` holds the `retainPortableTables` `sqlite_master` introspection, so `store.ts` no longer carries any SQL and is no longer on the SQL-location maintenance allowlist — only `migrations.ts` remains). The orchestration method bodies behind these queries are split per-interface alongside them: `SqliteStore` (`store.ts`) is a thin façade — constructor, `close`, `writeTxn`, the payload guard, and the `implements IEventStore` clause — that threads a shared `StoreCtx` (`store-ctx.ts`, with the row mappers in `store-rows.ts`) to one module per sub-interface: `store-writer.ts` (`IEventWriter`), `store-reader.ts` (`IEventReader`, minus the outputs group in `store-outputs.ts`), `store-analytics.ts` (`IAnalyticsReader`), `store-coordinator.ts` + `store-schedules.ts` (`IDaemonCoordinator`), `store-credentials.ts` / `store-config.ts` / `store-mcp-oauth.ts`, `store-bundle-export.ts` + `store-bundle-import.ts` (`IBundleStore`), and `store-metrics.ts` (`IMetricsReader` + `IJudgeReader`). A sub-interface discipline lint (`packages/store/test/event-store-sub-interface.lint.test.ts`) source-scans every `packages/*/src` OUTSIDE `packages/store` and fails the build if a parameter or property is annotated with the bare composite `: IEventStore` (or `& IEventStore`): consumers must type their `store` seam against the narrowest sub-interface they actually call, so the split is enforced rather than merely documented. It does NOT compare the interfaces to `SqliteStore` — that agreement is held by `implements IEventStore` on the class plus the workspace typecheck. Only four assembly seams (server + daemon entrypoints, CLI store-client + executor-deps) may hold the full composite, to hand narrow slices out.

**Implementation notes:**
- All methods synchronous; `bun:sqlite` is sync.
- Every write wraps in `db.transaction(() => ...)()` or the
  equivalent `BEGIN IMMEDIATE` / `COMMIT` pair. `BEGIN IMMEDIATE` grabs
  the write lock up front; busy_timeout handles contention.
- No in-process commit-listener API. Same-process daemons could subscribe but the only consumer that would benefit (the supervisor) lives in the same process as the writer for `appendFact` and a different process for `appendIntent` (web → daemon), so an in-process listener can't cross the boundary that matters. The 50ms supervisor poll covers both directions uniformly. SSE consumers poll `events WHERE seq > ?` directly.

---

## 5. Handler contract

A Handler is a pure async function: given an immutable `HandlerContext`, produce a `HandlerResult`. `iteration` is the per-node retry counter and the side-effect envelope carries `idempotencyKey`. The authoritative shapes are `docs/handler-contract.md` (the contract) and `packages/core/src/handler/types.ts` (the types).

A `HandlerSpec` registers a node kind with its `sideEffect` class (`none` / `idempotent` / `external`), an optional `maxMs` watchdog (llm may opt out via `max-ms: 0`), and the handler fn.

`HandlerContext` is the immutable per-call surface that routes **all** I/O through `ctx` — no direct fetch, filesystem, DB, or process access. It carries run/node identity, the per-node `iteration` (0 on first entry, §3.6), the `signal` (`AbortSignal.any([steer, timeout, shutdown])`), the opaque `routing` dict, pre-wired `llm` / `http` clients (signal + accounting auto-propagated), a `tools` registry already narrowed by the node's `allowed_tools` / `denied_tools`, the `messages` append/read API (pi-agent-core `AgentMessage`, round-trips losslessly), the scope-aware `artifacts` API (`put`/`get`/`ref`/`getFrom`), `externalCall` (the idempotency-keyed external-tool helper, below), `emit` for observability events, the `args` substitution inputs, and optional `humanInput` / `steering` / `env` (per-run worktree, falls back to process cwd) / `budgetSnapshot` (cumulative spend vs ceilings).

`HandlerResult` is a discriminated union over `kind`:
- **`transition`** — the success path: optional `nextNode` (omit to let edge selection decide), `outcomeStatus` (`success`/`fail`/`retry`), an llm-set `route` on routing nodes, a single-line `failureReason` (surfaces as `fact.run_terminated{errored}.detail` on `fail → __end__`), the token/cost metrics with the optional four-bucket cost + token splits and `modelName`, and optional `outputs` (structured values from `emit_output` on llm steps or the `$FRAGUA_OUTPUT` file on tool steps).
- **`yield_human`** — `text` + the declared `routes` (+ optional `routeLabels`) for a `kind=human` node.
- **`halt`** — a `reason` over the halt union + optional `detail`. Stage 3 of recoverable-budget-pause.md converts the operator-recoverable arms to pauses: `max_retries_exceeded` is emitted by the executor as `fact.run_paused{reason:"max_retries"}` directly (via the `retriesExhaustedPause` sentinel, not via this halt arm), while `goal_gate_unsatisfied` → `goal_gate` and `max_loops` → `max_loops` still translate at result-to-facts time (an optional `pauseContext` carries `currentLimit` + `attempts` so the pause reads "exhausted N of M"). Genuinely-terminal reasons (`aborted_exit`, `occ_exhausted`, `timeout_exhausted`) and the executor-only `abort_loop` / `provider_exhausted` are emitted directly by the executor; a version mismatch is a recoverable `fact.run_paused{reason:"engine_incompatible"}`, not a halt.
- **`pause_provider`** — a recoverable provider transport failure carrying `httpStatus` (null on pre-response network failures), `provider`, `errorMessage`, and an optional `retryAfterMs` (provider `Retry-After`, honoured exactly when set up to the daemon's cap — default 6h, config `provider-retry-after-max-ms` — above which the run pauses as `provider_error`; otherwise equal-jitter exponential).

`externalCall` is the canonical helper for `side_effect: "external"` tools. It:
1. Canonicalises `params.args` via `canonicalStringify` (sorted keys, rejects non-JSON-serialisable values) and hashes the result → `argsHash`.
2. Computes `idempotencyKey = sha256(runId + nodeId + iteration + argsHash + attempt)`.
3. Emits `fact.side_effect_intent` via the executor (not the handler directly).
4. Invokes `fn(idempotencyKey)`; `fn` passes the key to the provider as an idempotency header.
5. On success: emits `fact.side_effect_done`, returns result.
6. On `AbortError`: does NOT emit `done`; executor will see orphan on replay if we crashed here.
7. On clean failure: emits `fact.side_effect_failed`.

Handlers never compute `argsHash` themselves. The framework owns canonicalisation so structurally-equal args across replay boundaries produce a stable key regardless of how the handler built them.

### Enforced at review
The discipline lints are AST scans (not regex over source text), so a forbidden call can't slip past by renaming or by routing through a helper:
- Handler discipline (`packages/core/test/handler/discipline.test.ts`): no `node:*`/`undici` import, `fetch`/`globalThis.fetch`, `Bun.*`, `process.env`, or any `globalThis` reference inside `handlers/` or in any module reachable from a handler over relative value imports (so a helper outside `handlers/` can't launder the call) — I/O routes through `ctx`. Reaches are matched after the shared `normalizeCallee` (`@fragua/test-utils`) strips global receivers (`globalThis.`/`global.`/`self.`/`window.`, unless a local binding shadows the name) and resolves local `const`/`let` aliases and destructurings, so `globalThis.process.env`, `const p = process; p.env` and `const { spawn } = Bun` are caught while a local `window` object is not. A biome `noRestrictedImports` rule bans `node:fs`/`node:child_process`/`undici` there as a pre-commit backstop. The `sideEffect:"external"` → `ctx.externalCall` check is AST-based and follows each handler's transitive relative imports, so a handler delegating its external call to a helper module outside `handlers/` is still recognised.
- Transaction purity (`packages/store/test/lint.test.ts`): no `await`/`JSON.stringify`/`JSON.parse`/`fetch`/`Value.Check` inside a `writeTxn`/`.transaction()` callback (the startup sweep's per-run transactions included), a `SAVEPOINT`-wrapped closure (the startup sweep's `sweepRun`), or any helper reachable from one — same-file OR imported from a `*-queries.ts` module over a relative import — followed to full transitive depth across the import graph, not one level and not same-file-only. Calls on a `StoreCtx`-typed binding are resolved too: `ctx.validatePayload` inside a txn scope is flagged outright, and `ctx.<m>` / `ctx.store.<m>` / `ctx.blobs.<m>` / `ctx.metrics.<m>` are followed into the `SqliteStore` / `BlobFS` / `Metrics` method bodies (`ctx.db.*` and the injected `ctx.now` clock have no in-repo body). Callees resolve through the shared `normalizeCallee`, so literal-key element access (`JSON["stringify"](x)`, ``ctx[`validatePayload`]()``), global receivers (`globalThis.JSON.stringify`, `self.JSON.parse`), local aliases and destructurings (`const J = JSON`, `const { stringify } = JSON`) and `.call` / `.apply` forwarders match their dotted forms; a computed (non-literal) member access on `JSON`, `Value`, the global object, a `StoreCtx` binding, or its `store` / `blobs` / `metrics` member inside a txn scope is reported as an offender.
- Browser safety (same file): no `node:`/`bun:`/`@fragua/store` value import transitively reachable from `packages/core/src/index.ts`.
- Store sub-interface split (`packages/store/test/event-store-sub-interface.lint.test.ts`): no bare composite `IEventStore` annotation on a param/property/variable outside `packages/store` and the four assembly seams — an AST scan that resolves file-local `type` aliases before matching, so a `type S = IEventStore; store: S` indirection is caught while `Pick<IEventStore, …>` and a type-only import are allowed.
- Intent-plane discipline (`packages/server/test/intent-plane-discipline.test.ts`): the plane-owned store writes (`appendIntent`/`enqueueRun`/`saveWorkflow`/`setRunTitle`/schedule CRUD, including the `*Audited` schedule writers) never appear in an adapter — an AST walk that catches computed `store["enqueueRun"]()` access as well as dotted access, treats `.call` / `.apply` / `.bind` on a write method as a call, and flags calls through a local binding that holds one (object destructuring `const { enqueueRun } = store`, renamed or not, and `const w = store.enqueueRun` aliases) — plus, through the shared `normalizeCallee`, `.call` on such a binding, a comma-wrapped callee `(0, store.enqueueRun)(p)` and an alias of an alias — with the auto-titler / schedule-dispatcher exemptions preserved.
- Read discipline: run-read route handlers project through the read plane, not raw store reads — `packages/server/test/read-plane-discipline.test.ts` fails on a `deps.store.<reader>()` / `opts.store.<reader>()` (or aliased-`store`) call in any file under `packages/server/src` — the scan is directory-based, so a new route file is covered by default; the files reading non-run surfaces (health, workflow catalogue, schedules, analytics, skills/project roots) are a named exemption map with a reason each, and a stale exemption fails the test; `packages/core/test/read-plane/discipline.test.ts` fails on a `node:fs` sync call (`existsSync`/`statSync`/`readFileSync`/`writeFileSync`), a raw `fetch`, a `Bun.*` reach, or a `node:child_process` / `node:fs/promises` import inside `packages/core/src/read-plane/` — resolving import aliases so `import { existsSync as e }` is caught. Both honour the `read-discipline-allow:` marker. The read plane is pure — the `RunDetail.worktreePath` filesystem probe lives at the `GET /runs/:id` route boundary, not the projection.
- SQL location (`packages/store/test/sql-location.lint.test.ts`): table DML/DQL lives only in `*-queries.ts` — a `+` chain of literal operands is folded into one string before matching (a non-literal operand ends the fold) and keywords match at `\b` boundaries, so `"SEL" + "ECT …"` and `SELECT*FROM x` are caught, and `UPDATE` matches through a conflict clause, a table alias and an index hint (`UPDATE OR IGNORE t AS r INDEXED BY i SET`) (a named maintenance allowlist aside — only `migrations.ts` schema DDL; `store.ts` was removed from the allowlist once the store split moved its `sqlite_master` introspection into `bundle-queries.ts`). The crash-recovery startup sweep is NOT exempt: it routes every INSERT/UPDATE/SELECT through `event-queries.ts` + `run-state-queries.ts` (reusing `insertEventDaemon`'s column set and the shared orphan LEFT JOIN), so a column or enum change lands in one audit point.
- Inline imports (`packages/server/test/inline-import-discipline.test.ts`): no dynamic `import()`/`require()` in production source across `packages/*/src` + `cli/bin`; `require` is matched through the shared `normalizeCallee`, so an aliased (`const r = require`), global-receiver (`globalThis.require`), destructured (`const { require: q } = globalThis`) or `.call` / `.apply` / `.bind`-forwarded call counts.
- Function length (`packages/{daemon,agent}/test/function-length.lint.test.ts`): no function/arrow in the package's `src` exceeds 200 raw lines unless a dated allowlist entry names it.
- File length (`packages/test-utils/test/file-length.lint.test.ts`): no production file under `packages/*/src` (excluding `packages/web` and `*.test.ts`) exceeds 800 raw lines — the FILE-level analogue of the function-length lints. A dated allowlist pins pre-existing single-subsystem monoliths (`core/src/engine/validator.ts`, `types/src/events.ts`, `daemon/src/transition-planner.ts`, `store/src/run-state-queries.ts`, `core/src/parser/yaml.ts`, `cli/src/commands/operator.ts`, `store/src/types.ts`); `agent/src/backend.ts` and `store/src/store.ts` were both split along their seams and must stay off the list.
- Handler PRs must: declare `sideEffect`, set `maxMs` (or document why omission is correct for llm-style handlers that self-bound via cost/tokens), include replay property test for external tools.

---

## 6. Daemon loop

The boot sequence (`startDaemon` in `packages/daemon/src/entrypoint.ts`): acquire the `daemon_lock` — if it's held but the heartbeat is older than `LOCK_TTL_MS`, TTL-reclaim it (`forceAcquireDaemonLock`), otherwise exit non-zero. Then, **before anything else**, run the startup sweep to heal crash damage (§1.4). Start the 50 ms supervisor fiber (heartbeat + intent detection + watchdog) and enter the executor loop, all under one shutdown `AbortController`; the `fragua daemon` / `harness` commands in `@fragua/cli` are what wire SIGTERM/SIGINT onto it. On exit, release the lock and close the store.

Stale-lock reclamation is a **write-context concern** — it belongs only to processes that hold (or are about to hold) the daemon lock: daemon startup (the TTL-reclaim above) and the harness supervisor, whose periodic reaper tick runs `evictDaemonLockIfStale` (TTL/liveness-gated) so a crashed daemon's lock + orphan runs are reclaimed promptly even inside a long restart backoff. Read endpoints never reclaim: `GET /health` reports liveness (heartbeat age + endpoint row) and performs zero appends.

The executor loop (`runExecutor`) claims the next run (`claimNextRun(MAX_CONCURRENT_RUNS, { claimerPid })`, sleeping 50 ms when the queue is empty) and dispatches each into `runOne` concurrently, handing it the claim epoch the claim returned. Every fact `runOne` appends carries that epoch (§1.6). Claims are **lock-gated**: `startDaemon` passes its own pid as `claimerPid`, and the claim's UPDATE requires `daemon_lock.pid` to equal it, so a daemon evicted from the lock claims nothing; the loop also re-checks its shutdown signal after the wake / operator-action sweeps and before each claim. `fragua ci` and tests pass no `claimerPid` and claim ungated.

`runOne` is the per-run turn loop. It re-reads `run_state` each turn and returns on any terminal/paused/quarantined status (it does not re-read `daemon_lock` — a TTL-reclaimed or crash-requeued zombie is fenced when its next fact commit fails the claim-epoch check, and exits without writing; §1.6). It then checks the contract-version gate — an out-of-`[MIN_COMPATIBLE_CONTRACT_VERSION, EVENT_CONTRACT_VERSION]` pin pauses with `engine_incompatible` and returns (§1.11). Otherwise it folds unapplied intents (`cancel` wins — commits the cancel fact and returns), builds the node's abort signal as `AbortSignal.any` of the steer controller ∪ shutdown ∪ (when `maxMs` is set) a timeout, dispatches the handler (bounded by a `maxMs + LEAK_GRACE_MS` race when applicable, unbounded for llm), maps the result (or a caught error) to facts, and appends them under OCC — retrying the turn on `ConcurrencyError`. See `packages/daemon/src/executor.ts`.

If a throw escapes the per-turn body entirely (outside the inner try that wraps only the handler — a fold / graph-load / commit failure), `runOne`'s outer safety-net catch terminates the run **in-process** rather than leaving it stranded `running` for the next restart to sweep. It captures the crash-terminal (`fact.run_terminated{errored}`) append's OCC result and, on a lost race (a sibling advanced the version between the catch's read and its write), re-reads fresh `run_state` and retries under a fresh OCC controller (`commitParkOrTerminal` semantics), bounded by `HALT_APPEND_MAX_ATTEMPTS`, escalating to `occ_exhausted` at the ceiling. The crash halt leads with the spend of any commit the crash interrupted (the OCC controller holds each batch while it is mid-commit). Whatever the crash-halt append does — lands, loses every race, or throws a non-OCC error — the claim release runs in a `finally`, so a run is never left `running` behind a failed crash halt. `startupSweep` is now only a last-resort backstop for a process that dies mid-recovery, not the primary recovery path for a mid-turn crash.

The OCC controller reports `halted` only when the run actually left `running`: the `occ_exhausted` halt landed, a concurrent writer stopped the run, or the claim moved to another fiber. The `occ_exhausted` halt carries the spend of the batch that lost (`spendFactsFor` over it, ahead of the halt), so a result discarded at the ceiling still reaches run totals. A conflicted batch that cannot be re-planned in-turn and has no parking lane commits its spend alone before the turn continues — the handler is never re-run to recover it. If every halt append loses (`HALT_APPEND_MAX_ATTEMPTS`) and the run is still `running`, the controller reports `abandoned`. `runOne` (and the safety-net catch) then calls `releaseClaim`, which appends `fact.run_requeued_after_crash` and requeues the run under the current epoch. So a run is never left `running` with no fiber driving it. A `ClaimLostError` escaping the turn body is not a crash: the run is another fiber's, so the safety net returns without terminalising it.

### 6.1 Executor module decomposition

`packages/daemon/src/executor.ts` is the orchestration entry point
(`runExecutor`, `runOne`, and the per-run turn loop that walks `dispatchOne`)
and the public facade — call sites and tests import `runExecutor`, `runOne`,
`ExecutorOpts`, `makeLeakBudget`, and the re-exported `classifyAbortCause`
/ `buildSubstitutionArgs` / `resolveBackoff` / `mergeFanoutAppendOpts` from it.
`runOneInner` assembles a `RunDeps` bundle plus a fresh `RunTurnState` and
threads them through the turn functions below; it holds no mutable closure state
of its own. The behaviour-bearing leaf logic lives in focused sibling modules,
each owning one concern and reaching only into the store API:

- **Pure decision core** (no store / clock / RNG / I/O — injected `now` /
  `random` / `leakedAt`, guarded by `decision-core-discipline.test.ts`;
  SPEC §3.11 / I12): `transition-planner.ts` (`planTransition` — the
  successful turn), `abort-planner.ts` (`planExit` — the **single exit
  planner** for every non-success handler exit on both dispatch paths — plus
  `classifyExit`, `planBudgetBreach`, and `planAbortLoop` / `planAbortLoops`
  for the trend-warn / ceiling-pause), `predispatch-planner.ts`
  (`planPreDispatch` — the contract-version gate, unparseable-workflow refusal,
  worktree-provision failure, and `max_loops` ceiling, the last via
  `planLoopCeiling`),
  `lifecycle-planner.ts` (`planOperatorPause` / `planRunStarted` /
  `planDispatchStarted` / `planCrashHalt`), and `fanout-planner.ts`
  (`planFanoutStep` — the seed/join/dispatch frontier decision; plus the
  run-level disposition helpers `noteDisposition` / `planBranchTerminal` /
  `planBailSettlement`). Each returns a plan the driver applies.
  **Single exit planner.** `classifyExit` maps a non-result invocation to one
  exit kind — `throw` (any error, whatever its name, while no dispatch signal
  had fired), `timeout`, `abort` (steer / operator / budget, or any throw after
  the steer controller fired), `shutdown`, `leak` — and `planExit` turns it
  into facts plus an outcome tag
  (`halt` / `pause` / `timeout_retry` / `abort_step` / `shutdown`). Precedence:
  leak > reactive budget halt > budget pause > shutdown > timeout (retry, then
  `timeout_exhausted`) > throw (`run_terminated{error}`) > abort. Every plan
  leads with `fact.node_aborted` carrying the dispatch's spend (the one producer
  is `exitSpendFacts` in `result-to-facts.ts`, which the `pause_provider` arm of
  `resultToFacts` also calls), so a run-parking or terminal fact never carries
  spend and the reducer's existing `node_aborted` fold credits it on every
  contract version. The linear driver and the fan-out branch both call it, so
  the same failing handler commits the same exit facts on either path.
  **Abort classification keys on the signal that fired**, not the error name:
  `buildDispatchContext` returns the composite `ctx.signal` plus each source
  (`DispatchSignals`: steer controller, shutdown signal, armed deadlines), and
  `classifyAbortCause` reports `timeout` when the composite's reason is a
  deadline's reason (identity), `shutdown` when the daemon is shutting down,
  `aborted` for any other fired source, and `none` when nothing fired — so an
  inner library `TimeoutError` / `AbortError` is a `throw` halt carrying its
  message, never a watchdog `timeout_retry` or an `abort_loop` streak.
  **Reactive budget gate, both paths.** `planReactiveBudget` (pure, in
  `abort-planner.ts`) evaluates the cumulative spend after every
  `cost.recorded`; `makeReactiveBudgetGate` (`dispatch-wiring.ts`) wraps it
  for the linear dispatch (run total + this dispatch) and for every fan-out
  branch (last committed projection + the live spend of every in-flight
  branch, against the parallel node's closure cap). A stop/pause breach
  streams the `budget.*` events and trips the steer controller — on a fan-out,
  every live branch's — so the tripping exit carries the breach into
  `planExit` and no successor is dispatched. Known limit: a branch that has
  settled but not yet committed is briefly absent from the live sum (at most
  one branch's spend, closed at its commit).
  **Single-producer rule (dispatch drivers):** the facts the linear and
  fan-out paths share have one producer in a scanned planner module —
  `fact.dispatch_started` via `planDispatchStarted`, and the
  `fact.run_paused{max_loops}` via `planLoopCeiling` / `maxLoopsPause` — and
  the two dispatch drivers (`dispatch-turn.ts`, `fanout.ts`) call it rather
  than building the literal, so both paths emit byte-identical facts and the
  producer stays under the purity scan. `decision-core-discipline.test.ts`
  rejects a `fact.dispatch_started` / `max_loops` literal in either driver,
  and likewise a `fact.node_aborted` / `fact.handler_timeout_leaked` /
  `abort_loop` literal (those come from `planExit` / `planAbortLoop`).
  Not yet under the rule: `occ-append.ts` builds `run_terminated{occ_exhausted}`
  inline and `wake-pending.ts` builds `run_terminated{aborted}` inline (both
  IO_ALLOWED, so unscanned).
- `run-turn-state.ts` — the explicit `RunTurnState` record (the
  consecutive-abort streak, per-branch abort streaks, the fan-out disposition +
  pending-warn slots, the lazy graph / outputs caches, the last committed
  fan-out projection, the provisioned env) with a `create()` and small
  updaters. It replaces `runOneInner`'s closure locals and is threaded by
  reference into each turn. Pure data — no store handle, no clock, no I/O
  (guarded by `decision-core-discipline.test.ts`).
- `dispatch-wiring.ts` — the per-dispatch wiring both the linear and
  fan-out-branch paths use: `buildDispatchContext` (compose the abort signals +
  deadlines, the pre-commit recorder, the streaming observability sink, the
  usage accumulator, tool scoping, and the handler context), plus the `RunDeps`
  dependency bundle, the store-reading lazy graph / outputs caches
  (`graphFor` / `outputsFor` / `invalidateOutputsCacheIf`), and
  `mergeFanoutAppendOpts`. The two paths once carried near-identical copies of
  this block; one builder keeps them from drifting.
- `dispatch-turn.ts` — `dispatchOne` (the linear turn) and its commit arms:
  the contract-version entry gate, the cancel / operator-pause commits, the
  run-start emit + auto-title seed, the dispatch-started marker, the `max_loops`
  gate, the handler dispatch, and the exit (`commitExit` / `commitLeak`, both
  applying `planExit`) / transition commits. It
  delegates a `type: parallel` node to `runFanout`. `commitLeak` records the
  leaked node in `RunTurnState.leakedNodes` before committing, and the turn
  refuses to dispatch a leaked node again in this fiber (the leaked handler may
  still be running); a pass that ends with a leaked node and the run still
  `running` gives its claim back.
- `dispatch-replan.ts` — the commit arms' re-planning: the effective-routing
  build, the transition / exit plans bound to a version, and the intent re-fold
  used when a version-only conflict re-plans the same handler result.
- `fanout.ts` — the parallel fan-out region driver: `runFanout` (the on-log
  reactive frontier superstep) and `executeBranchNode`; `fanout-commit.ts`
  holds the serialized `commitFanoutFact` linearization lane. See §6.2.
- `executor-helpers.ts` — pure, dependency-light helpers: abort
  classification, the leak-watchdog sentinel, routing/number/string
  coercers, the per-node retry-count reader (`internal.retry_count.<nodeId>`),
  resume-of derivation, budget routing readers + override keys, edge-selected
  observability, substitution-arg building, backoff / max-retries resolution,
  the routing-patch merge, and `sleep`. Unit-tested in isolation.
- `occ-append.ts` — `tryAppendFact` (the OCC append primitive, conflict →
  `false`), `makeOccController` (the per-`runOne` conflict controller:
  warn at 2, halt with `occ_exhausted` at 3, with the halt append itself
  retried against fresh state), and the single `commitWithOcc` commit arm shared
  by *every* append site on both the linear and fan-out paths. It commits
  through a caller-supplied primitive (`occAppendOnce` on the linear path, the
  serialized `commitFanoutFact` on the fan-out path) and routes the three
  outcomes uniformly: success (run the caller's success side-effects, then a
  configured `terminal` / `continue` / proceed outcome), the run leaving
  `running` under us (`status`), and a genuine OCC conflict → drive the
  controller (halt `occ_exhausted` at the ceiling; else, when the arm supplies
  a `replan` hook and the run is still `running`, re-plan and re-append in the
  same call, otherwise park the facts for a re-commit next turn).
  **Every linear exit commits once.** A version-only conflict — e.g. a mid-
  handler `fact.steering_applied` bumping `version` — never returns `continue`
  on the linear path: `commitTransition` re-folds the unapplied intents (only a
  fold-only batch replaces the turn's decision; a cancel / pause / new steer /
  new human input stays unapplied for the next turn), re-runs `planTransition`
  over the SAME handler result and usage against fresh state, and re-appends;
  the exit arms re-run `planExit` over fresh routing; and
  `commitParkOrTerminal` re-commits its batch against the fresh version. So the
  handler is never re-dispatched and its spend lands exactly once. The
  controller's warn / `occ_exhausted` ceiling and `abandoned` release still
  bound the loop. Re-plans do not re-emit the first plan's observability
  (`edge.selected`). The fan-out arms keep park-and-continue (their serialized
  lane already retries the append) and additionally hook it to abort + drain
  the in-flight pool on a non-halting exit. `commitParkOrTerminal` is a thin
  wrapper over `commitWithOcc` pinning terminal-on-success / terminal-on-status
  (the run-parking / terminal case). No call site discards
  a commit result — including `runOne`'s outer crash catch, which drives its
  crash-terminal append through the same `commitParkOrTerminal` + fresh OCC
  controller so a conflicted mid-turn crash recovers in-process rather than
  stranding the run `running` (§1.6, §6). If the store still rejects the
  clipped crash halt with `PayloadTooLargeError`, it retries once with a fixed
  minimal detail (`planCrashHaltMinimal`), and a run still `running` afterwards
  gives its claim back. The bounded terminal-append retry
  shares the exported `HALT_APPEND_MAX_ATTEMPTS` ceiling with the controller's
  `occ_exhausted` escalation. Owns `DispatchOutcome`, re-exported from
  `executor.ts`.
- `snapshot-service.ts` — `captureBoundarySnapshot` (per-step / HITL Diff
  snapshots) and `disposeTerminalWorktree` (terminal snapshot then dispose,
  gated on the `fact.snapshot_recorded` append landing).

Event-store invariants are unchanged across the split: facts stay
OCC-checked, observability stays best-effort and reducer-free, and handler
I/O still routes through `ctx`. A source-scan lint
(`function-length.lint.test.ts`) keeps every function under `packages/daemon/src`
at or below 200 lines, so no turn function silently re-grows into a monolith.

### 6.2 Parallel fan-out execution

A `type: parallel` node hands control to `runFanout` (in `fanout.ts`), which drives the whole region to its `wait_all` join before the outer `dispatchOne` loop advances. The model is an **on-log reactive frontier**, not a bulk-synchronous superstep:

- **The frontier is a fold of the log.** `fact.fanout_started` seeds the active set (`routing["internal.active_nodes"]`); each branch's `fact.node_completed` removes its node while a bundled `fact.dispatch_started` adds the successor; `fact.node_aborted` is a no-op on the set (the branch stays active to re-dispatch). The live frontier and a from-scratch `deriveRunState` fold therefore agree by construction — the active set is **diagnostic, derived, never an authority**; the scalar `run_state.status` is the lifecycle truth that claim / sweep / SSE read.
- **Reactive pool, not a batch.** Branches dispatch concurrently into a `Promise.race` pool; the instant one settles, its fact commits and its successor dispatches — a fast branch never waits on a slow sibling (no head-of-line blocking). This is why the **commit unit is the branch-step, not a superstep**: there is no per-superstep barrier, and the log is legitimately interleaved.
- **One writer, OCC intact.** Every branch commits through the single daemon writer's serialized lane (`commitFanoutFact`, `fanout-commit.ts`), re-reading the live `version` per attempt and retrying the *append* (never re-executing the handler) on a sibling-moved-version conflict. K concurrent branches are OCC-contention-free because only one writer ever commits; `fanout_joined` is the linearization point that closes the region. A commit that fails because the run left `running` (operator pause / cancel) is classified `status`, not OCC, so it never spuriously feeds the conflict counter.
- **Planner-driven fact-selection, symmetric with the linear path.** The fan-out driver (`fanout.ts`) chooses *no* facts of its own: the seed (`planSeedFanout`), the join / deferred-pause transition (`planJoin`), the per-branch settlement (`planBranchSettlement` — the run-level-vs-branch fact partition, the fail-closed branch-terminal halt via `planBranchTerminal`, and the bundled successor `dispatch_started`), the early-bail sibling settlement (`planBailSettlement`), and the frontier step (`planFanoutStep`) are pure functions in `fanout-planner.ts`; a branch's non-result exit, the per-branch abort-loop pause, and the run-budget disposition come from the same `abort-planner.ts` producers the linear path calls (`planExit`, `planAbortLoops`, `planBudgetBreach`). **Fan-out parity:** a branch that throws halts the run (`reason:"error"`), a timed-out branch backs off with a `timeout_retry` pause and exhausts to `timeout_exhausted`, a provider pause or shutdown commits the branch's spend on `fact.node_aborted` — exactly as a linear node does; the branch's node-scoped facts (and a timeout-retry's counter / wake patch) commit on the branch lane, while the plan's park/terminal fact joins the pool's disposition slot. **Fan-out settlement:** the slot is a ranked choice (`noteDisposition` / `dispositionRank`, folded per exit by `partitionExitFacts`) — halt > `budget` pause > other operator-resumable pause > auto-wake pause (`timeout_retry` / `handler_retry` / `provider_retry`), first of an equal rank wins — and it never carries spend: a run-level fact that carries `partial*` spend is split by `spendFactsFor` / `withoutSpend`, the spend committing on the settling branch's lane as `fact.node_aborted` whatever wins. The `dispatch_started` and `max_loops` facts the two paths share come from the same producer: both the successor marker and the aborted-branch re-dispatch marker are built by `planDispatchStarted` (the one the linear path uses), and the pool's per-branch loop gate calls `planLoopCeiling`, the `max_loops` arm of `planPreDispatch` (a literal of either in `fanout.ts` / `dispatch-turn.ts` fails `decision-core-discipline.test.ts`). The driver reads the store, calls the planner, and commits the returned facts — and every OCC conflict arm on both paths goes through the one shared `commitWithOcc` helper (§6.1), so the two paths can't drift on how a fact is chosen or how a lost race is handled. `fanout-planner.ts` is covered by the decision-core purity lint (no store handle, clock, or RNG).
- **Two-level recovery.** A mid-region stop recovers at two granularities. **Frontier-level:** a sub-node that already committed `node_completed` is gone from the active set, so recovery re-dispatches only the unfinished sub-nodes — no re-execution of completed work, and **no barrier is needed to know it**, because each branch's cursor *is* its position in the folded active set (so an asymmetric crash — branch A deep, branch B shallow — recovers each branch independently). **Transcript-level:** an interrupted sub-node rehydrates its own thread (`node:<id>#<iter>`) and continues from where it died, exactly like a linear node's resume (an abort does not bump the iteration).
- **Pause is run-global.** There is no per-branch pause seam (and none will be built until there is demand). The operator's pause / cancel — or a budget breach detected at any branch commit — trips the run's one shared `AbortSignal`, aborting every in-flight branch; on resume each branch re-enters from its logged checkpoint. A branch that is aborted every turn (steer / operator) trips a **per-branch** abort-loop ceiling (process-local, like the linear counter — it resets on restart; the durable backstops are the per-branch watchdog timeout-retry cap and the run budget); a branch that throws halts the run as a linear node would. The supervisor's per-handler watchdog reclaims a leaked branch (one that ignores its signal) via `fact.handler_timeout_leaked`. Every terminal branch outcome bails the pool the same way (`bailOnTerminal`): a leak, a halting exit (thrown error, `timeout_exhausted`, reactive budget stop), and a halt captured after a branch commit (handler-returned, fail-closed `fanout_branch_terminal`, a budget stop on the folded totals). The bail aborts the still-in-flight branches rather than leaving them burning cost, waits for them (bounded by `leakGrace`), and commits each settled sibling's completion or `node_aborted` (and the spend of a sibling's own halt), plus the accrued spend of any still running, in the same batch as — and ahead of — the ranked terminal fact.
- **Bounded routing.** The branch set is **static per run** — materialised at parse time, never grown during dispatch — and the frontier holds at most one node per branch. So a fan-out's `routing` footprint scales with the (static) branch width, not with runtime dispatch; realistic fan-outs sit far under I6 (`routing` < 8 KB), and the column CHECK enforces it at the seed `fanout_started` append. There is no *max*-branch validator bound today (only E036's ≥2 minimum), so a pathologically wide fan-out fails its seed loudly (`PayloadTooLargeError`) rather than corrupting — a latent validator gap to close if very wide fan-outs become real, not an active risk. A hypothetical dynamic ("fork N at runtime") variant would still materialise the full branch set at plan time, never stream branches during dispatch.

Well-formedness is checked at parse time (E036–E045): ≥2 distinct branch entries, disjoint closures (E044) each reaching the join (E039), branch nodes are read-class `llm` (E041 / E042 — no write tools, no nested `parallel` via E040, no explicit `thread` via E043), the join is a defined step (E038), and the serialized branch list fits the seed fact's event-payload budget (E045 — `fact.fanout_started` embeds it whole under the 4 KiB cap). The per-branch values the join reads are typed `outputs:` (§3.8), so the join's `${{ outputs.<branch>.<field> }}` reads fail closed when a branch never populated them. See `packages/daemon/src/fanout.ts` (`runFanout`) and [`docs/proposals/archive/fan-out-nodes.md`](proposals/archive/fan-out-nodes.md).

---

### Credential storage

Built-in pi-ai provider credentials (api_key + OAuth tokens) live in
the `provider_credentials` table on the global store
(`~/.fragua/fragua.db`). The store is the only credential coordination
surface: the harness daemon, `fragua serve`, and `fragua providers`
share one view of which providers are credentialed, and OAuth refresh
is last-writer-wins under SQLite WAL rather than file-locked. Keys
are stored verbatim — no `!cmd` / env-var resolution anywhere in the
credential path.

### Custom-provider config storage

Custom-provider definitions (Ollama, vLLM, LM Studio, corporate
proxies, plus any built-in-provider overrides) live in the
`provider_config` table on the same global store. One row per
provider id; the JSON `config` blob carries the `ProviderConfigSchema`
body (`baseUrl`, `headers`, `compat`, `models`, `modelOverrides`)
minus the `apiKey` field — credentials always go through
`provider_credentials`. `ModelRegistry.loadCustomModels` validates each row on read
(TypeBox `Value.Check`); one corrupt row is skipped (surfaced via
`registry.getError()`) without poisoning sibling providers. The
`!cmd` / env-var resolver that previously backed the `apiKey` field
and header values (`packages/agent/src/credentials/resolve-config-value.ts`)
is deleted entirely; secrets that previously rode through that shim
live in `provider_credentials` plus `authHeader: true` instead. 

## 7. Web server

The server is a Hono HTTP + SSE surface **for the Web UI only** (the CLI is a direct store-client). Enqueue is `POST /runs`: it validates the body's typed `inputs` against the workflow's `inputs:` block (400 `invalid_inputs` on a missing required input or out-of-range choice), its `routing` against the enqueue allow-list (400 `invalid_routing`), and its `priority` (400 `invalid_priority` unless a safe integer), preflights provider-credential availability (400 `provider_unavailable`) and queued-run backpressure (429 `queue_full` with `Retry-After`, running runs bounded separately by the daemon's `maxConcurrentRuns`), then enqueues through the intent plane (`plane.buildEnqueue` → `commitEnqueue`, which coerces + folds `inputs` into `routing.inputs`) — adapters never call `store.enqueueRun` directly, since the plane is the single write surface the server, CLI, and schedule dispatcher share. The control-plane verbs are thin intent-writers — one POST per `intent.*` (`steer` / `pause` / `cancel` / `human` / `resume` / `unquarantine` / `priority` / `budget` / `max_retries` / `goal_gate` / `max_loops`), with bodies and effects tabulated in §3 and SPEC §3.5. Post-terminal `accept` / `discard` append operator-action intents the daemon folds, returning `{seq}` on success and surfacing state-gate refusals as 4xx (404 not_found · 409 not_terminal / not_in_inbox / discarded / no_worktree, etc.). Beyond that: read endpoints (`/events`, `/messages`, `/steps` as JSON, and `/stream` — the SSE that polls `events WHERE seq > cursor` and writes each frame with the type inside the JSON payload so the browser dispatches via one `message` listener), schedule CRUD (each mutation lands a `intent.schedule_*` audit row on `daemon_events`; bad interval/overlap → 400), skill discovery (read-only filesystem re-walks keyed by `base64url(skill_dir)`), and worktree-snapshot git reads (pure object-database `ls-tree` / `show` / `diff`, no checkouts). See `packages/server/src/`.

**Enqueue routing allow-list.** `EnqueueInput.routing` seeds the run's genesis routing, so `buildEnqueue` treats it as an operator surface, not a passthrough. `validateEnqueueRouting` (in `packages/core/src/routing.ts`, over `ENQUEUE_ROUTING_ALLOWLIST`, the single source) accepts only the ceilings the control-plane verbs can also raise: `budget_override.{run,node}.{cost,tokens}` and `max_goal_gate_retries_override` (positive finite numbers) and `max_retries_override.<nodeId>` (non-negative integer), each also type-checked by `validateRoutingPatch`. It refuses `inputs` (`routing_inputs_forbidden`: inputs enter only through the typed `inputs` field), and every other key (`routing_key_not_allowed`), including engine-owned state: `start_node` would let a caller skip nodes, `goal_gates.*` would pre-satisfy a gate, and `internal.*` / `graph.*` / `priority` are folded by the engine. Failures come back as a typed `{ ok: false, code: "invalid_routing", routingErrors }` (or `code: "invalid_priority"`) before any store write; the CLI and schedule dispatcher pass no routing.

No IPC. No daemon dependency for reads or intent writes. Polling is the whole story.

---

## 8. Queue fairness

**Rule.** Within a priority tier, FIFO on `ready_at`. `ready_at` is reset to `now()` on every transition INTO `queued` (initial enqueue, HITL wake, crash requeue, unquarantine-retry). Ties break by `run_id` (deterministic, seeded by ULID-like ordering). The claim query orders by `priority DESC, ready_at ASC, run_id ASC`; the SQL index (`idx_run_state_queue`) covers only the first two columns — `run_id ASC` is the tiebreaker in the ORDER BY clause, not in the index.

**Why this over alternatives:**

| Strategy | Behavior | Why rejected |
|---|---|---|
| Preserve original `enqueued_at` on resume | Long-paused runs jump to front on wake | Starves new submissions |
| Priority boost on HITL wake | Interactive runs preempt batch | Priority inversion; hogging |
| Round-robin per workflow | Fair across workflows | Complex; unclear within-workflow |
| **FIFO on `ready_at`** | Everyone queues fresh on transition | Simple; predictable; no starvation at single-machine scale |

**Scenario — N priority-10 runs wake from HITL simultaneously:**
SQLite serializes the N `intent.human_input` commits; each human-resume transaction sets `ready_at = now()` inside the same txn. Even at ms-level clustering, SQL commit order gives each a distinct `ready_at`; ties break by `run_id`. The claim query (`priority DESC, ready_at ASC, run_id ASC`) pops them deterministically in commit order. No thundering herd.

**Not starvation-free in theory:** a relentless priority-11 stream starves priority-10. That's priority's point. If workflow-level fairness becomes a need, add `workflow_max_concurrent` per workflow (cheap partial-index count). Not needed day 1.

**Observability:**
- Derive `wait_time_ms = now() - ready_at` at read time; expose in UI.
- `intent.priority_adjusted` is the operator escape hatch if something starves.

**Edge — operator cancel mid-resume:**
Human-wake (`intent.human_input`) and `intent.cancel_requested` can arrive in either order. Both are intents, both non-OCC, both processed by the daemon supervisor's fold. The fold prioritizes `cancel` deterministically: if both present, run becomes `cancelled` regardless of order. Documented in fold semantics.

---

## 9. Size bounds

| Name | Value | Enforced by |
|---|---|---|
| `MAX_EVENT_PAYLOAD_BYTES` | 4096 | `events.payload CHECK (length(...) < N)` + store pre-check (`s.length >= N`) |
| `MAX_ROUTING_BYTES` | 8192 | `run_state.routing CHECK (length(...) < N)` + store pre-check |
| `MAX_BLOB_BYTES` | 16 * 1024 * 1024 | Store module; throws `ArtifactTooLargeError` (gated on `Uint8Array.byteLength > N`) |
| `MAX_MESSAGE_CONTENT_BYTES` | 1024 * 1024 | `messages.content CHECK (length(...) < N)` + store pre-check throws `MessageTooLargeError` |
| `MAX_PREVIEW_CHARS` | 512 | Handler convention |
| `FACT_TEXT_MAX_BYTES` | 2048 | `clipPayloadText` (`@fragua/core`) — measured on the JSON-escaped UTF-8 form, cut on a code-point boundary, ` … [clipped N bytes]` marker. Applied to every free-text fact field the daemon copies from an error: `run_paused.errorMessage` (provider error / payment required / provider retry), `run_terminated.detail` (handler halt, `failureReason`, thrown-error halt, executor crash, worktree provision failure; parse errors use a 300-byte budget), and `daemon.worktree_provisioned.errorDetail` |

**Limit semantics:** for the four `<` CHECKs, the largest value that lands
successfully is `N - 1`; the constant is the *first rejected size*. Pre-flight
checks use the same `>=` shape, so JS code and SQL agree on rejection
threshold. `MAX_BLOB_BYTES` is the only inclusive cap (`> N` rejects).

**Unit caveat:** JS `string.length` is UTF-16 code units; SQLite `length()`
on TEXT is Unicode code-point count. They agree on BMP characters and diverge
by up to 2× on surrogate-pair-heavy content. The pre-flight check is the
binding constraint in practice — it runs first and is stricter for non-BMP
content. `MAX_BLOB_BYTES` is the only honest-bytes constant.
| `MAX_CONCURRENT_RUNS` | 8 (configurable) | `claimNextRun` |
| `LOCK_TTL_MS` | 30000 | Daemon lock reclaim |
| `HEARTBEAT_INTERVAL_MS` | 5000 | Supervisor fiber |
| `SUPERVISOR_TICK_MS` | 50 | Supervisor fiber |
| `SSE_POLL_MS` | 100 | Web SSE handler |
| `LEAK_GRACE_MS` | 30000 | Hard timeout grace |
| `ABORT_LOOP_CEILING` | 5 | Executor → `fact.run_paused{reason:"abort_loop"}` (operator-resumable per Stage 3) |
| `MAX_LOOPS` | 1000 (configurable via `ExecutorOpts.maxLoops`; per-run override via `intent.max_loops_adjusted`) | Executor → `fact.run_paused{reason:"max_loops"}` (operator-resumable per Stage 3) |

---

## 10. Property-test matrix

Harness: `fast-check` with seed-reproducible runs. Clock injected. SQLite in-memory or tmp-file.

| # | Invariant | Generator | Assertion |
|---|---|---|---|
| P1 | Seq monotonic & contiguous per run | N fibers × K writes | `events.seq = 1..NK` contiguous; `run_state.next_seq` matches |
| P2 | OCC correctness | K fibers racing `appendFact(v=N)` | Exactly one succeeds; K-1 `ConcurrencyError` |
| P3 | Intent never lost | Intents interleaved with aborts | All submitted intents in `getEvents` |
| P4 | Projection = fold | Random event sequences | `getState` ≡ `events.reduce(reducer)` |
| P5 | Crash recovery requeue | Kill at random SQL boundary | Startup sweep requeues all `running`; no half-applied txn |
| P6 | Orphan quarantine | Kill between `intent` and `done` | Startup → run `quarantined`; no re-run |
| P7 | Unquarantine retry | `intent.unquarantine:retry` | Run resumes; tool re-executes with same `idempotencyKey` |
| P8 | Mid-flight abort → replay | Abort at random await points | `fact.node_aborted` present; next turn converges; external tool count ≤ 1 per `idempotencyKey` |
| P9 | Daemon singleton | Start two daemons | Second exits non-zero; lock unchanged |
| P10 | Concurrency bound | Enqueue 100 runs, `MAX=4` | `COUNT(status='running') ≤ 4` at every snapshot |
| P11 | HITL durability | Pause → kill → restart → input | Progresses from exact stop point |
| P12 | Event payload bound | 5KB payload attempt | Throws; no insert |
| P13 | Routing bound | 10KB routing attempt | Throws; projection unchanged |
| P14 | Blob dedup | Identical content twice | Single `blobs` row; two `artifacts` |
| P15 | Artifact loop scoping | Same node, 3 iterations, same key | 3 distinct `artifacts` rows; no PK violation |
| P16 | Blob GC | Delete run; sweep | Orphan blobs removed; shared blobs retained |
| P17 | Version-mismatch refusal | Resume with out-of-range pin | `RUN_PAUSED { reason: "engine_incompatible", pinnedVersion, supportedMin, supportedMax }` — recoverable, status `paused`; arm (too-new/too-old) inferred from the payload window |
| P18 | Zombie daemon commit | Force-acquire; original commits | Commit fails (OCC or lock check); original exits |
| P19 | SSE replay | Reconnect with `Last-Event-ID=N` | Receives `seq > N` in order |
| P20 | Abort loop ceiling | K>5 consecutive aborts, no progress | `fact.run_paused{reason:"abort_loop"}` (operator-resumable per Stage 3) |
| P21 | Queue fairness | N priority-10 HITL wakes | Claim order = commit order of `intent.human_input` |
| P22 | Cascade delete | Delete run_state row | events/messages/artifacts for that run all gone; blobs unchanged |
| P23 | STRICT enforcement | Insert string into integer column | Throws; no row inserted |
| P24 | Claim atomicity | K fibers racing `claimNextRun` | Each popped run claimed by exactly one fiber |
| P25 | Pre-commit recorder durability | `recordIntent` then no `recordDone` (simulated hard crash) | Intent fact in `events` before recorder returns; sweep quarantines without a matching done having ever existed |
| P26 | Artifact replay safety | Same-scope `putArtifact` calls with identical / differing content | Identical → no-op (existing ref); differing → `ArtifactCollisionError` unless `{ replace: true }`; only one row per scope |
| P27 | Intent fold truth table | Random batches of intents × all `RunStatus` values | Cancel always wins if present; pause coexists with steer/human as `shouldPauseAfterDispatch`; multi-instance human/priority last-wins; every intent ends up applied or in `dropped`; per-state preconditions enforced. See [`docs/intent-fold.md`](./intent-fold.md) |
| P28 | Fan-out replay-equivalence | ≥3 `parallel` branches, randomized per-branch settle latencies | `deriveRunState(log) ≡ live` under every commit interleaving; each branch runs once; `fanout_joined` exactly once |
| P29 | Fan-out crash recovery | Crash mid-region with asymmetric branch depth (A deep, B shallow) | Only uncommitted sub-nodes re-dispatch; a completed sub-node never re-runs; the region converges (no barrier required to re-derive per-branch cursors) |
| P30 | OCC on the fan-out seams | OCC storm on `fanout_started` / branch `node_completed`+`dispatch_started` / `fanout_joined` | Region still joins exactly once; P4 holds throughout; a status-stop never mis-counts as OCC |
| P31 | Per-branch liveness | A branch hangs / leaks / aborts every turn beside healthy siblings | Leak → `handler_timeout_leaked` + halt; abort-loop → per-branch `run_paused{abort_loop}` naming the branch; a fast branch commits without waiting on a slow one; an early bail aborts the in-flight pool |
| P32 | Fan-out frontier isolation | Populated `internal.active_nodes` × every fact type | Only `fanout_started` / `dispatch_started` / branch `node_completed` / `fanout_joined` may change the frontier; every other fact leaves it byte-identical; `applyFact` never mutates its input state (the routing shallow copy is load-bearing) |

The driven crash-replay and fault-injection (OCC-storm) harnesses generate `type: parallel` graphs alongside the linear spine, so P4 / P5 / P8 are exercised over fan-out, not just sequential runs.

---

## 11. Module layout

Dependency direction: `web → server → store ← daemon → core ← agent`. `store` is the SQLite event store (schema + pragmas + migrations + reducers + startup sweep); `core` holds the pure types, YAML parser, handler contract, engine reducers, and the shared write plane (`intent-plane`) + read plane (`read-plane`) both the server and CLI route through; `daemon` is the executor + supervisor + provisioner + recorder; `agent` is the pi-ai LLM backend and bridges; `workspace` provides the `ExecutionEnvironment` adapters, tools, and shared accept/discard/diff git; `server` is the Hono HTTP + SSE surface for the Web UI; `web` is the React dashboard (the only HTTP client); `cli` is a direct store-client (no HTTP). The authoritative per-package breakdown — entry points and what lives where — is the "Codebase map" table in [`AGENTS.md`](../AGENTS.md).


---

## 12. Deferred decisions

- **Blob encryption** for secret-bearing outputs — single-user local; deferred.
- **Cross-machine deployment** — single-machine by design (SPEC §5). `IEventStore` is synchronous (matches `bun:sqlite`); a shared/Postgres backing is inherently async, so it would require async-ifying the interface and every callsite. The §4 surface segregation removes one blocker (a backing can vary per surface) but not this one — the synchronous interface remains the binding constraint, so a shared instance is structurally foreclosed today, not a clean drop-in.
- **Retention policies** per workflow — manual `fragua prune` until demand.
- **Blob streaming** for >16MB — handler must chunk; revisit on real use case.
- **Auto-migration across schema bumps** — `migrate()` creates the baseline on a fresh DB and walks an existing store forward through the `SCHEMA_MIGRATIONS` step-delta map (`packages/store/src/migrations.ts`, keyed by target version) up to CURRENT; a store newer than the binary is refused. Each step carries an optional `down` inverse, so a downgrade is available as an explicit, backed-up operator action (`fragua db migrate --to <lower>` → `migrateTo`), never automatic.
- **Workflow hot-reload for in-flight runs** — not planned; `workflow_sha` pinned.
- **Per-workflow concurrency caps** — add when needed; easy via partial-index counts.

### 12.1 Handler coverage

Five handler kinds dispatch end-to-end through `auto-dispatcher.ts`:
`start`, `exit`, `llm`, `human`, `tool`. The pure reducers
behind them (`retry-policy.ts`, `edge-selection.ts`,
`external-call.ts`) are property-tested.

Read-only enforcement on review/observer nodes is structural at three
layers: (a) `ctx.tools` is narrowed via `ToolRegistry.select` before
the `HandlerContext` is built; (b) the llm backend re-applies
`select(...)` on its workspace registry before handing tools to pi-ai;
(c) `ctx.env` is wrapped in a read-only proxy when no mutating tool
(`bash` / `write` / `edit`) is visible, so `env.writeFile` /
`env.exec` throw `ReadOnlyEnvError` even for handlers that bypass the
tool registry.

Known gaps in coverage live as proposals in [`proposals/`](./proposals/) — see [`proposals/README.md`](./proposals/README.md) for the index.

---

## 13. Risks ranked

1. **Handler discipline drift** — #1 long-term risk. Structural lint + review gate mandatory. A single handler ignoring `AbortSignal` breaks invariants.
2. **Provider without idempotency support** — any external tool that can't accept a dedup key cannot be made safe; operator review is the only line of defense. Tag loudly.
3. **SQLite write throughput ceiling** — unknown until measured. Counter-based seq (1.5) + BEGIN IMMEDIATE + STRICT + partial indexes should be comfortable below 1000 writes/sec. Measure in M6.
4. **LLM provider abort leakage** — real and uncontrollable; `Promise.race` bounds; `handler_timeout_leaked` records truth.
5. **Mid-flight external tool double-execution** — provider idempotency keys + quarantine close the window; relies on (2).
6. **Schema drift for long-paused runs** — refusing to resume is safe but operationally annoying; acceptable v1.

---

## 14. What this architecture buys

- **One coordination surface.** All races resolve in SQLite; nothing in the filesystem; no unix sockets.
- **Zero-cost pause snapshots.** Projection always current; pausing = emitting an event.
- **Deterministic property tests.** Seed-reproducible across the full coordination seam.
- **Web works daemon-down.** Reads + intent writes never block on daemon availability.
- **Content-addressed blobs.** Deduplication, loop-safe replay, clean GC.
- **Orphan side effects are caught, not masked.** Quarantine + idempotency keys = at-most-once jointly with provider.
- **Fair, predictable queueing.** `ready_at` FIFO; no hidden scheduler rules.
- **Auditable.** Every state transition is a durable event; `events` table is system memory.
