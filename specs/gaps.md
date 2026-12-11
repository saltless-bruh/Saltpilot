# SurfacePilot — Gaps Ledger (v2)

**The rule this file enforces:** it is **0 or 1**. Something is either *implemented and proven* (1), or it is a **declared gap** (0) listed here. No placeholder, no "looks done." If it is not real, it is a line below.

- `[ ]` = open gap · `[x]` = closed, with the evidence written inline (test id, measured number, gate result, commit).
- New gap found mid-work → add it here at once with an ID.
- v1's ledger (with its "what is a real 1" table and closed items) is archived in `specs/archive/v1-thin-slice/gaps.md`. Open v1 items are carried below with their original IDs.

*Opened: 2026-12-09, with the v2 specs. Code baseline: v1 slice (123 passed, 1 skipped at the v1 audit; not re-run for this spec change).*

---

## 1. Execution capabilities — now designed (Execution & Autonomy Blueprint)

These two areas were operator-owned and undesigned in v2. They are now designed in **`blueprints/05_EXEC_AUTO.md`**, behind every guardrail in P0–P3 (RoE, scope fail-closed, sandbox, egress allowlist, ledger, maturity gates). Both add gates; neither removes one. They stay **open** here until their own practice gates pass — a design is not a `1`.

- [ ] **G-EXEC** *(designed: blueprint 05 · slot: P2 · gate: practice→live)* — **Command execution by SurfacePilot against a target.** SurfacePilot runs an offensive command in the sandbox, but only after the operator confirms the exact rendered argv (per-command, no batch, no auto-approve). **Close:** `exec.run` passes its practice gate and the operator promotes it (new task, P2).
- [ ] **G-AUTO** *(designed: blueprint 05 · slot: P4 · gate: practice-only)* — **Autonomy beyond reconnaissance.** On practice targets only, an operator-armed, budget-bounded loop may chain exploit actions to a definition-of-done. A code check on `engagement.kind` refuses it off practice; there is no live gate — it can never be promoted to real. **Close:** `auto.exploit` passes its practice gate (new task, P4).

