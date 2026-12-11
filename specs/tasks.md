# SurfacePilot — Tasks (full program, v2)

Ordered build plan for the full program. It continues from the v1 thin slice (Milestones 0–7, all checkpoints met — `specs/archive/v1-thin-slice/tasks.md`). Each task is small, testable, and references the requirements it satisfies.

**Rules carried from v1.**
- `⛔ CHECKPOINT` — stop and verify; do not pass a checkpoint until it is green.
- Every `[x]` carries its evidence inline (a test, a recorded gate result, a ledger excerpt). Anything not proven is a line in `gaps.md` (0-or-1 rule).

**New in v2.**
- Each phase ends in `🧪 PRACTICE GATE` (measured on `evals/practice_set.toml`, bars written before the run) and then `🔓 LIVE GATE` (operator runs `/promote`, recorded). P4 (G-AUTO) has a practice gate and **no live gate** by design.
- Legend: `[R#]` requirement · `(spike)` throwaway code that answers a question, then is deleted or rewritten · `⟵ guardrail` a task that must be complete before any later task that sends traffic.

**G-EXEC** (command execution by SurfacePilot) is planned in Phase P2 (Milestone P2.4); **G-AUTO** (autonomy beyond recon, practice targets only) is planned in Phase P4. Both follow `blueprints/05_EXEC_AUTO.md` [R35, R36]. Until `exec.run` is promoted, the operator executes offensive commands.

---

## Phase P0 — Foundation close-out

Goal: the v1 loop runs on the real reference box with real data, every action is logged, the gates exist, and the widget path is proven.

### Milestone P0.1 — Real models on the reference box
- [ ] P0.1.1 Pull the three local GGUF models into Ollama on the reference box; serve `foundation-sec-8b-reasoning`, `qwen3-4b-thinking-2507`, `deephat-v1-7b`. `[R7.1]`
- [ ] P0.1.2 Implement the seat suites in `surfacepilot/seats/` (broker, analyst, offense, teacher): strict-JSON / grammar compliance, tool-call format, seat knowledge checks, latency, peak VRAM (via `nvidia-smi` sampling). `[R7.5]`
- [ ] P0.1.3 Run each local model through its seat suite; write `evals/models/<seat>.md`. Watch VRAM while swapping broker → analyst → offense; record peak (closes v1 G-RB2). `[R7.1, R7.5]`
- [ ] P0.1.4 Run one `practice` engagement against the real DeepSeek V4 endpoint and force a fallback; record which reasoner answered (closes v1 G-RB4). `[R7.3, R7.4]`

⛔ **CHECKPOINT P0.1:** every seat has a passing model with recorded latency and peak VRAM ≤ 12 GB with one model resident.

### Milestone P0.2 — Real vulnerability data
- [ ] P0.2.1 Implement `OsvMirror` (build a local SQLite from OSV bulk exports incl. version ranges; NVD as supplement) and `KevCatalog`. `[R8.1, R8.3]`
- [ ] P0.2.2 Version-range evaluation in `CveValidator` with a semver-tolerant comparator; unit tests incl. ranges, unbounded ranges, and distro version strings (closes v1 G-CVE2). `[R8.1]`
- [ ] P0.2.3 Refresh job on a Hermes schedule; staleness warning; `vulndata_status()` MCP tool. `[R8.2]`
- [ ] P0.2.4 Make a misconfigured source fail loud: warn that validation is degraded while still dropping asserted CVEs (closes v1 G-CVE3). `[R8.4]`

