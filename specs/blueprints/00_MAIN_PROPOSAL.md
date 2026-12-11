# SurfacePilot — Main Proposal

**Version:** 3.0
**Status:** Source of truth
**v3.0 — full-project rewrite for a personal, daily-use tool** (after the v1 thin slice shipped; v1 specs archived in `specs/archive/v1-thin-slice/`). Lessons from a comparison against PentAGI, ARTEX, Decepticon, AiSOC and 0security are folded in. Changes: **maturity gates** (every capability passes a practice gate, then an explicit live gate — §3.4, Principle 9); **evidence for every finding** (Principle 10); **two declared gaps** owned by the operator — command execution by SurfacePilot and any autonomy beyond recon are *not designed in this document set* (§3.5); the Copilot stays advisory (the operator executes); the **two-graph knowledge model** (asset graph + exploration graph) and an **evidence store** + **decision ledger** (§4); guardrails made concrete — **RoE** (time window, rate, budgets), the **noise governor**, an **egress allowlist built from scope**, and **reuse of Hermes's Docker sandbox** for recon tools (§5); the frontend is now **Hermes TUI widgets** (a live recon side rail + modal focus views) instead of a separate Rust TUI over ACP (§2, §5.1); **Hermes is version-pinned with a contract test** (§2); build sequencing is now **daily-workflow phases P0–P5** (§9). Items that only serve publicity (public leaderboards, installers for other users, many LLM providers, signed bundles, telemetry) are explicitly out.
**v2.1 —** resolved the frontend↔Hermes open question: the TUI attaches via **ACP** (`hermes acp`) as a client, with Hermes's internal `tui_gateway` JSON-RPC as a per-gap fallback (§2, §10).
**v2.0 — architecture-first rewrite.** Restructured from a pitch into an architecture document. **Hermes Agent is now the spine** (§2: what we build on — plugins + skills + MCP, one orchestrator, not a fork); the two features are framed as their **Hermes attachments** (§3: Auto-Recon = subagent, Copilot = interactive loop); the **knowledge layer is promoted to its own section** (§4, connective tissue) and pointed at the new Knowledge-Architecture Blueprint; the eight principles are **demoted from the headline to enforced constraints** (§6); a **whole-system diagram** (§1) replaces the feature-only one. Concrete content (model stack, hardware, long-haul substrate, build sequence, two-language split) is preserved and reframed, not cut.
**Prior history (pre-rewrite):** v1.3–1.8 evolved the model layer to the broker-fronted three-model stack (Qwen3-4B broker · Foundation-Sec-8B analyst · DeepHat-V1-7B offense · DeepSeek V4 practice teacher), added the long-haul endurance substrate, and ran cross-file consistency passes. Section numbers below are post-2.0.

**Role:** This is the authoritative document for SurfacePilot as a *program*. It owns the program architecture — **what we build on**, the **integration** between SurfacePilot's two features, and the **shared infrastructure** they both rest on. Where it and a feature blueprint disagree, this document wins.

**Companion blueprints (feature detail):**
- **Copilot Blueprint** — the human-driven assistant (depth).
- **Auto-Recon Blueprint** — the autonomous reconnaissance engine (breadth).
- **Knowledge-Architecture Blueprint** — the knowledge layer in depth: stores, scope model, flows, and how each feature reads/writes it.
- **TUI Blueprint** — the frontend: tech stack, screens, and interactions.

---

## 1. What SurfacePilot Is

SurfacePilot is a single, local-first program for **authorized** offensive-security work — bug bounty and paid penetration tests first, CTF / HTB / labs as the practice ground. It runs on the operator's own hardware, refuses no legitimate task (it uses an uncensored local model for offense), and keeps all real-engagement data on the box.

**Who it is for.** One operator, every day. SurfacePilot is a personal tool, not a product: nothing in the design exists to be advertised, benchmarked publicly, or installed by other people. A feature earns its place only if it makes the operator's daily bug-bounty, pentest, or practice work faster, safer, or better evidenced.

It has **two features that form one workflow**:

- **Auto-Recon Engine** — autonomous, exhaustive reconnaissance across every domain (web, cloud, apps, network, OS/AD, hardware). The *breadth* front-end.
- **Copilot** — a human-driven assistant for the deep analysis and exploitation work that follows. The *depth* back-end. It advises, retrieves, remembers, reasons, and prepares commands; the operator executes.

The thesis: **autonomous breadth, then supported depth, in one continuous session.** Recon maps the ground tirelessly; the operator, amplified by the Copilot, does the thinking and the exploitation. Neither half is the product alone — the combination is.

**The safety ladder.** Before a capability touches a live engagement it must prove itself on practice targets (CTF / HTB / labs) against a measured bar, and the operator must promote it explicitly (§3.4). Practice is not only a side use — it is the test bench for everything SurfacePilot does live.

**The shape of the system — four layers.** Everything in this document is one of these four and how they connect:

1. A **harness** — Hermes Agent — that runs the agent loop, memory, skills, and tools (§2).
2. **Two features** attached to it — Auto-Recon (a subagent) and the Copilot (the interactive loop) (§3).
3. A **knowledge layer** both features share — the graph, RAG corpus, experience memory, and the Internet — the connective tissue (§4).
4. **Shared infrastructure** underneath — the model stack, sandbox, scope/audit, storage, hardware (§5).