The design is grounded in the peer projects (blueprint 05 §2): the interception gate (allow/deny/**ask**, deterministic risk score, compound-argv parsing, fail-closed) is from **ARTEX**; mandatory time bounds and output/arg caps are from **PentAGI**; tiered approval, interrupts, and the registration/execution split are from **Decepticon**.

- [x] **G-EXEC-SPEC** *(dependent layer)* — Propagated 2026-12-09: `requirements.md` R35 + section H; `design.md` component §14, MCP `surfacepilot-exec`, testing item 12; `tasks.md` Milestone P2.4 + P2 gate; Main Proposal §3.5/§8/§9. The dependent-layer files are now consistent with blueprint 05.
- [x] **G-AUTO-SPEC** *(dependent layer)* — Propagated 2026-12-09: `requirements.md` R36 + validation P4 row; `design.md` component §15, MCP `surfacepilot-auto`, testing item 13; `tasks.md` Phase P4 (Milestones P4.1–P4.3, practice gate, no live gate); Main Proposal §3.5/§9.

> **Design-vs-build note.** A blueprint is a design, not a `1`. The spec files are now consistent (G-EXEC-SPEC / G-AUTO-SPEC closed), but **G-EXEC and G-AUTO stay open** — they close only when `exec.run` / `auto.exploit` are built and pass their practice gates.

- [ ] **G-HANDOFF** — Parts Claude does not build: H-1 (G-AUTO action source), H-2 (`ExecRunner.run`, pending), H-3 (exploit content). Seams, contracts and acceptance are in `specs/HANDOFF.md`. **Close:** each item delivered and gated.

---

## 2. Carried from v1 (open)

### Reference box
- [ ] **G-RB1** *(blocker for the P0 practice gate)* — Interpretation quality never measured with the real `Foundation-Sec-8B`. **Close:** `tasks.md` P0.4.4 — N/M/K on the practice set, recorded in `docs/VALIDATION.md`.
- [ ] **G-RB2** — Peak VRAM never measured on the 3060. **Close:** P0.1.3.
- [ ] **G-RB3** *(high)* — No model server was running where v1 was built, so the intelligence half produced nothing there. **Close:** P0.1.1 + P0.5.1 (provisioning + health check).
- [ ] **G-RB4** *(low)* — The DeepSeek V4 practice path never hit the real API. **Close:** P0.1.4.

### CVE validation
- [ ] **G-CVE1** *(high)* — The CVE source is a 5-entry seed. **Close:** P0.2.1 (OSV/NVD mirror).
- [ ] **G-CVE2** *(medium)* — Version-range matching under-exercised. **Close:** P0.2.2.
- [ ] **G-CVE3** *(low)* — A misconfigured source silently drops all CVEs. **Close:** P0.2.4.

### Retrieval and guard
- [ ] **G-Q1** *(medium)* — `facts_for_query` is a keyword filter, not semantic retrieval. **Close:** P2.1.1 (broker) + P2.1.3 (hybrid RAG), measured on real questions.
- [ ] **G-Q2** *(medium)* — The grounding guard checks invented *entities*, not invented *claims*. P2.1.2 widens entity types; claim-level checking stays open. **Close:** a claim-attribution check (each sentence tied to a cited fact) — not yet scheduled.

### Confidence signal
- [ ] **G-C1** *(low)* — `confidence` on findings is not calibrated (httpx hardcodes 0.9). It never gates anything; it must not be read as a probability. **Close:** derive from evidence strength or rename the field.

### Interface and operability
- [ ] **G-I1** *(low)* — No standalone `surfacepilot` CLI; everything runs through Hermes. v2 keeps this by design (the classic `hermes` CLI is the fallback surface). **Close:** add a thin console entrypoint only if a non-Hermes use appears; otherwise close as intentional.
- [ ] **G-I2** *(medium)* — Setup has no model provisioning or health check. **Close:** P0.5.1.

### Recon breadth
- [ ] **G-R1** *(medium)* — Only localhost has ever been scanned. **Close:** P1 practice gate on remote practice targets.

---

## 3. New with v2 (open until their task closes them)

### Frontend — the P0 widget spike (TUI Blueprint §8)
- [ ] **G-W1** — A TypeScript-compiled `.mjs` widget loads in the pinned Hermes TUI. (P0.6.1)
- [ ] **G-W2** — `node:fs` / `node:net` imports work inside a widget; state channel chosen. (P0.6.2)
- [ ] **G-W3** — A 44-column `top-right` rail is readable at 120 and 110 columns. (P0.6.3)
- [ ] **G-W4** — Rail updates within 1 s; shows `stale` on a dead backend, then recovers. (P0.6.3)
- [ ] **G-W5** — A widget can open another widget on a state change (needed for the alerts card). (P0.6.4)
- [ ] **G-W6** — The SurfacePilot skill can expose slash commands, and a modal can place text into the composer (needed for `/engage`). (P0.6.4)

### Guardrails
- [ ] **G-NET1** — Unknown whether Hermes's Docker egress proxy can enforce a *destination allowlist*; else SurfacePilot adds nftables rules on the sandbox bridge. (P1.2.1)
- [ ] **G-NET2** — DNS inside the sandbox: resolvers must be allowlisted without letting DNS become an exfiltration or scope-bypass channel (e.g. resolve only through a SurfacePilot-controlled resolver that logs queries). Design detail open. (P1.2.2)
- [ ] **G-RoE1** — Program rules come from free-text program pages; turning them into `exclude_paths` / `forbidden_intents` is manual. A misread rule is a real-world risk. **Mitigation now:** the `/engage` form shows the parsed rules for operator review. **Close:** decide whether any assistance (model-proposed, operator-confirmed) is worth it.

### Data and evidence
- [ ] **G-EV1** — Evidence capture covers HTTP(S) through the proxy only. Non-HTTP evidence is a tool-output slice; screenshots are not designed. (P1.4.2 for HTTP; screenshots unscheduled.)
- [ ] **G-EV2** — Tools that pin certificates or ignore proxy variables will bypass the recording proxy (their traffic is still limited by the allowlist, but not captured). Each web adapter's self-test must assert capture. (P1.3.2)
- [ ] **G-LED1** — Ledger growth over a long engagement is unmeasured; `ledger_blob` dedup assumed to be enough. (Measure in P3; tiering in P5.)

### Gates
- [ ] **G-GATE1** — The practice box set starts with 3 targets; bars may be too easy or too narrow to predict live behaviour. Grow it each phase; record when a live session surprises the gate.
- [ ] **G-GATE2** — Legal use of practice targets: retired HTB machines and own lab VMs only; active HTB/CTF targets only within their platform rules. The practice set records the source and allowed-use note per target.

---

## 4. Deferred by design (scope, not holes)

Planned in `tasks.md` P5 or later; listed so they are never mistaken for gaps in shipped work:
cloud and apps modules · Red-stealth layer · W3 monitoring + saturation · Custodian / Supervisor / tiering · general-scope distillation and curation · RAG upgrades beyond hybrid v1 · hardware/IoT recon.

---

## How to work this ledger

1. Close a gap: flip `[ ]` → `[x]` and append the evidence inline. No tick without proof.
2. Each phase's practice gate cannot pass while a gap tagged for that phase is open, unless the gap is recorded in `docs/VALIDATION.md` as a finding with a decision.
3. G-EXEC and G-AUTO close only when the operator's own design exists, has its own spec, and passes its own practice gate.