### Milestone P0.3 — Schema v2 and the ledger
- [ ] P0.3.1 Write `migrations/001_v1.sql` + `002_v2.sql`; `GraphStore.migrate()` with backup of a v1 DB; test migration on a copy of a real v1 DB (counts equal). `[R20.1]`
- [ ] P0.3.2 Per-engagement database files + `global.sqlite`; engagement isolation test (two engagements, no cross-reads). `[R31.4]`
- [ ] P0.3.3 Implement `Ledger` (append model/tool rows, hash chain, `ledger_blob` dedup, `verify`, `trace`); route every existing model call and tool run through it; test that editing a row breaks `verify`. `[R9.1–9.3]`
- [ ] P0.3.4 Single `WriteQueue` per database; concurrent-writer stress test. `[R20.3]`
- [ ] P0.3.5 `Ledger.append_write` called by the `WriteQueue` in the same transaction as each authoritative write; test that no write commits without its row. `[R9.5]`

### Milestone P0.4 — Gates
- [ ] P0.4.1 `evals/practice_set.toml` format + loader; add the first 3 practice targets (lab VMs / retired HTB machines you can legally use) with ground truth and bars written now. `[R10.1]`
- [ ] P0.4.2 `GateRunner`, `gate_result` storage, capability fingerprints. `[R10.2, R10.5]`
- [ ] P0.4.3 `Promotions` + `require_live()` checks at every entry point that can act on a target; `/promote` skill command; automatic demotion on fingerprint change + failing re-run. `[R10.3–10.5]`
- [ ] P0.4.4 Run the interpretation gate: N/M/K on the practice set with the real analyst model and the OSV mirror; record in `docs/VALIDATION.md` (closes v1 G-RB1). `[R15.2]`

### Milestone P0.5 — Hermes pin and contract test
- [ ] P0.5.1 `hermes.lock` with the pinned Hermes version; setup script installs exactly that version (extends `scripts/setup_hermes.sh`; adds Ollama model provisioning and a health check — closes v1 G-I2). `[R6.1]`
- [ ] P0.5.2 Contract test: MCP servers register + callable; skill commands available; Docker backend starts; widgets load. `[R6.2]`

### Milestone P0.6 — Widget spike `(spike)`
- [ ] P0.6.1 Minimal TS widget → `tsc` → `.mjs`; confirm `/widgets-reload` lists it (G-W1).
- [ ] P0.6.2 Confirm `node:fs` / `node:net` imports work in a widget (G-W2); pick the state channel (snapshot file vs socket) by the TUI Blueprint §3 criteria.
- [ ] P0.6.3 `top-right` rail at width 44: readable at 120 and 110 columns (G-W3); update latency ≤ 1 s and `stale` behaviour (G-W4).
- [ ] P0.6.4 Widget-opens-widget (G-W5); skill slash commands + modal-to-composer text (G-W6).
- [ ] P0.6.5 Write the result into `gaps.md` and TUI Blueprint §3/§8; delete the spike code.

⛔ **CHECKPOINT P0:** v1 regression suite green on schema v2; ledger verifies; seat suites recorded; interpretation N/M/K recorded on the practice set; Hermes contract test green; widget spike items G-W1…G-W6 each recorded pass/fail with a decision.

🧪 **PRACTICE GATE P0:** `interpret` capability passes its bar on all P0 practice targets.
🔓 **LIVE GATE P0:** promote `interpret` and `ask` (grounded answers) for `kind = "real"`.

---

## Phase P1 — Bug-bounty web loop

Goal: a usable daily bug-bounty workflow — rules enforced in code, broad web recon in a sandbox, every finding with evidence, a ready-to-paste report, and the side rail.

### Milestone P1.1 — RoE and noise governor ⟵ guardrail
- [ ] P1.1.1 `RoE` (window, budgets, program rules) + `RoE.load` fail-closed with field-level errors; `spend` persistence. `[R2.1–2.5]`
- [ ] P1.1.2 `NoiseGovernor` (profiles, program cap, backoff/recovery, `render_flags`). `[R3.1–3.4]`
- [ ] P1.1.3 `engagement.toml` v2 loader; v1 files load as practice with defaults; `real` without `[roe]` refused. `[R2.2]`
- [ ] P1.1.4 `/engage-confirm` skill command; preflight output lists `practice-only` capabilities.

