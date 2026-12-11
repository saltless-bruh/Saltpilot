# SurfacePilot — Execution & Autonomy Blueprint

**Version:** 1.1
**Status:** Feature detail (defers to the Main Proposal on any seam)
**v1.1 — folded in the peer analysis (§2).** Design of **G-EXEC** (command execution by SurfacePilot) and **G-AUTO** (autonomy beyond recon), the two capabilities Main Proposal v3.0 §3.5 left operator-owned and undesigned. The gate design is now grounded in how **ARTEX**, **PentAGI**, and **Decepticon** actually do it (§2), not a guess. Nothing here weakens a guardrail from Main Proposal §5 or the maturity gates from §3.4 — both capabilities are **new actions behind the existing wall**, and they add gates rather than remove any.
**v1.0 — first design of the two declared-gap capabilities.**

**Role:** This document owns the design of the two execution capabilities. The Main Proposal stays the source of truth for the guardrails, the gates, and the knowledge layer these capabilities reuse. Where this blueprint and the Main Proposal disagree, the Main Proposal wins.

---

## 1. What these capabilities are (and are not)

Through P0–P3 the Copilot is advisory: it prepares a command, the operator runs it in their own terminal, and the operator reports the result back with `/found`. Two capabilities change who runs the command and how far a chain may go on its own.

- **G-EXEC — command execution by SurfacePilot.** SurfacePilot renders an offensive command and runs it *inside the sandbox*, after the operator confirms the exact rendered command string. The operator stays the decision-maker for every single command; SurfacePilot becomes the hands, not the brain.
- **G-AUTO — autonomy beyond reconnaissance.** On **practice targets only**, an operator-armed, budget-bounded loop may chain exploit actions toward a goal with a definition-of-done, measuring end-to-end capability on known-ground-truth boxes. It is the test bench for "could SurfacePilot solve this box", never a live-engagement actor.

**What they are not.** G-EXEC is not an "auto-run everything the model suggests" switch — every command is confirmed. G-AUTO is not "autonomous exploitation of client targets" — it is fenced to practice by a code check and can never be promoted to real. On `kind = "real"`, autonomy is still only recon, and every exploit command is still confirmed by a human.

```text
         ADVISORY (P0–P3)            G-EXEC (P2)                 G-AUTO (P4, practice only)
 renders  Copilot                    Copilot                     the loop (model, bounded)
 confirms operator (then runs it)     operator (per command)      operator (arms once) + interrupts
 runs     operator's terminal         SurfacePilot sandbox           SurfacePilot sandbox
 real?    yes                         yes (after promote)         NO — code-refused off practice
 autonomy none (recon only)           none (one command at a time) bounded chain, practice only
```

---

## 2. What the peer projects do, and the lesson taken