```text
   OPERATOR
      │   hermes --tui  (chat)  +  SurfacePilot widgets: /recon side rail,
      │                             modal focus views (/recon-web, /cov, /report …)
      ▼
 ═══════════════════  HERMES AGENT — the harness (pinned version)  ═══════
   the orchestrator:  sessions · memory · skills + learning loop ·
   tool routing · subagents · scheduler · Docker sandbox

   SurfacePilot extends it:  plugins + skills + MCP + TUI widgets  (a mod, not a fork)

      COPILOT                              AUTO-RECON
      interactive loop       ◀──handoff──  subagent / session opener
      depth · human-driven                 breadth · autonomous · terminating
 ═════════════════════════════════════════════════════════════════════════
        │  calls (MCP tools)                  │  points at (models)
        ▼                                     ▼
   TOOLS  (MCP servers, Python)         MODEL STACK  (Ollama, 1 at a time)
     Workbenches (sandboxed) · scout ·    Qwen3-4B broker  →  deep reasoner
     graph_query / graph_write · cve ·      (Foundation-Sec | V4) + DeepHat
     evidence · ledger · report
        │                                 GUARDRAILS (every action)
        │                                   RoE: scope · window · budgets ·
        │                                   noise governor · egress allowlist
        ▼  read / write
 ═════════════════  KNOWLEDGE LAYER  (connective tissue · §4)  ═══════════
   graph:  engagement scope = ASSET graph + EXPLORATION graph (anchored)
           general scope    = wiki + distilled experience
   · evidence store  · decision ledger  · RAG corpus  · Hermes memory  · scout
 ═════════════════════════════════════════════════════════════════════════
```

---

## 2. What We Build On — Hermes Agent (the foundation)

SurfacePilot is **not** built from scratch and it is **not** a fork. It is an **extension of Hermes Agent** — the open-source agent harness from Nous Research. This is the core of the whole program, so it is stated first.

**What Hermes provides.** Hermes is a *harness*: it runs one agent core across a CLI, a TUI, and messaging / scheduled entry points, and gives that core the things an agent needs — persistent **memory** (SQLite + FTS5 sessions with cross-session recall), a **skills** system with a learning loop, **tool routing** (including MCP servers), **subagents**, a **scheduler**, **sandboxed execution** (Docker / SSH backends), and **model-agnostic** inference (it points at any OpenAI-compatible `/v1` endpoint). It treats session state as infrastructure, and per-conversation prompt caching as a first-class constraint.

**How SurfacePilot builds on it — plugins + skills + MCP, not a fork.** Hermes is explicitly designed to be extended *through plugins and skills, not by modifying its core*. SurfacePilot honours that contract: it is a **bundle of MCP servers, skills, and plugins** that turns a generic Hermes install into an offensive-security agent — the same "a mod, not a standalone program" model used for Saltcode on Pi. The consequence matters: SurfacePilot builds **far less harness than it appears to**. Memory, the learning loop, subagents, scheduling, and the sandbox are Hermes's, not ours — we add security behaviour and security tools on top.

**One orchestrator.** Hermes owns orchestration. Everything SurfacePilot adds is either a **tool** (an MCP server Hermes calls) or a **skill / plugin** (behaviour Hermes runs) — never a second orchestration engine competing with it. In particular, the Python "backend" (§5) is *tools and model-serving*, not a rival brain: Hermes calls it; it does not drive. Keeping one orchestrator is what stops the two features (and their tooling) from fighting over control.

**What maps to what:**

| SurfacePilot piece | Hermes mechanism it uses |
|---|---|
| Graph access, scout, cve_lookup, the category Workbenches | MCP servers (tool routing) |
| Recon methodology, exploitation techniques | Skills (+ the learning / self-improvement loop) |
| Experience — "what worked before" | Hermes memory (SQLite + FTS5 sessions) |
| The Auto-Recon Engine | a Hermes subagent |
| Continuous / long-haul operation | Hermes scheduled jobs |
| The execution sandbox | Hermes's Docker terminal backend |
| The broker / analyst / offense model stack | Hermes's model-agnostic endpoint |
| Sandbox network egress control | Hermes's Docker terminal backend + its egress-proxy plumbing (`terminal_backends/docker_egress.py`), fed an **allowlist built from the engagement scope** (§5) |
| The recon side panel and focus views | Hermes TUI **widget apps** (`~/.hermes/tui-widgets/*.mjs` — ambient rail + modal overlays) |

**The frontend is Hermes's own TUI, extended with widgets.** `hermes --tui` (React + Ink) already gives the Claude-Code-style chat the Copilot needs, so SurfacePilot does **not** build a separate frontend. Hermes loads user **widget apps** from `~/.hermes/tui-widgets/`: an **ambient** widget in a rail zone (`top-right` / `bottom-right`) reserves a side column beside the transcript — the live **recon side rail** — while the composer stays usable; **modal** widgets give full-screen focus views bound to slash commands (`/recon-web`, `/recon-ad`, `/cov`, `/report` …). Widgets are plain ESM JavaScript; SurfacePilot writes them in TypeScript and compiles to `.mjs`. The earlier plan — a Rust / Ratatui TUI attached over ACP — is **retired**: it would rebuild the chat Hermes already has. *(TUI Blueprint v2.0 owns the widget design.)*