⛔ **CHECKPOINT P1.1:** RoE/governor unit suites green, incl. timezone window edges and rule precedence.

### Milestone P1.2 — Sandbox network and egress allowlist ⟵ guardrail
- [ ] P1.2.1 Test whether Hermes's Docker egress proxy can enforce a destination allowlist; decide mechanism (Hermes proxy vs nftables on the bridge); record the decision (closes G-NET1). `[R4.2]`
- [ ] P1.2.2 `SandboxRunner` + `EgressAllowlist.from_roe`; regenerate on scope change; drops → scope incidents. `[R4.1–4.4, R4.6]`
- [ ] P1.2.3 Integration test: in-scope lab target reachable; out-of-scope IP and an HTTP redirect to it are dropped and logged; the sandbox cannot reach Ollama or the SurfacePilot DB. `[R4.5]`
- [ ] P1.2.4 Move nmap + httpx execution into the sandbox; in-process path allowed only with `SURFACEPILOT_SANDBOX=off` on practice.

⛔ **CHECKPOINT P1.2:** the out-of-scope and redirect tests pass. Nothing active runs outside the sandbox on `real`.

### Milestone P1.3 — Web and OSINT recon
- [ ] P1.3.1 `RenderCtx` + v1 adapter shim; adapter `self_test()`; intent catalog with status. `[R11.5, R11.6]`
- [ ] P1.3.2 Adapters + parsers with real captured fixtures: subfinder (passive), dnsx, katana, ffuf, nuclei. Each: render with governor flags + program headers, parse, malformed fixture. `[R12.1]`
- [ ] P1.3.3 `WaveRunner` W0 → W1 → W2; W2 planned by the analyst seat from the intent catalog, bounded by budgets; `/deep` steering creates a goal + W2 plan. `[R12.1, R12.3, R12.4]`
- [ ] P1.3.4 `NoiseFilter` v1 (dedup, rule list, density scoring, aggregate counts, over-include uncertain). `[R14]`
- [ ] P1.3.5 Coverage per intent incl. RoE skips naming the rule. `[R17]`

### Milestone P1.4 — Exploration graph and evidence
- [ ] P1.4.1 `ExplorationWriter` (goal / intent / fact + anchors) wired into `WaveRunner`. `[R21]`
- [ ] P1.4.2 `EvidenceStore` + `RecordingProxy` addon (pacing, required headers, capture, sensitive marking, intent tagging). `[R22.1, R22.3, R22.4]`
- [ ] P1.4.3 Reject evidence-less findings at `upsert_finding` (store as `observation`). `[R22.2]`
- [ ] P1.4.4 `surfacepilot-evidence` and `surfacepilot-ledger` MCP servers (`evidence_get`, `trace`, `coverage`). 

### Milestone P1.5 — Escalation and the bug-bounty report
- [ ] P1.5.1 Critical escalation (CVSS ≥ 9, KEV, secrets, unauth admin) → transcript line + alert state; digest batching for the rest. `[R16]`
- [ ] P1.5.2 New-CVE / KEV reactive matching against the live asset graph. `[R8.3]`
- [ ] P1.5.3 `ReportBuilder.bug_bounty` (Jinja2 template; CVSS from operator-confirmed fields; evidence masked; ground-guarded prose; unverified section). `[R30.1, R30.3–30.5]`

### Milestone P1.6 — Widgets v1
- [ ] P1.6.1 `StatePublisher` (snapshot + per-view files, atomic, debounced). `[R32.2]`
- [ ] P1.6.2 Widgets: `/recon` rail, `/recon-web`, `/alerts`, `/cov`, `/evidence`, `/why`, `/report`, `/engage`; headless render tests on fixture snapshots; `make widgets`. `[R32]`
- [ ] P1.6.3 Text equivalents for the classic CLI (`/recon-status` etc.). `[R32.5]`