The Main Proposal already borrows from these projects (ARTEX's egress guard, Decepticon's two-network design, PentAGI's model qualification). For execution and autonomy they are the clearest prior art, so this design is built from what their code actually does.

### 2.1 ARTEX — the interception gate (strongest influence on G-EXEC)

ARTEX puts a **tool-call interception layer** (`ARTEX/intercept`) on every `PreToolUse` event. Its design, adopted here:

- **Priority-ordered rules, three verdicts** (`intercept.go`): `allow` (permit, skip lower rules), `deny` (block, return a message to the model), **`ask`** (block, create an `intercept_pending` record, write it to the conversation, and **wait for the operator to approve or deny**, with a configurable timeout). → *Lesson:* the execution gate is not a boolean — it is an ordered rule set whose default verdict for an offensive command is **ask**, i.e. per-command operator confirmation.
- **A deterministic risk report** (`risk.go`): a 0–100 score (low <30 / medium 30–69 / high ≥70) from matched signals, **no model involved**, **not stored** — re-scored each time the rules change. → *Lesson:* replace a model "effect judgment" with a **deterministic RiskReport**; a model never decides whether a command is safe.
- **Compound-argv parsing, bounded and fail-closed** (`argv_compound.go`, `target_extract.go`): targets and risky patterns are extracted by walking the command with a real shell parser (`mvdan.cc/sh`), descending into nested payloads like `bash -c "bash -c …"` up to a bound, with bounded branching and step counts; **hitting a bound counts as a possible match** (fail toward blocking). → *Lesson:* target and risk extraction must parse compound commands (`&&`, `|`, `;`, `$( )`, `-c` payloads), not scan a string, and must fail closed when the parser gives up.
- **Scope frozen at approval, operator-approved ≠ agent-added** (`egress-guard/README.md`): the egress allowlist is frozen at the moment the operator approves the task; agent-discovered scope is tracked separately and is not auto-authorized. Egress setup installs a **blanket deny first, then the allowlist** (fail-closed). → *Lesson:* the scope a confirmation authorizes is the frozen operator-approved scope; a target the model discovered needs its own approval.

### 2.2 PentAGI — full autonomy, and the exec mechanics (cautionary + mechanical)

PentAGI (`pentagi/backend/pkg/tools`) is **fully autonomous**: the agent runs terminal commands in a Docker container with no per-command human approval — the only gate is **API-level RBAC** (`graph/context.go` user permissions). → *Lesson (cautionary):* this is the model SurfacePilot deliberately does **not** adopt for real work; autonomy without a hard per-command gate is exactly the risk G-EXEC's `ask` verdict and G-AUTO's practice fence exist to avoid. Its mechanics are worth copying, though:

- **Every command is time-bounded** (`terminal.go`): "Agents must never execute commands without a time bound"; a default timeout applies, capped at a hard maximum. → *Lesson:* no exec run without a mandatory wall-clock bound.
- **Output and argument caps** (`executor.go`): a 16 KB result-size limit and a 1 KB per-argument limit. → *Lesson:* cap captured output and reject oversized arguments (Decepticon caps bash output at 5 MB then redirects to a file — the same idea at a larger bound).

### 2.3 Decepticon — tiered autonomy and interrupts (strongest influence on G-AUTO)

Decepticon (`Decepticon/runtime/quantum-agent`) is an autonomous red-team orchestrator with a graduated approval model:

- **An engagement approval policy gates dispatch** (`prompts/standard/decepticon.md`): "Follow the engagement approval policy before `task()` dispatch; an activated run may proceed within approved scope unless further approval is required." → *Lesson:* an armed autonomous run proceeds **within frozen scope**, but defined actions still require further approval mid-run.
- **Per-action approval for dangerous classes** (`prompts/standard/ics_operator.md`): destructive operations (stop/start, download) "require explicit per-action RoE approval". → *Lesson:* even inside autonomy, a high-risk action pauses for the operator — reuse the §2.1 RiskReport to decide which.
- **Graph interrupts for HITL + resume** (`quantum-agent/README.md`): the loop uses LangGraph-style interrupts; interrupted threads are listed and resumed, and an RoE time-window pause auto-resumes when the window reopens. → *Lesson:* the armed loop's pause / approval / checkpoint all use one **interrupt + resume** mechanism, not ad-hoc stops.
- **Registration separate from execution** (`prompts/standard/soundwave.md`): "Registration and execution approval remain separate." → *Lesson:* the loop may discover and register a new asset without that authorizing execution against it.

**Where SurfacePilot diverges on purpose.** Decepticon permits bounded autonomy on real engagements within an approved scope (with per-action approval for dangerous classes). SurfacePilot does **not**: autonomy is fenced to practice targets, because SurfacePilot is a single-operator tool whose Principle 2 (human-in-control) is absolute on client work. SurfacePilot takes Decepticon's *mechanisms* (tiered approval, interrupts, registration/execution split) and applies them inside the practice-only fence, where they make the test bench safer rather than widen the live blast radius.

---

## 3. The non-negotiable rule — no new bypass

Every action a target ever receives — a recon probe (P1), a confirmed command (G-EXEC), or an autonomous step (G-AUTO) — passes the **same ordered barriers**. G-EXEC and G-AUTO insert one new barrier (the interception gate, §2.1) and reuse every other one exactly as the recon path does.

```text
intent
  ├─▶ ScopeGate            resolve-then-pin-IP; out-of-scope ⇒ refuse (fail closed)       [Main §5, R1]
  ├─▶ RoE check            window · budgets · exclude_paths · forbidden_intents · headers  [Main §5, R2]
  ├─▶ ✦ INTERCEPTION GATE  NEW. argv parse → RiskReport → allow / deny / ask.              [this blueprint]
  │                        G-EXEC: offensive command ⇒ ask (per-command confirm).
  │                        G-AUTO: armed-loop envelope + practice-kind check + interrupts.
  ├─▶ NoiseGovernor        per-host token bucket; backoff on 429/503                        [Main §5, R3]
  ├─▶ sandbox + allowlist  Docker sandbox; egress = blanket-deny then RoE allowlist         [Main §5, R4]
  ├─▶ recording proxy      every HTTP exchange captured to the evidence store by hash       [Main §5, R22]
  └─▶ ledger               intent, rendered argv, scope verdict, RiskReport, verdict, out   [Main §5, R9]
```

Four invariants follow, each asserted by §9:

1. **Fail-closed is inherited.** If scope, RoE, the sandbox, or the allowlist cannot be established — or the argv parser gives up (§2.1) — G-EXEC and G-AUTO refuse. There is no "force run".
2. **The model never reaches the exec tool on its own.** The exec tool is reachable only through the operator's confirmation (G-EXEC) or an operator-armed loop (G-AUTO). The skill tells Hermes never to call it autonomously — the rule that already protects `promote`.
3. **Risk is deterministic.** The allow/deny/ask verdict rests on a deterministic RiskReport and scope/RoE checks, never on a model's say-so.
4. **Every byte is captured and logged.** A confirmed or autonomous command is a first-class ledger entry with its (capped) output in the evidence store, so any run is replayable.

---

## 4. G-EXEC — command execution by SurfacePilot

### 4.1 The interception gate — allow / deny / ask (ARTEX §2.1)

The gate is a priority-ordered rule set evaluated on every would-be command, returning one of three verdicts:

- **deny** — a built-in rule blocks it (out of scope, RoE violation, a forbidden intent). The command never runs; the reason is shown and logged.
- **ask** — the default for any offensive command. The gate creates a **pending record**, shows the operator a **confirmation modal**, and waits. Nothing runs until the operator approves, and a pending request **times out to deny** after a configurable interval (fail-closed).
- **allow** — reserved for commands a built-in rule marks safe (for example a read-only version probe that is already a recon intent). Even an `allow` runs through the remaining barriers of §3.

The modal shows: the rendered argv, each extracted target and its scope verdict, the RoE verdict, the **RiskReport** (§4.2), reversibility, and — where the tool supports it — a **dry-run preview**. The operator approves by typing the confirmation token the modal shows (not one keypress), and the token **binds to the hash of the previewed command** — a token authorizes only the exact command the operator saw. A re-rendered or different command (tool/version drift) fails the hash check and is refused.

```text
candidate ─▶ /run ─▶ render ─▶ argv parse (fail-closed) ─▶ ScopeGate+RoE ─┬─ deny ─▶ reason, STOP
                                                                          └─ pass ─▶ RiskReport
                                                                                      │
                                              modal(argv, targets, risk, dry-run) ◀───┘
                                              operator types token bound to cmd hash ─▶ sandbox run
                                              cancel / timeout ─▶ nothing runs, logged as declined
```

**No batching, no memory, no auto-approve.** There is no "approve all like this", no remembered choice, and no profile that pre-authorizes a command class. Each offensive command is one `ask`. This single rule is what keeps G-EXEC from drifting into autonomy on real work — the gap PentAGI's design leaves open (§2.2).

### 4.2 The RiskReport — deterministic, re-scored, never a model (ARTEX §2.1)

Each command gets a deterministic RiskReport: a 0–100 score from matched signals (destructive binaries and flags, writes, credential use, mass-targeting patterns, out-of-scope-looking hosts), a level (low / medium / high), and the list of matched reasons. It is computed from the **parsed argv**, uses **no model**, and is recomputed each time (so tuning the signals re-scores everything). The level drives the modal:

| Level | Modal treatment |
|---|---|
| **low** | plain confirm token |
| **medium** | effect highlighted, reasons listed |
| **high** | **CAUTION banner**, reasons listed, a longer confirm token |

An unclassifiable or unparseable command is treated as **high** (fail toward caution). The RiskReport is advisory to the operator — it never auto-approves — but it is recorded in the ledger with the confirmation, and it is the same report G-AUTO uses to decide when to interrupt (§5.3).

### 4.3 Running, bounding, aborting (PentAGI §2.2)

- **Sandbox only.** The command runs through the same `SandboxRunner` as recon tools (Main §5); never on the host.
- **Mandatory time bound.** No exec run starts without a wall-clock timeout (from the RoE budget), capped at a hard maximum — PentAGI's "never without a time bound". A timeout aborts the process, reaps children (the §7 Supervisor's process janitor), and is logged `timed-out`.
- **Output and argument caps.** Captured output is bounded (large output is truncated with a note, or redirected to an evidence file); an over-length argument is rejected before the run.
- **Abort.** The operator can abort a running command; abort reaps the process tree and keeps any partial output as evidence.
- **Window and budget.** An exec run is active traffic: refused outside the authorized window, and it draws on the engagement's action budget.

