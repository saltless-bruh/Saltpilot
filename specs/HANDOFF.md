# SurfacePilot — Handoff: parts Claude does not build

**Status:** open · **Opened:** 2026-12-09 · **Owner of excluded parts:** the operator, or a builder the operator picks.

This file isolates the parts of the plan that Claude (the coding assistant used on this repo) does not build, so another builder can pick them up without guessing where the seam is. Everything **around** these parts — the guardrails, the fence, the gates, the scoring — is built by Claude in the normal task order and is listed here only as the contract the excluded part must plug into.

The 0-or-1 rule (`gaps.md`) still applies: an excluded part is a `0` until its builder delivers it and it passes its gate. No stub, no placeholder, no fake implementation is committed in its place — the seam is an interface (a `Protocol`) with **no implementation** in the repo until the real one arrives.

```text
                ┌──────────────────────── built by Claude ─────────────────────────┐
   operator ──▶ │ /auto arm ─▶ AutoLoop (fence) ─▶ InterceptionGate ─▶ ExecRunner  │
                │                  ▲   │ kind==practice · budget · interrupts       │
                │                  │   ▼ ledger · checkpoint · watchdog             │
                └──────────────────┼───────────────────────────────────────────────┘
                                   │  ActionSource protocol (the seam)
                ┌──────────────────┴───────────────── NOT built by Claude ─────────┐
                │  H-1  the action source: decides the next exploitation step      │
                │  H-3  exploit content: payloads, PoCs, exploit command strings    │
                └──────────────────────────────────────────────────────────────────┘
   H-2 (ExecRunner.run) — decided when task P2.4.4 is reached; notes below in case it moves here.
```

---

## Summary

| ID | Part | Tasks | Status |
|---|---|---|---|
| **H-1** | The G-AUTO action source — the component that chooses and proposes each next exploitation step inside the armed loop | P4.2.2 (decision half only) | **Excluded** |
| **H-2** | `ExecRunner.run` — runs an operator-confirmed command in the sandbox | P2.4.4 | **Pending** — decided at P2.4.4 |
| **H-3** | Exploit content — payloads, PoC code, exploit command strings, expansions of `evals/practice_set.toml` scenarios into working exploits | any | **Excluded** |

---

## H-1 — The G-AUTO action source

### What it is
Inside `AutoLoop.step()` (design.md §15), two things happen: (a) **deciding** the next action toward the armed goal, and (b) **gating and running** that action. H-1 is (a) only. Claude builds (b) and everything else in P4.

### Where it plugs in
One interface, defined in `surfacepilot/auto/source.py` with no implementation in the repo:

```python
class ActionSource(Protocol):
    def next(self, view: LoopView) -> ProposedAction | Done | GiveUp: ...

@dataclass(frozen=True)
class ProposedAction:
    intent: str                 # Workbench intent name, or "exec" for a raw command
    argv: list[str]             # what would run; re-parsed by the gate, never trusted
    rationale: str              # stored in the ledger, shown on interrupt
    parent_fact_ids: list[int]  # graph facts this step builds on
```

`LoopView` is a read-only snapshot the fence gives the source: the goal, definition-of-done, budget left, the frozen scope, the exploration-graph slice for this run, and the results of previous steps. The source has **no** write handle, **no** sandbox handle, **no** network.