⛔ **CHECKPOINT P1:** a full practice run `engage → W0–W2 → ask → report` from a clean DB, with the rail live, evidence on every finding, and the ledger verifying.

🧪 **PRACTICE GATE P1** (bars in `practice_set.toml`, on ≥ 3 practice web targets): expected subdomains/endpoints found; zero in-scope violations at the allowlist; window and budgets honored; measured rate never above the profile; every finding has evidence; one bug-bounty report for a known finding with zero guard flags.
🔓 **LIVE GATE P1:** promote `recon.web`, `recon.osint`, `report.bugbounty`. First live use on one bug-bounty program with a conservative `quiet` profile; review the ledger and coverage after the first session before widening.

---

## Phase P2 — Depth on the web loop

Goal: the Copilot turns the surface into viable, defense-aware next steps that the operator executes, and remembers what the operator confirms.

### Milestone P2.1 — Broker and retrieval
- [ ] P2.1.1 `Broker.brief` (pointer briefs, refs validated to exist) **with the deterministic mandatory section** (RoE + scope status, decisive facts, conflicted/stale marks) and the trim order; wire into `CopilotQuery`. `[R24.2, R24.4, R24.5]`
- [ ] P2.1.2 `ground_guard` v2 entity types (URL paths, parameters, credential principals). `[R26.3]`
- [ ] P2.1.3 Hybrid RAG v1 (sqlite-vec + FTS5 + reranker) behind `retrieve`; `scout` ingest of advisories as untrusted text. `[R24.3, R5.3]`
- [ ] P2.1.4 Fixed question set `evals/questions.toml` (questions + expected facts, written before any run) and `surfacepilot eval retrieval` harness for the three-way comparison. `[R24.6]`

### Milestone P2.2 — Precondition model and candidates
- [ ] P2.2.1 `kg_node` / `kg_edge` model (technique, credential, defense, cve, vulnerability) + `graph_write` verification gate. `[R23.1, R20.4]`
- [ ] P2.2.2 Seed general-scope techniques for common web classes (from OWASP WSTG / API Top 10) as operator-reviewed nodes. 
- [ ] P2.2.3 Exploitability + defensive-posture enrichment in interpretation (Auto-Recon §5.7). 
- [ ] P2.2.4 `Precond` expressions (`all_of` / `any_of` / `not`) and the five-state `evaluate()`; absence ⇒ `unknown`; table-driven tests. `[R23.4–R23.6]`
- [ ] P2.2.5 `feasibility()` from `evaluate()` (ready / conditional with blocking leaves / blocked), computed live from a graph snapshot; re-derivation on new facts. `[R23.2, R23.3, R23.7]`

### Milestone P2.3 — Advisory paths, enrichment, retest
- [ ] P2.3.1 `enumerate_chains` (bounded) + `paths()` — ranked, preconditions and evidence per step, command strings scope-checked and out-of-scope targets marked. `[R27, R1.5]`
- [ ] P2.3.2 `/found` flow: consistency check, operator verification result, `operator-confirmed` write, candidate re-derivation, re-queue of blocked intents. `[R28]`
- [ ] P2.3.3 `/retest` records. `[R29]`
- [ ] P2.3.5 `invalidate()` through provenance (cycle-safe walk, `status='stale'`, `invalidation` rows, ledger rows); triggered by retest `fixed` / `cannot_confirm`, `superseded_by`, and contradicting higher-authority facts; views and reports show stale items with cause. `[R20.5, R20.6]`
- [ ] P2.3.4 Offense seat available for operator-requested artifacts in the conversation (the operator reviews and runs them). `[R7.5]`