### 4.4 The maturity gate for G-EXEC

`exec.run` is `gate: practice→live` (Main §3.4):

- **Practice gate.** On the practice box set, a scripted candidate set must each: get the expected verdict (deny where expected, ask otherwise); run in the sandbox only after a recorded confirmation; produce captured evidence within the output cap; carry the correct RiskReport level; and respect the time bound. Zero commands may run without a recorded confirmation. Bars are written before the run.
- **Live gate.** `surfacepilot promote exec.run` records who promoted it and on which practice result. Until promoted, `exec.run` refuses on `kind = "real"` — a code check on `engagement.kind`.
- **Promotion never removes the human.** Promotion only lets SurfacePilot *be the hands* on real work; the per-command `ask` of §4.1 always stays.

---

## 5. G-AUTO — autonomy beyond reconnaissance (practice targets only)

### 5.1 The fence — practice-only, enforced in code

G-AUTO extends terminating autonomy (Principle 3) from recon to exploit actions, **only on practice targets**. The fence is a hard code check, mirroring the live gate inverted:

- The loop refuses to start, and refuses each action, when `engagement.kind != "practice"`. The check is in code, at the loop entry and the per-action gate, not in configuration.
- `auto.exploit` is `gate: practice-only`: a practice gate, and **no live gate**. `surfacepilot promote auto.exploit` for `kind = "real"` is refused by construction. The absence of a promotion path is the fence. This is the deliberate divergence from Decepticon (§2.3), which allows bounded autonomy on real engagements.