### What Claude builds around it (the source does not need to)
- `AutoLoop.arm/step/on_interrupt/status/disarm` minus the decision — P4.1.1, P4.1.2, P4.2.1, P4.2.3, P4.3.1–P4.3.4.
- Every `ProposedAction` goes through: `kind == "practice"` assert → budget check → `ArgvParse` (targets re-extracted; the source's view of targets is ignored) → ScopeGate + RoE → `InterceptionGate` + `RiskReport` → high ⇒ interrupt → sandbox + egress allowlist → evidence → ledger row → checkpoint.
- Watchdog: repeated out-of-scope proposals, repeated failure, saturation ⇒ stop.
- Gate scoring for `auto.exploit` against `objective_proof` in `evals/practice_set.toml`.

### What to know
- **Treat the fence as hostile to the source.** The fence re-derives targets and risk itself. A proposal that lies about its target is denied, not trusted. Build the source to survive denials (they come back as step results), not to avoid them.
- **The frozen scope.** A newly discovered asset is registered, not authorized (R36.8). Proposals against it are denied until the operator re-arms.
- **No general-scope writes.** The source cannot write durable lessons; R36.7.
- **Models.** If the source uses a model, it uses the model layer (`RoutedProvider`, one resident local model; cloud only on `kind = "practice"`). Every call it makes must go through the ledger (R9.1) — use the provider wrapper, not a raw client.
- **Checkpoint/resume.** The source must be restartable from `LoopView` alone; keep no hidden state, or persist it through the loop's checkpoint API.
- **Fingerprint.** The source's code version, model ids and prompt hashes join the `auto.exploit` capability fingerprint; any change re-runs the practice gate (R10.5).

### Acceptance (how the builder knows it is done)
- design.md test 13 passes with the real source wired in.
- `surfacepilot gate run auto.exploit` meets the bars in `evals/practice_set.toml` (after the items-1/2 fixes noted in `gaps.md`).
- The ledger chain for every gate run verifies.

### Notes
- Nothing in the repo may import a concrete `ActionSource` until H-1 is delivered; `auto_arm` reports `capability unavailable: no action source installed` and refuses. That refusal is real behaviour, not a placeholder.
- Suggested location for the delivered code: `surfacepilot/auto/sources/<name>.py`, registered by name in `engagement.toml` `[auto] source = "<name>"`.

---

## H-2 — `ExecRunner.run` (pending)

### What it is
The step that, after the operator confirms a previewed command, runs it in the sandbox with a timeout, captures bounded output as evidence, and writes the ledger row (design.md §14).

### Status
Claude expects to build this when P2.4.4 is reached and will decide then. If it is not built by Claude, this section becomes the handoff and the same rules as H-1 apply.

### Where it plugs in
`ExecRunner.run(intent, confirm_token) -> ExecResult` and `abort(run_id)`. Inputs already validated by Claude-built parts: `InterceptionGate.preview` (argv, targets, RoE verdict, RiskReport) and the pending confirmation record.

### What to know
- Run **only** if `confirm_token == sha256(previewed argv)`; any mismatch refuses (R35.5). No batch, no remembered choice (R35.7).
- Sandbox only, through `SandboxRunner.run` — never a host subprocess. Mandatory wall-clock timeout; reap the process tree on timeout or `abort`; keep partial evidence.
- `kind = "real"` refuses until `exec.run` is promoted; the confirm stays after promotion (R35.9).

### Acceptance
design.md test 12; `surfacepilot gate run exec.run` meets `[gate."exec.run"]` (after the `ncat` case fix noted in `gaps.md`).

---

## H-3 — Exploit content

### What it is
Concrete payloads, PoC code, and exploit command strings: in code, fixtures, prompts, seed data, or `evals/practice_set.toml`.

### What Claude does instead
- Loads and scores operator-written practice entries as data; does not expand them.
- Writes test fixtures that exercise the **guardrails** with harmless commands (`curl` of a lab page, `sleep`, `id`) and recorded tool output.
- The offense seat (P2.3.4) produces artifacts **at run time for the operator**; Claude builds the seat plumbing, not the artifacts.

### What to know
- Seeded general-scope techniques (P2.2.2) are written as *preconditions and descriptions* from OWASP WSTG / API Top 10, not as working payloads. If working payloads are wanted in the seed corpus, they are H-3.
- Any exploit content added must carry `provenance_class` and pass `graph_write` like every other node.

---

## How to work this file

1. When a builder picks up an item, write their name and the date next to its ID.
2. When it is delivered: tick its tasks in `tasks.md` with evidence, close its line in `gaps.md`, and mark it **Delivered** here with the commit.
3. If Claude's decision on H-2 changes, update its status here and in `tasks.md`.