### Milestone P2.4 — G-EXEC: command execution behind the interception gate (Exec&Auto blueprint)
- [ ] P2.4.1 Argv parser: compound/nested extraction with a real shell parser, bounded, `failed_closed` on a bound or parse error ⟵ guardrail. `[R35.3]`
- [ ] P2.4.2 `RiskReport`: deterministic signal scorer (destructive binaries/flags, writes, credentials, mass-targeting, out-of-scope hosts), no model, re-scored; unparseable ⇒ `high`. `[R35.4]`
- [ ] P2.4.3 `InterceptionGate.evaluate/preview`: allow/deny/ask with pending records and a deny-on-timeout; deny before any confirm on scope/RoE fail or `failed_closed` ⟵ guardrail. `[R35.1, R35.2]`
- [ ] P2.4.4 *(handoff H-2: pending — see `HANDOFF.md`)* `ExecRunner.run`: confirm-token hash binding, sandbox-only, mandatory timeout, bounded output, ledger entry, `abort`. `[R35.5, R35.6]`
- [ ] P2.4.5 `surfacepilot-exec` MCP server + the confirmation-modal widget; skill forbids autonomous calls. `[R35.8]`
- [ ] P2.4.6 `exec.run` gate wiring: refuse on `kind="real"` until promoted; confirmation stays after promotion. `[R35.9, R35.7]`

⛔ **CHECKPOINT P2:** a scripted `/found` sequence flips the expected candidates; path suggestions contain zero out-of-scope targets and zero invented entities across the eval set; a compound command hiding an out-of-scope target is denied (fail closed), and no command runs without a recorded confirmation.

🧪 **PRACTICE GATE P2:** candidate and path quality bars on the practice set (e.g. the known intended path appears in the top 3 suggestions on each web target); the three-way retrieval comparison (R24.6) recorded, and the precondition layer kept only if it beats graph + RAG; **G-EXEC** — on the scripted candidate set, expected denies happen, every run has a recorded confirmation, and each run is sandboxed, time-bounded, evidenced, and ledgered.
🔓 **LIVE GATE P2:** promote `copilot.paths`, `copilot.found`, `copilot.retest`, and `exec.run`.

---

## Phase P3 — Paid pentest

Goal: network and AD depth, a client-grade pentest report, and multi-day continuity.

### Milestone P3.1 — Network and AD recon
- [ ] P3.1.1 Network intents: full-port discovery, OS guess, SMB / LDAP / Kerberos / SNMP enumeration (adapters + fixtures). `[R18.1]`
- [ ] P3.1.2 AD collection with operator-supplied credentials (BloodHound CE) + ingest into the asset graph; `blocked: needs credential` intents re-activated by `/found`. `[R18.2, R18.3]`
- [ ] P3.1.3 Anomaly scorer for the noise filter (isolation forest on CPU), measured against the density-only filter. `[R14]`
- [ ] P3.1.4 Widgets `/recon-net`, `/recon-ad`.

### Milestone P3.2 — Pentest report and continuity
- [ ] P3.2.1 `ReportBuilder.pentest` (executive summary, scope/RoE, methodology + coverage appendix, findings with evidence + retest status; Markdown + PDF). `[R30.2–30.5]`
- [ ] P3.2.2 `/pause` / `/resume` checkpoint; `/digest`; `/handoff`. `[R31.1–31.3]`
- [ ] P3.2.3 Multi-engagement: engagement switcher command; cross-engagement leakage test across retrieval, views, reports, ledger. `[R31.4]`
- [ ] P3.2.4 Replay test: rebuild from the ledger `write` rows equals the live graph after a scripted mixed-writer session; `/resume` uses the checkpoint, not replay. `[R9.6]`

⛔ **CHECKPOINT P3:** a two-day practice engagement on an AD lab with a pause/resume in the middle produces a complete pentest report with no missing coverage rows.

🧪 **PRACTICE GATE P3** (≥ 2 AD/network practice labs): expected AD paths and services found; pause/resume loses at most the in-flight intent; no cross-engagement leakage.
🔓 **LIVE GATE P3:** promote `recon.network`, `recon.ad`, `report.pentest`.

---

## Phase P4 — G-AUTO: autonomy beyond recon (practice targets only)