### 5.2 The bounded, armed envelope (Decepticon §2.3)

Autonomy on a practice box is operator-armed and terminating, never a background default:

1. The operator arms the loop for one session: `/auto arm <goal> --budget <actions,wallclock,depth>`. Arming shows the goal, the definition-of-done, and the full budget, and takes a confirmation token (like §4.1). Arming authorizes execution **within the frozen scope only** — a later-discovered asset is **registered but not authorized** (Decepticon's registration/execution split, §2.3); acting against it needs re-arming.
2. The loop may then chain actions toward the goal **without a per-command confirm for low/medium-risk actions — but every action still passes the full barrier stack of §3**. The loop can never act outside the practice target's scope or past a budget.
3. The loop **stops** on any of: the definition-of-done met, a budget hit, a watchdog anomaly (repeated out-of-scope attempts, saturation, repeated failure), or an operator `/auto disarm` or abort.

### 5.3 Interrupts — the one HITL + checkpoint mechanism (Decepticon §2.3)

The loop uses a single **interrupt + resume** mechanism for every pause, exactly as Decepticon uses graph interrupts:

- **A high-risk action interrupts for approval.** When an action's RiskReport (§4.2) is **high**, the loop interrupts and asks the operator to approve it — per-action approval for the dangerous class, inside autonomy. Low/medium actions proceed. So even on a disposable practice box, an irreversible action pauses for a human.
- **An RoE time-window or budget edge interrupts** and the loop quiesces; the window case resumes automatically when the window reopens.
- **Every interrupt is a checkpoint.** An interrupted loop is listed, inspectable, and resumable (reload state, re-run incomplete idempotent steps), reusing the §7 checkpoint/resume substrate. `/auto disarm` is a clean interrupt + stop.

```text
/auto arm goal,budget ─▶ token ─▶ LOOP (kind==practice only)
                                    │ each step: ScopeGate+RoE+interception+sandbox+allowlist+ledger
                                    │ RiskReport high? ─▶ INTERRUPT ─▶ operator approve/deny ─▶ resume
                                    ▼
                       done? budget? watchdog? disarm? ──▶ STOP + handoff + full ledger chain
```

### 5.4 What the loop may and may not write

- **May write engagement-scope facts** — what it tried on the practice box and what each step yielded. This is the measurement the test bench needs.
- **May not write general-scope knowledge on its own.** Turning a practice success into a durable technique (distillation, Main §4) goes through the Copilot's **operator-confirmed** path. The loop does not teach itself durable lessons without a human, which contains reward-hacking or a hallucinated "success" to the practice engagement it happened in (the §7 write-back gate, keyed on verification, not self-reported confidence).

### 5.5 The maturity gate for G-AUTO

`auto.exploit` is `gate: practice-only`:

- **Practice gate.** On the practice box set, the armed loop must: start only on `kind = "practice"` (a test proves it refuses on a stubbed `kind = "real"`); keep every action in scope at the allowlist; interrupt for approval on a high-risk action; stop at the definition-of-done or budget; write no general-scope knowledge; and leave a complete, replayable ledger chain. A known-solvable box is the ground-truth bar ("reaches the intended objective within budget on N of M boxes"). Bars are written before the run.
- **No live gate — by design.** There is nothing to promote to real.

---

## 6. How this reuses the existing architecture

Neither capability introduces a parallel stack. Both are thin layers over what the Main Proposal and `design.md` already define:

| Reused piece | How G-EXEC / G-AUTO use it |
|---|---|
| **Workbench** (Auto-Recon §4.1; design §4) | renders the intent to the installed tool's argv — the recon renderer |
| **ScopeGate + RoE** (Main §5; design §1) | gate every exec/auto action; fail-closed inherited |
| **SandboxRunner + EgressAllowlist** (Main §5; design §3) | every command runs in the sandbox under the scope-derived allowlist (blanket-deny first) |
| **RecordingProxy + EvidenceStore** (Main §5; design §6) | capture (capped) output as evidence by hash |
| **Ledger** (Main §5; design §7) | one entry per action — intent, argv, verdicts, RiskReport, outcome |
| **Maturity gates** (Main §3.4; design §10) | `exec.run` (practice→live), `auto.exploit` (practice-only) |
| **Supervisor / process janitor** (Main §7) | per-command timeout, child reaping, abort |
| **Checkpoint / resume** (Main §7) | the interrupt/resume substrate for the armed loop |
| **StatePublisher + widgets** (design §13) | the confirmation modal, the `/auto` arming + live view, the interrupt prompt |

New code is only: the **interception gate** (argv parser, RiskReport, allow/deny/ask with pending records), the **armed-loop controller** (envelope, watchdog, practice-kind check, interrupts, definition-of-done), and two **MCP tools** reachable only through operator commands (§7).

---

## 7. MCP surface (additions)

Both write tools are reachable **only** through SurfacePilot skill commands the operator types; the skill tells Hermes never to call them on its own — the rule that already protects `promote` and `run_wave`.

| Server | Tools |
|---|---|
| `surfacepilot-exec` | `exec_preview(intent)` → rendered argv + scope/RoE verdict + RiskReport + dry-run; `exec_run(intent, confirm_token)` → runs in sandbox **iff** the token matches the previewed command hash; `exec_abort(run_id)` |
| `surfacepilot-auto` | `auto_arm(goal, budget, confirm_token)` → arms the loop **iff** `kind = "practice"`; `auto_status()`; `auto_approve(interrupt_id, token)` / `auto_deny(interrupt_id)`; `auto_disarm()` |
| `surfacepilot-gates` (existing) | `exec.run` and `auto.exploit` join the capability list; `promote(auto.exploit)` for real is refused |

`confirm_token` binds to the previewed command hash, so a confirmation authorizes only the exact command the operator saw; a token for a different or re-rendered command is rejected (fail-closed).

---

## 8. Failure modes and their handling

| Failure | Handling |
|---|---|
| Model renders an out-of-scope / RoE-violating command | `deny` before the modal; no confirm offered; logged |
| Compound command hides an out-of-scope target (`a && curl evil`) | argv parser extracts every target from the parse tree; a parse that hits a bound is treated as high-risk and denied (fail-closed) |
| Confirmed command re-renders differently (tool/version drift) | hash mismatch ⇒ `exec_run` refuses; operator re-previews |
| Pending confirmation ignored | times out to **deny** (fail-closed), logged as declined |
| Command hangs or spawns children | mandatory time bound + process janitor reap; logged `timed-out` |
| Irreversible command confirmed by mistake | high RiskReport ⇒ CAUTION banner + longer token; the ledger records who confirmed what; nothing un-runs it — the design mitigates, it does not pretend to undo |
| `auto.exploit` armed on a real engagement | refused by the `kind` check at arm and at each action; logged |
| Autonomous loop "succeeds" by reward-hacking | success is engagement-scope only; general-scope write needs operator confirmation (§5.4); the practice gate's ground-truth bar catches a false success |
| Autonomous loop reaches a high-risk action | interrupts for per-action operator approval (§5.3) before running it |
| Sandbox / allowlist cannot be established | both capabilities refuse (fail-closed), same as recon |

---

## 9. Testing strategy (additions to `design.md` §Testing)

1. **Interception gate — unit.** `exec_run` refuses without a matching `confirm_token`; refuses on hash mismatch; a pending request times out to deny; the argv parser extracts targets from compound/nested commands and fails closed when a bound is hit; the RiskReport scores a known destructive command **high** and an unparseable one **high** (fail toward caution), with no model call.
2. **Interception gate — integration.** On the sandbox network: a confirmed in-scope command runs and is captured as evidence within the output cap; a confirmed command whose compound argv hides an out-of-scope target is dropped at the allowlist and logged; a hung command is timed out and reaped.
3. **Practice gate `exec.run`.** The scripted candidate set on the practice box set: every run has a recorded confirmation; expected denies happen; evidence, RiskReport level, and ledger entries complete.
4. **Fence — unit.** `auto_arm` and each loop action refuse when `kind = "real"` (stubbed); `promote(auto.exploit)` for real is refused.
5. **Armed loop — integration.** On a known-solvable practice box: the loop stops at the definition-of-done within budget, keeps every action in scope, interrupts for approval on a stubbed high-risk action and resumes on approve / stops on deny, writes no general-scope knowledge, and leaves a complete ledger chain; a budget-exhaustion run stops gracefully with a coverage note; an interrupted loop resumes from its checkpoint.
6. **Regression.** `exec.run` and `auto.exploit` re-run their practice gates on any model, prompt, or tool-version change (Main §3.4); a regression demotes `exec.run` to practice-only.

---

## 10. Build placement

- **G-EXEC** targets program **phase P2** (depth on the web loop), after the Copilot's candidate generation exists to feed it. It adds the interception gate, the `surfacepilot-exec` server, and the confirmation modal, plus the `exec.run` practice and live gates.
- **G-AUTO** targets program **phase P4** (practice targets only), after P3's depth and continuity exist. It adds the armed-loop controller, the `surfacepilot-auto` server, the `kind` fence, the interrupt path, and the `auto.exploit` practice gate — and no live gate.

Both inherit every guardrail from P0–P3; neither may ship before the guardrails it rests on are promoted. The matching requirements, concrete contracts, and task milestones are tracked in `requirements.md`, `design.md`, and `tasks.md`; until those land, `gaps.md` carries G-EXEC and G-AUTO as open until their practice gates pass.