**Pin Hermes, test the contract.** SurfacePilot leans on Hermes internals that are not a stable public API (the widget SDK, the Docker backend options). So the program **pins one Hermes version** and keeps a **Hermes contract test** — a small suite that, on any proposed upgrade, asserts: the MCP servers register and are callable; the skill loads; the Docker backend starts with the egress allowlist applied; and every SurfacePilot widget loads (`/widgets-reload` lists it under `loaded:`). An upgrade lands only when the contract test is green.

**A constraint Hermes imposes.** Per-conversation prompt caching is *sacred* — do not swap toolsets or rebuild the system prompt mid-conversation, or the cached prefix (and the operator's cost) blows up. SurfacePilot's Workbench abstraction fits this well: the model's *intent vocabulary* stays stable even as the underlying tools change (Auto-Recon §4.1), so tool exposure stays cache-stable.

---

## 3. The Two Features, Built on Hermes

Both features run inside the same Hermes runtime and share one knowledge layer (§4). What differs is **how each attaches** and **what it does**.

### 3.1 Auto-Recon — a Hermes subagent (breadth)

The Auto-Recon Engine runs as a **Hermes subagent**, invoked as the **session opener**. It autonomously maps the target's surface across every domain (web, cloud, apps, network, OS/AD, hardware) in progressive waves, and **writes what it finds into the shared graph as engagement-scoped facts**. It is a separable component — it can also run standalone or on a Hermes schedule — but in the unified workflow it is simply the thing that runs first. It **never exploits** (fenced autonomy, §6) and has a definition of done that **stops and hands off**. *(Auto-Recon Blueprint owns the detail.)*

### 3.2 Copilot — the interactive Hermes loop (depth)

The Copilot **is** the interactive Hermes session — the human-driven loop the operator works in. It **reads** the shared graph (what recon found), reasons over it with the model stack (§5), and helps the operator brainstorm and execute the deep analysis and exploitation work. It **writes** back two kinds of thing: operator-confirmed engagement facts, and — after a confirmed success — **distilled general knowledge** (the experience loop, §4). The operator executes and verifies; the Copilot advises, retrieves, remembers, and reasons. *(Copilot Blueprint owns the detail.)*

### 3.3 How they connect — the handoff

The seam between the features is a **typed data contract on shared storage**, not a tangle of shared code — so either feature can evolve independently as long as the contract holds.

- **Unified session.** A session opens with recon. Recon establishes the engagement (the session's "main topic") and hands off to the Copilot, all in one continuous flow — mirroring a chat session, where the opening sets the context for everything after.
- **The handoff payload.** Recon hands over more than a surface map: an **attack-surface map enriched with a vulnerability inventory, a defensive-posture profile, and exploit candidates carrying their conditions** (availability, preconditions, met / unmet / blocked-by-defense status, feasibility) — written as engagement-scoped graph nodes (`target` / `service` / `finding` / `cve` / `technique`) plus the engagement-state **rolling summary**. The Copilot reads that state, opens by presenting the *prioritized* surface, and uses the enrichment to brainstorm viable, defense-aware attack paths (advisory; the operator executes).
- **Progressive (general → specific).** Recon runs in waves — fast / broad first (the Copilot has context within minutes), heavy / deep later. The Copilot activates after the fast waves; it does not wait for exhaustive recon.
- **Streaming.** Deep waves continue in the background and feed new findings into the live session as they land (continuous monitoring).
- **Bidirectional — two channels back from the operator (via the Copilot):**
  - **Steering** (a directive): the operator says *where to look* ("go deep on host X") and the engine retargets its firepower there.
  - **Enrichment** (a fact): the operator discovers something recon could not (a working credential, a confirmed behaviour, a new subdomain) and gives it to the Copilot. The Copilot **confirms** it (reasons it against everything known, then verifies with a targeted active check), writes it into the shared graph, and the fact **re-activates exactly the candidates its missing-info unblocks** — flipping them *blocked → ready* — while the expansion loop maps any new surface it opens. One shared model enriched by one engine, **not** a second parallel recon (which on one box only adds contention and a merge problem).
- **Critical-finding escalation.** A high-severity find (exposed credentials, CVSS ≥ 9, or a CVE on the CISA KEV list) interrupts the operator *immediately* rather than waiting its turn — break-glass that alerts the human, never auto-acts.

### 3.4 Maturity gates — practice first, then live

Every capability (a recon module, a model role, a report format, an enrichment flow) moves through the same ladder before it is used on a live engagement:

```text
  build ──▶ unit + fixture tests ──▶ PRACTICE GATE ──────────────▶ LIVE GATE ──────────▶ enabled on
            (deterministic,           run on the practice box set,   operator promotes it,   kind = "real"
             in CI)                   measured against a fixed bar   explicitly, logged
```

- **The practice box set.** A small, labeled set of practice targets (HTB / CTF / own lab VMs) with known ground truth: services, versions, applicable CVEs, expected findings. It lives in the repo as data (`evals/practice_set.toml`) and grows with each phase. The set is the measuring stick, not a leaderboard — nothing is published.
- **The practice gate.** A capability passes when its measured result on the box set clears the bar written *before* the run (for example "≥ 9 of 10 known web endpoints found, ≤ 1 false CVE after validation, zero out-of-scope packets"). A miss is a design finding, fixed before the capability goes further.
- **The live gate.** An explicit operator action (`surfacepilot promote <capability>`) records who promoted what, when, and on which evidence. Until promoted, a capability refuses to run when `engagement.kind = "real"` — the check is in code, not in a habit.
- **Regression.** A promoted capability re-runs its practice-gate eval on every model, prompt, or tool-version change. A regression demotes it automatically to practice-only until it passes again.

### 3.5 Execution capabilities — designed in the Execution & Autonomy Blueprint

Two capability areas sit in the build order. In v2 they were deliberately left operator-owned and undesigned; they are now designed in the **Execution & Autonomy Blueprint** (`blueprints/05_EXEC_AUTO.md`), grounded in how ARTEX, PentAGI, and Decepticon implement execution and autonomy. They remain tracked in `specs/gaps.md` and stay open until their own practice gates pass — a design is not a `1`.

- **G-EXEC — command execution by SurfacePilot** (slot: phase P2, `gate: practice→live`). SurfacePilot runs an offensive command in the sandbox only after the operator confirms the exact rendered argv (an interception gate with allow/deny/**ask** and a deterministic risk score). Until `exec.run` is promoted, the operator executes offensive commands and the Copilot prepares them.
- **G-AUTO — autonomy beyond reconnaissance** (slot: phase P4, practice targets only, `gate: practice-only`). On practice targets only, an operator-armed, budget-bounded loop may chain exploit actions to a definition-of-done, with interrupts for high-risk actions. A code check on `engagement.kind` refuses it off practice, and there is no live gate — it can never run on real work. Everything else here assumes autonomy is fenced to recon (Principle 3).

Both sit behind the guardrails of §5 (scope fail-closed, RoE, egress allowlist, sandbox, ledger) and the maturity gates of §3.4 — they add gates, they remove none. No other section depends on them: every phase in §9 delivers a complete, usable workflow without them. *(The dependent layer — EARS requirements, concrete contracts, and task milestones — is not yet written; see `gaps.md` G-EXEC-SPEC / G-AUTO-SPEC.)*

---

## 4. The Knowledge Layer (the connective tissue)

The knowledge layer is what the two features share. At the program level it is the **connective tissue**; it is owned in depth by the **Knowledge-Architecture Blueprint**. This section fixes only *what it is and how the features use it*, so the seam is unambiguous.

**Four stores, one rule.** The anti-collision rule is **single source of truth per data type** — each kind of knowledge lives in exactly one store, and the boundary is drawn by *what kind* of knowledge it is, not by who is using it.

| Store | Owns (source of truth for) |
|---|---|
| **The graph** (SQLite) | Structured facts — targets, findings, vulns, CVEs, techniques + preconditions, and how they relate |
| **RAG corpus** (sqlite-vec + FTS5) | Raw reference *text* not yet distilled — CVE descriptions, writeups, PoCs, CVSS, tool docs |
| **Hermes memory** (SQLite + FTS5) | Autobiography — what was done, when, in which session (the experience substrate) |
| **Scout** (live feeds) | The outside world / what's new — NVD, OSV, GHSA, the web |

**One graph, two scopes.** The graph is a *single* store partitioned by scope: **engagement-scope** = the live per-target "brain" (this campaign's surface, findings, hypotheses; archived at end), and **general-scope** = target-independent knowledge (vuln classes, techniques, CVE relationships, distilled lessons; durable, grows across engagements). This scope axis is what lets one store hold both the target's facts and the general wiki without them colliding.

**Two graphs inside engagement scope (learned from ARTEX).** The engagement scope holds two linked node families: the **asset graph** — *what exists* (domain → subdomain → IP → service → endpoint; identity and dedup computed by code, never by a model) — and the **exploration graph** — *what was tried, what it produced, and why* (`goal → intent → fact → finding`, with `spawns` / `yields` / `derived_from` / `proves` edges). **Anchors** tie each exploration node to the assets it touched. Anchors give per-asset **test coverage** ("which intents touched this endpoint?") and let the Copilot see what recon — or the operator — already tried, which is what makes the handoff and the enrichment loop precise.

**Two append-only stores beside the graph.** The **evidence store** keeps the raw proof behind each finding — captured HTTP request/response pairs, tool-output slices, screenshots — content-addressed by SHA-256, so a finding cites evidence by hash. The **decision ledger** records every model call (prompt digest, retrieved fact ids, model, reply, tokens) and every tool run (intent, rendered argv, scope verdict, outcome) in sequence, so any answer or finding can be replayed and audited. Both are local SQLite + files; neither is signed (a hash chain is enough for a personal tool).

**How the two features use it — the division that prevents a mess:**

- **Auto-Recon** *populates the engagement scope*: it writes findings (hosts, services, vulns) into the target brain via its deterministic pipeline, and **reads** general-scope knowledge + the corpus + scout to interpret findings and generate candidates. It does **not** write general-scope knowledge.
- **Copilot** *reads everything* and writes two things: operator-confirmed engagement facts, and — via distillation — **general-scope experience** (a confirmed success becomes a durable technique + preconditions). It is the **sole writer of general knowledge**.
- Governed by four rules: single-source-per-type (above); **scope** (engagement vs general); **provenance + validation** (`operator > tool > model`; CVEs validated, answers grounded); and **graph-primary retrieval** (hit the graph first, fall to RAG only on miss / undistilled).

**The flows that connect it** (detailed in the Knowledge-Architecture Blueprint): **ingest** (scout → corpus + fresh CVEs), **retrieve** (graph → RAG → scout), **distill** (Hermes experience → general-scope technique — the experience loop), **promote** (engagement lessons → general scope at engagement end), and **new-CVE** (scout ingest → deterministic match against the live engagement graph → surfaced as a candidate, never auto-exploited).

Everything above is exposed to Hermes as **MCP servers** (`graph_query` / `graph_write`, `scout`, `cve_lookup`), so both features reach it through Hermes's tool routing (§2), not bespoke wiring.

---

## 5. Shared Infrastructure (the rest)

Beneath Hermes (§2) and the knowledge layer (§4) sits the rest of the shared substrate. It is owned here so neither blueprint claims it alone.

- **Model stack — broker-fronted, three roles, one deep-reasoner swap.** A constant local **broker** (`Qwen3-4B`) reads the graph and hands down a *task-scoped brief of pointers* (not crammed facts) to a **deep reasoner** — `Foundation-Sec-8B` (analyst / planner) on **real** work, the cloud **teacher** (`DeepSeek V4`) on **practice** (labs / CTF / HTB / THM) — plus a local uncensored **offense** model (`DeepHat-V1-7B`). Two configs: **real = full local sec-stack, no cloud**; **practice = Qwen3 + V4**. Locals are on-demand, one on the GPU at a time; Hermes points at whichever is loaded. Detail: Copilot Blueprint §4.
- **Resource arbitration — the HardwareArbiter.** With scanners GPU-free (CPU / network) and only one local model resident at a time, GPU contention shrinks to *scheduling turns* among the on-demand local models (broker → analyst → offense) — single-tenant, batched with keep-alive, cooperative (never interrupt a running scan or in-flight inference), with a watchdog and priority queue. Scanners run in parallel, never queuing for the GPU. (On practice the cloud teacher is off-box at no GPU cost; on real work the whole stack is local.) Auto-Recon Blueprint §8.1.
- **Guardrails — the Rules of Engagement (RoE), program-wide.** One `RoE` object, loaded from `engagement.toml`, governs every action recon takes and every command the Copilot suggests. It holds:
  - **Scope** — in-scope / out-of-scope domains, IPs, CIDRs; resolved and gated by `ScopeGate` (resolve-then-pin-IP, fail closed). Unchanged from v1.
  - **Authorized window** — `starts_at` / `ends_at` (bug-bounty programs and pentest contracts have dates). Outside the window, no active traffic leaves the box; passive work and analysis continue.
  - **Budgets** — max expansion depth, max tasks per wave, total recon wall-clock, and model token budgets per engagement. Hitting a budget is a graceful stop with a coverage note.
  - **Noise governor** (learned from ARTEX) — a per-host token bucket: requests per second, burst, max in-flight, jitter, and automatic backoff on HTTP 429/503 or connection resets. Profiles `quiet` / `balanced` / `aggressive`; many bug-bounty programs publish a rate limit, so the program's limit is written into the profile. The governor also renders low-and-slow flags into the Workbench templates.
  - **Program rules** — per-program "do not test" paths, forbidden techniques, and required headers (for example a bug-bounty identification header), applied by the Workbenches.
  The RoE **fails closed** like scope: a missing or unparseable RoE stops active recon.
- **Sandbox — Docker (Hermes's backend), with an egress allowlist.** All tools run in the sandbox, never on the host. The sandbox sits on its own network; its egress is limited to an **allowlist generated from the RoE scope** (resolved IPs + CIDRs), applied through Hermes's Docker egress-proxy plumbing or, where that plumbing cannot express a destination allowlist, a SurfacePilot nftables rule set on the sandbox bridge. This is the second, network-level barrier behind `ScopeGate` (learned from ARTEX's egress guard and Decepticon's two-network design): a tool that follows a redirect or does its own DNS lookup still cannot reach an out-of-scope host. Tool output is treated as hostile input (it comes from adversarial targets).
- **Evidence capture.** Web tools run through a local **recording proxy** inside the sandbox network (mitmproxy in dump mode), so every HTTP exchange a finding rests on is stored in the evidence store by hash (§4).
- **Decision ledger.** Every model call and tool run is appended to the ledger (§4). The ledger is what the operator reads to debug a bad suggestion, and what reports cite.
- **Storage — SQLite-family.** The graph, the vector index, the audit log, Hermes memory, and the engagement state all live in SQLite-family stores — keeping the whole program local-first, file-based, and portable.
- **Model qualification — per-role tests (learned from PentAGI's `ctester`).** Each model seat (broker, analyst, offense, teacher) has a small test suite: strict-JSON output, tool-call format, grammar-constrained fields, domain knowledge checks, and a latency/VRAM record on the reference box. A model enters a seat only when it passes that seat's suite; results are written to `evals/models/<seat>.md`. This turns "models chosen by benchmark, not datasheet" (Copilot §4) into a repeatable command.
- **Vulnerability data — real, local, refreshed.** The CVE validator reads a local **OSV/NVD mirror** (refreshed on a Hermes schedule) plus the **CISA KEV** catalog. KEV membership is a critical-escalation trigger (§3.3). The v1 five-entry seed is retired.
- **Hardware — the reference box.** RTX 3060 12GB / Ryzen 7 7700 / 32GB DDR5 / Pop!_OS. The GPU hosts **one local model at a time** (Ollama, on-demand) — broker (`Qwen3-4B`, ~3GB), analyst (`Foundation-Sec-8B`, ~5GB), or offense (`DeepHat-7B`, ~4.5GB); peak ~5GB of 12GB. On **real** work the whole stack is local; only **practice** reaches the cloud teacher (Copilot §4.2).

### 5.1 Implementation stack (the two-language split)

**Backend: Python.** Model serving (Ollama / llama.cpp), the RAG stack (BGE-M3, sqlite-vec, reranker), the noise filter, the MCP servers, and recon orchestration stay in Python. The time in a recon-and-answer cycle is spent in places Python does not run — model inference (C++/CUDA), the scanners (C / Go binaries), network waits, and SQLite (C) — so a Rust rewrite would buy almost nothing and cost the working v1 code and its tests. Hermes, its plugins, and the MCP SDK (2.x `MCPServer`, formerly `FastMCP`) are Python too.

**Performance rule: profile first, then the smallest fix.** When something is slow, measure it on the reference box first. Try the Python fixes first: streamed parsing, `orjson`, `asyncio` concurrency, SQLite indexes, batching model calls. Only when a profiler shows one function as the bottleneck after that may it move into a **PyO3 Rust extension module** — one function, behind the same Python interface, with the Python version kept as the test oracle. Likely candidates if they ever appear: parsing very large scan output, attack-chain enumeration over a large graph, the noise-filter scorer.

**Frontend: TypeScript → `.mjs` widgets inside the Hermes TUI.** The widgets must be what the Hermes TUI loads: plain ESM JavaScript with no package imports (`sdk.h` is `React.createElement`). SurfacePilot writes them in TypeScript and compiles them with `tsc` to `.mjs` (no bundler), installed into `~/.hermes/tui-widgets/`. Widgets render; they hold no security logic, no model calls, and no scope decisions. They read SurfacePilot state through a **read-only state channel** — a JSON snapshot file the MCP servers rewrite atomically on change, or a local Unix socket (decided by the P0 widget spike, TUI Blueprint §3).

Two rules govern the split: the Python side is **tools + serving that Hermes calls, not a competing orchestrator**; and the **widgets are views, not a core**. The backend stays usable **headless** — from the classic `hermes` CLI, a schedule, or a script — because the widgets only render state that already exists.

---

## 6. Design Principles (enforced constraints)

These ten invariants shape the architecture above. Each is stated as a constraint **and where it is enforced** — they are decisions with a home in the system, not slogans.

1. **Local-first and private.** Target data, plans, and findings stay on the box — an OPSEC stance, not a preference. — *Enforced by:* the model configs — **real work is all-local**; the cloud teacher touches only practice / lab targets, where there is no client data, never real engagement intelligence (§5 model stack).
2. **Human-in-control / skill-amplifier.** The operator executes and verifies; SurfacePilot advises, retrieves, remembers, and reasons — never lets the operator stop understanding their own engagement. — *Enforced by:* the Copilot being advisory (§3.2) and fenced autonomy (below).
3. **Fenced, terminating autonomy.** Only reconnaissance is autonomous on real work, with a definition of done that **stops and hands off**; SurfacePilot never autonomously exploits a client target. Autonomy beyond recon is designed in blueprint 05 (G-AUTO) and fenced to **practice targets only** by a code check on `engagement.kind`, with no path to promote it to real. — *Enforced by:* the Auto-Recon subagent boundary and the handoff (§3.1, §3.3); the practice-only fence (blueprint 05 §5.1).
4. **Authorized-use only.** The RoE (scope, window, budgets, program rules) and the decision ledger run program-wide; scope and RoE **fail closed**; the sandbox egress allowlist is a second, network-level barrier. — *Enforced by:* `ScopeGate` + the RoE object + the sandbox network (§5).
5. **Externalize volatile knowledge.** Tool syntax, CVEs, techniques, and findings live in refreshable stores, never in model weights; the model expresses *intent* and the Workbench renders the command for the installed tool. — *Enforced by:* the knowledge layer (§4) and the category Workbenches (Auto-Recon §4.1).
6. **Cheap-and-deterministic, before *and after* the model.** Parsers, filters, and scope gates run *before* the model so it spends capacity on judgment; deterministic validators run *after* it — wherever the model asserts a checkable fact (a CVE, a named host in an answer), a parser verifies it against a real source before it becomes graph truth. — *Enforced by:* Auto-Recon §5.2 (CVE validation) and Copilot §7 / §4.4 (grounding guard).
7. **Visible, never silent.** Suppressed noise becomes counts; failures become a coverage ledger; gaps are surfaced as decisions. — *Enforced by:* the coverage ledger and operator digests (Auto-Recon; TUI §6).
8. **Continuous, steady-state operation.** A **bounded steady state** (live cost never grows with accumulated volume) and **assume-failure self-healing**; a job is one engagement across many long sessions, not a single bounded run. — *Enforced by:* the long-haul substrate (§7).
9. **Practice first, then live.** No capability runs on a real engagement until it has passed its practice gate on the labeled box set and the operator has promoted it. — *Enforced by:* the maturity gates (§3.4) — a code check on `engagement.kind`, plus automatic demotion on regression.
10. **Evidence for every finding.** A finding without retrievable proof (a captured request/response, a tool-output slice, a hash) is a hypothesis, not a finding; reports cite evidence by hash. — *Enforced by:* the evidence store and the recording proxy (§4, §5); report generation refuses findings without evidence.

---

## 7. Continuous / Long-Haul Operation (the endurance substrate)

Principle 8 made concrete. A marathon run — 24h+, and several per job — breaks session software in three ways: **accumulation** (data and process state grow until the box grinds or OOMs), **dependency failure** (a scanner, the store, or the cloud API *will* fail mid-run), and **recovery** (something *will* interrupt a multi-session job). Six subsystems hold the program in a bounded, self-healing steady state. Each is detailed in the blueprint that owns it; this is the spine.

- **The Custodian — steady-state resource governance.** A supervisory task that caps every resource. Its linchpin is **hot / warm / cold graph tiering**: only the active working set (in-scope, live candidates, recent findings) stays *hot* and queryable; settled / aged / out-of-scope subgraphs compact to cold storage (recoverable). Retrieval, RAG, and live feasibility re-derivation only ever touch the hot set, so **query latency is flat at hour 30 as at hour 1** — the one change that decouples live cost from total volume. Around it: sprint-DAG snapshot + compaction, audit / log rotation, evidence-blob GC (keep hashes, expire raw), and a backend heap watermark. *(Auto-Recon §8.2; graph tiering touches the shared knowledge layer.)* → kills Tier-1 accumulation, Tier-2 growth.
- **The Supervisor — assume-failure self-healing.** Every long-running part (recon orchestrator, each scanner, the model runner, the cloud client, the store) is a *supervised* component with a health probe and restart-from-persisted-state. Includes a **process janitor** (hard per-tool timeouts, mandatory child-reaping, an FD / process budget with backpressure) so a leak or hang is survived by restarting *that component*, not the run. *(Auto-Recon §8.2.)* → kills Tier-1 subprocess / FD / zombie accumulation.
- **The resilient cloud client — the practice teacher as a supervised dependency.** On **practice** engagements, DeepSeek V4 sits behind retry + backoff + jitter, a circuit-breaker, request timeouts, self-throttling, and **runtime degrade to a local reasoner on transient failure**. A lab outage becomes a quiet drop to local reasoning that recovers when the breaker closes. *(Real engagements are all-local — no cloud dependency to supervise. Copilot §4.4.)* → kills the Tier-1 cloud-reliability stall on practice. *(Asterisk: a prolonged outage means degraded local reasoning for its duration — resilient ≠ no quality loss.)*
- **Checkpoint / Resume / Multi-Session — continuity as a designed loop.** On a cadence and at safe points, write a compact recovery point (graph snapshot, bounded engagement state, in-flight sprint status, coverage ledger, reasoner re-attach info). Resume is idempotent — reload, re-run incomplete idempotent sprints, reconnect clients. **Pause = checkpoint + graceful quiesce; resume = load checkpoint**, so a job spans many marathons with clean stops, and a **shift-handoff summary** lets a later session pick up cold. *(Auto-Recon §8.2 + TUI §6.)* → kills Tier-1 resume-at-depth; makes repeated marathons native.
- **Steady-state data hygiene — the Tier-2 killers.** WAL + single-writer queue + Custodian checkpointing (ends "database is locked" / WAL bloat); a **mode / cost-gated reconciliation pass** — passive timestamp aging always, but *active* re-verification (re-probe "does this credential still work?") only in loud mode, rate-limited, and **suppressed under stealth or saturation-backoff**; **adaptive noise-filter recalibration** on a rolling window; a **fact-precedence rule** (`operator-confirmed > tool-observed > model-asserted`; a lower-authority writer flags, never overrides) with **snapshot reads** for feasibility re-derivation; and a **write-back gate keyed on verification / corroboration — not self-reported confidence** — so a possibly-hallucinated fact is quarantined, down-weighted, and re-verified-or-expired rather than silently becoming ground truth — paired with **bounded, re-grounded copilot context**. *(Auto-Recon §8.2; Copilot §4.4 / §6.3.)* → kills Tier-2. *(Asterisk: contains hallucination propagation to near-none; can't lower the model's source rate.)*
- **Saturation, backpressure & sustainability — Tier-3, as low as it goes.** A recon **saturation state** (when deep waves stop yielding, back off to low-frequency monitoring, ramp up only on enrichment / change) ends "20 hours burning the GPU for noise"; re-recon **trigger coalescing** (debounce / merge) bounds the backlog; **VRAM-swap hygiene** (cleanup between swaps + CUDA-context health check) keeps hundreds of model swaps clean; and the human layer gets **digests over firehose** (periodic "what changed / newly actionable / needs you" rollups, alert batching that *widens* over a long run, a "since you were away" summary) plus **sustainable-pace pacing** (cap sustained GPU / CPU so a consumer box isn't pinned at 100% for 24h). *(Auto-Recon §8.2; TUI §6.)* → drives Tier-3 low; protects the machine and the operator.

**Honest bottom line.** Tier 1 and 2 go to near-none (bounded steady state + supervised self-healing are exactly what that requires), with two irreducible asterisks: cloud reasoning *degrades rather than stalls* under a long outage, and hallucination is *contained, not eliminated*. Tier 3 is minimized but not zero — sustained load wears hardware and fatigue wears the operator; software reduces both as far as it can, the rest is physics and biology.

---

## 8. The Blueprints (scope boundaries)

| Owned by | Document |
|---|---|
| Program architecture, the Hermes build model, integration, shared infrastructure, principles | **This Main Proposal** (source of truth) |
| Retrieval / reasoning loop, memory, graph schema, anti-laziness, skills, RAG stack, datasets, copilot self-security | **Copilot Blueprint** |
| Modular recon domains, the recon pipeline (normalize → filter → interpret → correlate), wave workflow, the Workbenches / tool management, failure handling, hostile-output defense, the HardwareArbiter's recon side | **Auto-Recon Blueprint** |
| The knowledge layer in depth — the four stores, the scope model, the five flows, and how each feature reads / writes it | **Knowledge-Architecture Blueprint** *(new)* |
| The frontend: the Hermes TUI widgets (recon side rail, modal focus views), the state channel, screens, interactions | **TUI Blueprint** (v2.0 — widgets) |
| Command execution by SurfacePilot and autonomy beyond recon — the interception gate, the risk model, the practice-only autonomous loop | **Execution & Autonomy Blueprint** (G-EXEC, G-AUTO) |
| Requirements, concrete contracts, and the phased build plan for the full program | `specs/requirements.md` · `specs/design.md` · `specs/tasks.md`; open items in `specs/gaps.md` |

When a blueprint describes the *seam* (the handoff, shared models, shared scope / audit, the arbiter, the knowledge layer), this Main Proposal is the authority; the blueprint defers to it.

---

## 9. Program-Level Build Sequencing

**Daily-workflow increments, each behind the maturity gates.** The v1 thin slice (`specs/archive/v1-thin-slice/`) proved the core loop. From here, each phase delivers one complete workflow the operator can use, ordered by the operator's real work — bug bounty first, paid pentests next, practice always as the test bench. Every phase ends with its **practice gate** and then its **live gate** (§3.4). The detailed milestones and checkpoints are in `specs/tasks.md`.

```text
P0 Foundation close-out ─▶ P1 Bug-bounty web loop ─▶ P2 Depth on the web loop
                                                              │
P5 Breadth + long-haul ◀── P4 [G-AUTO practice-only] ◀── P3 Paid pentest
each phase:  build ─▶ practice gate ─▶ live gate
```

1. **P0 — Foundation close-out.** Close the v1 reference-box gaps: real models on the 3060 (VRAM watch; the interpretation N/M/K bar on the practice box set); the OSV/NVD mirror + CISA KEV; the Hermes version pin + contract test; per-role model tests; the decision ledger; schema v2 migration; the **widget spike** (`/recon` rail + the state channel).
2. **P1 — Bug-bounty web loop.** RoE v2 (window, budgets, noise governor, program rules); the sandbox network + egress allowlist; web breadth (passive subdomain enum, DNS resolution, HTTP probing, crawling, content discovery, template scanning); noise filter v1; the exploration graph + anchors; evidence capture through the recording proxy; critical escalation incl. KEV; the bug-bounty report; widgets `/recon`, `/recon-web`, `/cov`, `/report`.
3. **P2 — Depth on the web loop.** The broker seat (Qwen3) + the brief-of-pointers retrieval; exploit candidates with conditions (computed feasibility); the advisory attack-path brainstorm (operator executes); the `/found` confirm-and-enrich loop; manual **retest records** (the operator re-runs a finding and records *still reproducible / fixed / cannot confirm*); hybrid RAG v1. *(Command execution by SurfacePilot — G-EXEC, blueprint 05 — may land in this phase behind its interception gate and practice→live gate; until `exec.run` is promoted, the operator executes.)*
4. **P3 — Paid pentest.** Network depth and the AD domain (BloodHound CE collection and ingest, SMB/LDAP/Kerberos enumeration); the pentest report (executive summary, findings with evidence and retest status, coverage appendix); `/recon-net` and `/recon-ad`; digest, handoff, checkpoint/resume.
5. **P4 — autonomy beyond recon, practice targets only (G-AUTO, blueprint 05).** The operator-armed, budget-bounded exploit loop with interrupts; fenced to `kind = "practice"` by a code check; `auto.exploit` has a practice gate and no live gate.
6. **P5 — Breadth + long-haul.** Cloud and app domains; the remaining long-haul layer (§7: Custodian tiering, Supervisor, saturation, reconciliation, pacing); Red-stealth mode; general-scope distillation and curation.

Rationale: the operator gets a usable bug-bounty tool at the end of P1 and a usable pentest tool at the end of P3, instead of waiting for every layer. Cross-cutting parts — evidence, the ledger, the RoE, the gates — arrive in P0–P1 because every later workflow depends on them. The long-haul layer stays late because endurance can only be hardened once there are real sessions to run long, but its cheap Tier-1 pieces (WAL + write queue, checkpoint/resume) arrive when a phase first needs them.

---

## 10. Open Questions (program-level)

- **Frontend — resolved (v3.0): Hermes TUI widgets.** The ACP / Rust TUI plan is retired (§2). *Remaining build-time check:* the P0 widget spike confirms that a widget can read the state channel (`node:fs` or `node:net` imports inside a widget file) and that a rail of ~40 columns is readable for the recon overview.
- **G-EXEC and G-AUTO (§3.5).** Designed in blueprint 05 (grounded in ARTEX / PentAGI / Decepticon). Open until their practice gates pass; their EARS requirements, contracts, and task milestones are not yet written (`gaps.md` G-EXEC-SPEC / G-AUTO-SPEC).
- **Egress allowlist mechanism.** Whether Hermes's Docker egress proxy can enforce a destination allowlist, or SurfacePilot must add its own nftables rules on the sandbox bridge. Decided in P1 by test.
- **Multi-engagement program state.** Several bug-bounty programs run in parallel in daily use. Engagement isolation is defined (scope class, per-engagement DB); a switcher and a cross-program digest are open (P3).
- **Naming.** "SurfacePilot" is the working program name; finalize when convenient.