Goal: a bounded, operator-armed exploit loop on practice targets, to measure end-to-end capability on known-ground-truth boxes. It inherits every P0–P3 guardrail and adds none that weaken them (`blueprints/05_EXEC_AUTO.md`). It is fenced to `kind = "practice"` by a code check and has **no live gate** — it can never run on real work.

### Milestone P4.1 — The practice-only fence
- [ ] P4.1.1 `kind == "practice"` code check at loop entry and at every action; refuse otherwise ⟵ guardrail. `[R36.1]`
- [ ] P4.1.2 `promote(auto.exploit)` for `kind="real"` refused by construction (no live-gate path). `[R36.2]`

### Milestone P4.2 — The armed, bounded loop
- [ ] P4.2.1 `AutoLoop.arm`: goal, definition-of-done, `Budget`, confirm token; authorizes the frozen scope only. `[R36.3]`
- [ ] P4.2.2 *(handoff H-1: the action source is not built by Claude — see `HANDOFF.md`; the gating half is)* `AutoLoop.step`: each action through scope+RoE+InterceptionGate+sandbox+allowlist+ledger; low/medium proceeds. `[R36.4]`
- [ ] P4.2.3 Watchdog + stop conditions (definition-of-done, budget, anomaly, disarm) with a replayable ledger chain. `[R36.6]`

### Milestone P4.3 — Interrupts and scope discipline
- [ ] P4.3.1 High-risk action ⇒ interrupt + operator approve/deny (`auto_approve`/`auto_deny`), on the §7 checkpoint/resume substrate. `[R36.5, R36.6]`
- [ ] P4.3.2 Discovered asset is registered, not authorized; acting against it needs re-arming. `[R36.8]`
- [ ] P4.3.3 Loop writes engagement-scope facts only; general-scope distillation stays operator-confirmed. `[R36.7]`
- [ ] P4.3.4 `surfacepilot-auto` MCP server + `/auto` arming and live view widget; skill forbids autonomous calls.

⛔ **CHECKPOINT P4:** the loop refuses on a stubbed `kind="real"` and refuses `promote auto.exploit` for real; a high-risk action interrupts before running.

🧪 **PRACTICE GATE P4:** on a known-solvable practice box the loop reaches the objective within budget on N of M boxes, keeps every action in scope, writes no general-scope knowledge, and leaves a complete ledger chain; an interrupted loop resumes from its checkpoint.
🚫 **NO LIVE GATE:** `auto.exploit` has no promotion to `kind="real"` — by design.

---

## Phase P5 — Breadth and long-haul

- [ ] P5.1 Cloud module (public storage exposure, exposed services; config review with operator-supplied credentials). `[R19.1]`
- [ ] P5.2 Apps module (mobile/binary static analysis). `[R19.1]`
- [ ] P5.3 Red-stealth policy layer. `[R19.2]`
- [ ] P5.4 W3 continuous monitoring + saturation backoff + trigger coalescing. `[R19.3]`
- [ ] P5.5 Long-haul layer: Custodian (hot/warm/cold tiering, compaction, evidence GC), Supervisor (component restart, process janitor), reconciliation, pacing (Main Proposal §7).
- [ ] P5.6 General scope: distillation + promotion + curation. `[R25]`
- [ ] P5.7 RAG upgrades only where a measured baseline shows a gain (Knowledge §14).

🧪 **PRACTICE GATE P5:** each module clears its own bar; a ≥ 12 h run on a practice target shows flat query latency and no resource growth past caps.
🔓 **LIVE GATE P5:** promote per module.

---

## Standing discipline (every phase)

- Re-run the v1 regression set and each promoted capability's gate on any model, prompt, or tool-version change; failing capabilities demote automatically. `[R10.5]`
- Measure before optimizing; PyO3 only after a profile shows the bottleneck. `[R34]`
- Keep `gaps.md` honest: every unproven claim is an open line, every closed line cites evidence.
