# SurfacePilot — Requirements (full program, v2)

## Introduction

This is the requirements spec for **SurfacePilot as a whole**: a personal, daily-use tool for authorized bug-bounty and penetration-testing work, with CTF / HTB / lab targets as its practice ground and test bench. It replaces the v1 thin-slice requirements (archived in `specs/archive/v1-thin-slice/requirements.md`). The v1 slice proved the core loop — scope → recon → normalize → interpret (CVE-validated) → graph → grounded answer — and every v1 requirement that still holds is carried forward here.

The five blueprints in `specs/blueprints/` are the source of truth for the architecture (Main Proposal v3.0 wins on any seam). This document turns them into testable requirements; `design.md` gives the concrete contracts; `tasks.md` gives the build order; `gaps.md` tracks what is not yet real.

**Conventions.**
- Acceptance criteria use EARS form (WHEN / IF / WHILE … THEN the system SHALL …).
- Each requirement carries a **phase tag** (`P0`–`P5`, the program phases in Main Proposal §9) and a **gate tag**: `gate: practice→live` (must pass its practice gate, then be promoted, before use on `kind = "real"`), `gate: practice-only`, or `gate: always` (a guardrail that is active from the moment it exists, on every engagement kind).
- `[v1]` marks a criterion carried from the v1 slice and already implemented; it must stay green.

**Execution capabilities.** Command execution by SurfacePilot against a target (**G-EXEC**, P2) and autonomy beyond reconnaissance (**G-AUTO**, P4, practice targets only) are specified in **section H**, from the Execution & Autonomy Blueprint (`blueprints/05_EXEC_AUTO.md`). No requirement in sections A–G depends on them. Until `exec.run` is promoted, **the operator executes offensive commands; SurfacePilot prepares them**; `auto.exploit` never runs on `kind = "real"`.

**Reference hardware:** RTX 3060 12GB / Ryzen 7 7700 / 32GB DDR5 / Pop!_OS.

---

## A. Guardrails (always on)

### Requirement 1 — Engagement scope (P0 · gate: always)
**User story:** As the operator, I want every active action checked against the authorized scope, so SurfacePilot can never touch an out-of-scope asset.

1. `[v1]` WHEN an engagement starts THEN the system SHALL require a target and an explicit in-scope definition (domains / wildcard domains / IPs / CIDRs) before any tool executes.
2. `[v1]` WHEN a recon action targets a hostname THEN the system SHALL resolve it itself, gate each resolved IP, and pass only in-scope IPs to the tool.
3. `[v1]` IF a scope check errors or is ambiguous THEN the system SHALL treat the asset as out of scope and SHALL NOT execute (fail closed).
4. `[v1]` WHEN an out-of-scope asset is discovered mid-recon THEN the system SHALL record it as `skipped-out-of-scope` and continue without touching it.
5. WHEN the Copilot suggests a command that names a host, IP, or URL THEN the system SHALL scope-check every named target and SHALL mark any out-of-scope target in the suggestion as `OUT OF SCOPE — do not run`.

### Requirement 2 — Rules of Engagement (P1 · gate: always)
**User story:** As the operator, I want the program's or contract's rules enforced in code, so a long recon run respects dates, rate limits, and forbidden areas without me watching it.

1. WHEN an engagement is loaded THEN the system SHALL load an RoE with: scope, authorized window (`starts_at`, `ends_at`, timezone), budgets (max depth, max tasks per wave, total recon wall-clock, model-token budget), noise profile, and program rules (`exclude_paths`, `forbidden_intents`, `required_headers`).
2. IF the RoE is missing, unparseable, or internally inconsistent (e.g. `ends_at` before `starts_at`) THEN the system SHALL refuse active recon (fail closed) and SHALL say which field is wrong.
3. WHILE the current time is outside the authorized window THEN the system SHALL send no active traffic to the target; passive steps and analysis MAY continue; the operator SHALL be alerted when the window closes and when it opens.
4. WHEN a budget is exhausted THEN the system SHALL stop the affected work gracefully and record a coverage note naming the budget.
5. WHEN an intent would touch a path in `exclude_paths` or is listed in `forbidden_intents` THEN the system SHALL skip it and record the rule that blocked it.
6. WHEN a web tool sends HTTP requests THEN the system SHALL add every `required_headers` entry to every request.

### Requirement 3 — Noise governor (P1 · gate: always)
**User story:** As the operator, I want request rates capped per host and backed off automatically, so I stay inside program rate limits and do not harm the target.

1. WHEN any tool sends traffic to a target host THEN the system SHALL apply a per-host token bucket (`rps`, `burst`, `max_in_flight`, `jitter_ms`) from the active noise profile (`quiet` / `balanced` / `aggressive`).
2. WHEN a host returns HTTP 429 or 503, or resets connections repeatedly THEN the system SHALL reduce that host's rate (halve, down to a floor) and recover it gradually only after a quiet interval.
3. WHEN a Workbench renders a tool command THEN the renderer SHALL translate the profile into the tool's own rate and concurrency flags; the model SHALL NOT set them.
4. IF `kind = "real"` AND the profile is `aggressive` AND the program rules do not allow it THEN the system SHALL refuse the profile.
5. WHEN a host enters backoff THEN the system SHALL record it as defensive intel on that asset.

### Requirement 4 — Sandbox and egress allowlist (P1 · gate: always)
**User story:** As the operator, I want tools isolated from my host and unable to reach anything out of scope, so a tool bug or a hostile target cannot cause harm.

1. WHEN any recon tool runs THEN it SHALL run inside the Docker sandbox (Hermes Docker backend), never on the host.
2. WHEN the sandbox starts for an engagement THEN its network egress SHALL be limited to an allowlist generated from the RoE scope (resolved IPs + CIDRs, plus DNS resolvers needed for resolution).
3. WHEN the scope changes THEN the system SHALL regenerate the allowlist before the next active step.
4. WHEN the allowlist drops a connection THEN the system SHALL log a scope incident (destination, tool, intent) and show it to the operator.
5. The sandbox network SHALL NOT reach the SurfacePilot stores, the model server, or the host's other services.
6. IF the sandbox or its allowlist cannot be established THEN the system SHALL refuse active recon (fail closed).

### Requirement 5 — Hostile tool output (P0 · gate: always)
1. `[v1]` WHEN tool-derived text reaches a model THEN it SHALL be delimiter-wrapped as untrusted data, embedded delimiters stripped, with an instruction to extract facts only.
2. `[v1]` WHEN parsing tool output THEN parsers SHALL be hardened (bounded sizes, safe XML parsing) and SHALL treat malformed output as a failed or partial task, never a crash.
3. WHEN scouted web content is ingested THEN it SHALL be stored as untrusted with provenance, and SHALL never be executed.

---

## B. Foundation (P0)

### Requirement 6 — Hermes integration (P0 · gate: always)
1. The system SHALL pin one Hermes version, recorded in the repo.
2. WHEN a Hermes upgrade is proposed THEN a contract test SHALL verify: SurfacePilot MCP servers register and are callable; the SurfacePilot skill loads and its commands are available; the Docker backend starts with the egress allowlist applied; every SurfacePilot widget loads. The upgrade SHALL NOT be adopted unless the contract test passes.
3. `[v1]` The SurfacePilot tools SHALL be MCP servers and a skill driven by Hermes — no second orchestrator.

### Requirement 7 — Model layer and residency (P0 · gate: practice→live)
1. `[v1]` WHEN a local model is needed THEN exactly one local model SHALL be resident on the GPU at a time, loaded on demand.
2. `[v1]` WHEN recon tools run THEN they SHALL NOT require the GPU.
3. `[v1]` WHEN `kind = "practice"` THEN the reasoning seat MAY use the cloud teacher (DeepSeek V4); WHEN `kind = "real"` THEN no engagement data SHALL leave the box, and there SHALL be no configuration that sends a real engagement to the cloud.
4. `[v1]` WHEN the cloud teacher fails on practice THEN the system SHALL fall back to a local reasoner and report which reasoner answered.
5. WHEN a model is proposed for a seat (broker, analyst, offense, teacher) THEN it SHALL pass that seat's test suite (strict JSON / grammar compliance, tool-call format, seat knowledge checks) and its peak VRAM and latency SHALL be recorded on the reference box before it is used.

### Requirement 8 — Real vulnerability data (P0 · gate: always)
1. WHEN the CVE validator runs THEN it SHALL read a local OSV/NVD mirror (not the v1 five-entry seed).
2. WHEN the mirror is refreshed (on a schedule) THEN the system SHALL record the refresh time and the record count; IF the mirror is older than a configured maximum age THEN the system SHALL warn the operator.
3. The system SHALL keep a local copy of the CISA KEV catalog, refreshed on the same schedule, and SHALL expose KEV membership per CVE.
4. `[v1]` IF no CVE source is available THEN the validator SHALL drop every model-asserted CVE (fail safe) and SHALL warn that validation is degraded.

### Requirement 9 — Decision ledger (P0 · gate: always)
**User story:** As the operator, I want a replayable record of every model call and tool run, so I can see why SurfacePilot said or did something.

1. WHEN any model call completes THEN the system SHALL append a ledger row: seat, model, prompt digest, retrieved fact ids, reply, grounding-guard result, token counts, timestamp.
2. WHEN any tool run completes THEN the system SHALL append a ledger row: intent, typed parameters, rendered argv, gated IPs, RoE verdict, outcome class, evidence hashes, timestamp.
3. Each ledger row SHALL carry the hash of the previous row; WHEN the chain is verified THEN any edited or removed row SHALL be detected.
4. WHEN the operator asks `/why <id>` THEN the system SHALL show the ledger chain behind that answer or finding.
5. WHEN any writer (recon, Copilot, or operator through `/found`, `/retest`, distillation) commits an authoritative graph write THEN the system SHALL append a `write` ledger row (node or edge, before/after values, provenance class, writer, cause) through the single writer path, so the complete write history sits in one hash chain.
6. WHEN the graph is rebuilt by replaying the `write` rows of an engagement THEN the result SHALL equal the live graph. The recon sprint-block history SHALL be treated as lineage and checkpoint structure, not as a complete event source.

### Requirement 10 — Maturity gates (P0 mechanism · gate: always)
1. The system SHALL keep a labeled practice box set (`evals/practice_set.toml`): per target, its kind, ground truth (services, versions, expected findings, applicable CVEs), and per-capability pass bars written before any run.
2. WHEN a capability's practice eval is run THEN the system SHALL record the measured result against its bar.
3. IF a capability has not been promoted THEN it SHALL refuse to run WHEN `kind = "real"`, with a message naming the capability.
4. WHEN the operator runs `/promote <capability>` THEN the system SHALL require a passing practice result newer than the capability's last change, and SHALL record who promoted it, when, and on which result.
5. WHEN a model, prompt, or tool version that a promoted capability uses changes THEN its practice eval SHALL re-run; IF it fails THEN the capability SHALL be demoted to practice-only automatically and the operator alerted.

---

## C. Recon (P0–P3, P5)

### Requirement 11 — Workbench execution (P0/P1 · gate: practice→live per intent)
1. `[v1]` WHEN recon runs THEN every tool SHALL be reached through a category Workbench intent with typed parameters; callers (pipeline or model) SHALL NOT emit raw commands or flags.
2. `[v1]` WHEN a tool runs THEN it SHALL have a wall-clock timeout and its child process SHALL be reaped.
3. `[v1]` WHEN a tool is missing THEN the system SHALL record a capability gap with an install hint and continue.
4. `[v1]` WHEN a tool fails THEN the outcome SHALL be classified (transient / permanent / partial / empty) and recorded; transient failures SHALL be retried with bounded backoff.
5. WHEN a capability's primary tool is unavailable THEN the Workbench SHALL try the next tool in its fallback list before recording a gap.
6. WHEN a tool's installed version changes THEN a contract self-test (run against a fixture) SHALL confirm the output still parses into the expected finding shape; IF it fails THEN the intent SHALL be marked degraded in the intent catalog.

### Requirement 12 — Web and OSINT recon (P1 · gate: practice→live)
1. WHEN web recon runs THEN the system SHALL provide the intents `enumerate_subdomains` (passive), `resolve_hosts`, `discover_services`, `probe_web`, `crawl`, `discover_content`, and `check_known_vulns`, in waves W0 (passive) → W1 (fast active) → W2 (deep, aimed at W0/W1 results).
2. `[v1]` WHEN service discovery finds open ports THEN `probe_web` SHALL probe all of them, not only ports labeled http/https.
3. WHEN W1 completes THEN the Copilot SHALL be able to answer over the W0/W1 surface while W2 continues.
4. WHEN W2 intents are planned THEN they SHALL target only assets W0/W1 marked interesting or the operator steered to.

### Requirement 13 — Normalization and identity (P0 · gate: always)
1. `[v1]` Tool output SHALL be parsed deterministically into typed findings, preferring structured output.
2. `[v1]` Asset identity SHALL be `(canonical_host, port)` (plus `url_path` for web endpoints), with IP and hostname unified; the service label SHALL be an attribute; re-runs SHALL be idempotent.

### Requirement 14 — Noise filter (P1 · gate: practice→live)
1. WHEN normalized findings exist THEN a non-LLM filter SHALL deduplicate, drop rule-listed routine items, and score the rest for density/novelty before interpretation.
2. WHEN findings are suppressed THEN the system SHALL keep aggregate counts per kind and pass a one-line summary forward; nothing SHALL be deleted.
3. IF the filter is uncertain about a finding THEN it SHALL pass the finding forward (over-include).

### Requirement 15 — Interpretation (P0 · gate: practice→live)
1. `[v1]` WHEN findings are interpreted THEN every model-asserted CVE SHALL be validated (exists, matches product/version) before storage; non-existent IDs dropped, mismatches flagged.
2. WHEN interpretation runs on the practice box set THEN it SHALL meet the N/M/K bar recorded in `practice_set.toml` (≥ N of M known services identified, ≤ K false CVEs after validation) before promotion.
3. WHEN a validated CVE is in the KEV catalog THEN the interpretation SHALL mark it `kev`.

### Requirement 16 — Critical-finding escalation (P1 · gate: always once recon runs)
1. WHEN a finding has CVSS ≥ 9, a validated CVE in KEV, exposed credentials or secrets, or an unauthenticated admin surface THEN the system SHALL alert the operator immediately (transcript line + alert card), ahead of routine findings.
2. The system SHALL NOT act on a critical finding automatically.
3. WHEN non-critical notices occur THEN the system SHALL batch them into the digest.

### Requirement 17 — Coverage ledger (P1 · gate: always)
1. `[v1]` WHEN recon runs THEN the system SHALL record per intent: attempted / succeeded / failed / skipped, with the reason.
2. WHEN an intent is skipped by an RoE rule THEN the coverage entry SHALL name the rule.
3. WHEN the operator asks for coverage THEN the system SHALL show it per asset (via anchors) and per intent.

### Requirement 18 — Network and AD recon (P3 · gate: practice→live)
1. WHEN network recon runs THEN the system SHALL provide full-port service discovery, OS guess, and protocol enumeration (SMB, LDAP, Kerberos, SNMP) as intents.
2. WHEN AD recon runs with operator-supplied credentials THEN the system SHALL collect AD data (BloodHound CE collection) and ingest users, groups, computers, ACL paths, SPNs, AS-REP-roastable accounts, shares, and trusts into the asset graph.
3. WHEN AD credentials are not supplied THEN AD intents that need them SHALL be recorded as `blocked: needs credential`, so a later `/found` credential re-activates them.

### Requirement 19 — Later recon domains (P5 · gate: practice→live)
1. The system SHALL add cloud (public storage exposure, exposed services, config review with operator-supplied credentials) and apps (mobile/binary static analysis) modules as Workbenches using the same pipeline.
2. The system SHALL add a Red-stealth policy layer (quiet profile, passive-first, scope-minimal touching) over the same modules.
3. The system SHALL add W3 continuous monitoring with a saturation backoff.

---

## D. Knowledge (P0–P2, P5)

### Requirement 20 — Graph store and schema v2 (P0 · gate: always)
1. WHEN the schema is migrated to v2 THEN all v1 data SHALL be preserved and the migration SHALL be versioned and repeatable.
2. The engagement scope SHALL hold an **asset graph** (root_domain, subdomain, host, service, web_endpoint, app) and an **exploration graph** (goal, intent, fact, finding, retest, note) joined by **anchors** (node ↔ asset).
3. `[v1]` All writes SHALL go through one writer path in SQLite WAL mode.
4. Every node SHALL carry provenance class (`operator-confirmed` > `tool-observed` > `model-asserted`), scope class (`engagement` / `general`), and timestamps; a lower-authority writer SHALL flag, never overwrite, a higher-authority fact.
5. *(P2)* WHEN evidence or a fact becomes stale, contradicted, superseded, or unavailable (including a retest outcome `fixed`) THEN the system SHALL follow its provenance edges (`derived_from`, `proves`, `satisfies`) and mark every dependent conclusion (finding, interpretation, precondition input, report item) `stale` with the cause; it SHALL NOT delete them.
6. *(P2)* WHEN the operator views or reports a conclusion marked `stale` THEN the system SHALL show the cause and the upstream item that changed.

### Requirement 21 — Exploration graph writes (P1 · gate: always once recon runs)
1. WHEN recon starts a wave or obeys a steering directive THEN it SHALL write a `goal` node.
2. WHEN a Workbench intent runs THEN the system SHALL write an `intent` node (`goal —spawns→ intent`) with parameters, RoE verdict, and outcome, anchored to the assets it touched.
3. WHEN an intent yields findings THEN each SHALL be written as a `fact` (`intent —yields→ fact`), anchored to its asset.

### Requirement 22 — Evidence store (P1 · gate: always once recon runs)
1. WHEN a web tool runs THEN its HTTP(S) traffic SHALL pass through the recording proxy, and each exchange SHALL be stored content-addressed by SHA-256.
2. WHEN a finding is stored THEN it SHALL reference at least one evidence hash (an exchange or a tool-output slice).
3. WHEN evidence contains secrets THEN it SHALL be marked `sensitive`, and views and reports SHALL mask it by default.
4. WHEN a body exceeds the size cap THEN it SHALL be truncated with the original length recorded.

### Requirement 23 — Precondition model and candidates (P2 · gate: practice→live)
1. The graph SHALL support `technique` (with structured preconditions), `credential`, `defense`, and `cve` nodes, and the edges `exploits`, `depends_on`, `satisfies`, `mitigated_by`, `failed_on`, `variant_of`, `superseded_by` (Copilot §6).
2. WHEN candidate feasibility is requested THEN it SHALL be computed live from current graph state (ready / conditional-needs-X / blocked-by-defense), never stored.
3. WHEN a fact that satisfies a precondition is added THEN every candidate it affects SHALL re-derive.
4. WHEN a precondition is evaluated THEN its state SHALL be exactly one of: `satisfied` (supported by verified evidence), `unsatisfied` (evidence shows it does not hold), `unknown` (not enough evidence), `conflicted` (observations disagree), or `stale` (once supported, the support is now stale per R20.5).
5. Preconditions SHALL be composable with explicit `all_of` (AND), `any_of` (OR), and `not` operators; graph reachability alone SHALL NOT be used as logical satisfaction.
6. IF no evidence covers a precondition THEN its state SHALL be `unknown`, never `unsatisfied`; `unsatisfied` SHALL require an explicit negative fact (tool-observed or operator-confirmed).
7. WHEN feasibility is derived THEN it SHALL be `ready` only if the precondition tree is `satisfied` and no applicable defense blocks it; `blocked` if the tree is `unsatisfied` or a defense applies; otherwise `conditional`, listing each `unknown`, `conflicted`, or `stale` leaf that keeps it from `ready`.

### Requirement 24 — Retrieval and RAG (P2 · gate: practice→live)
1. `[v1]` WHEN the Copilot answers THEN it SHALL retrieve facts from the graph first.
2. WHEN the broker seat is in use THEN it SHALL hand the reasoner a brief of fact ids / graph references, and the reasoner SHALL dereference them from the graph.
3. WHEN the graph misses THEN hybrid retrieval (dense + lexical, reranked) over the local corpus SHALL be used; retrieved corpus text SHALL be marked as reference text, not as engagement fact.
4. WHEN a brief is built for the reasoner THEN deterministic code (not the broker model) SHALL inline a **mandatory** section: the RoE constraints and scope status of every asset in question, every fact whose state decides a candidate or claim the answer depends on, and every `conflicted` or `stale` mark among them. The broker's pointer refs SHALL be supplementary only.
5. IF the brief exceeds the reasoner's context budget THEN supplementary refs SHALL be trimmed first and mandatory items never; IF the mandatory section alone exceeds the budget THEN the answer SHALL say that it is incomplete.
6. WHEN the deterministic precondition layer (R23.4–23.7) is proposed for promotion THEN it SHALL be compared on a fixed question set against (a) hybrid RAG only and (b) graph-first retrieval + RAG, measuring answer correctness, evidence coverage, unsupported assertions (guard flags), context tokens, latency, and peak memory. It SHALL be kept only if it beats (b) on correctness or unsupported assertions within the P2 latency and memory budgets; otherwise the result SHALL be recorded in `gaps.md` with a decision.

### Requirement 25 — General scope and distillation (P5 · gate: practice→live)
1. WHEN the operator confirms a success THEN the Copilot SHALL propose a `general`-scope technique node with preconditions, stripped of engagement identifiers; it SHALL be written only after operator confirmation.
2. WHEN a distilled lesson is retrieved in another engagement THEN it SHALL be ranked below tool-observed facts and re-validated against the current target.

---

## E. Copilot (P0–P3)

### Requirement 26 — Grounded answers (P0 · gate: practice→live)
1. `[v1]` WHEN the operator asks a question THEN the answer SHALL be grounded in retrieved facts, cite them, and pass the deterministic grounding guard (hosts, ports, CVEs not in the fact set are marked `[unverified: …]`).
2. `[v1]` IF no relevant facts exist THEN the system SHALL say so plainly.
3. WHEN an answer names a parameter, endpoint, or credential principal THEN the grounding guard SHALL check those entity types too.

### Requirement 27 — Advisory attack-path brainstorming (P2 · gate: practice→live)
1. WHEN the operator asks for paths THEN the system SHALL enumerate candidate chains from the precondition graph (bounded depth and branching) and rank them by feasibility with defenses factored in.
2. WHEN a path is presented THEN each step SHALL name its preconditions, their status, the evidence behind met ones, and the command the operator could run — scope-checked per Requirement 1.5.
3. The system SHALL present paths as advice; the operator SHALL execute.

### Requirement 28 — Enrichment (`/found`) (P2 · gate: practice→live)
1. WHEN the operator submits a hands-on finding THEN the Copilot SHALL check it for consistency with known facts, ask the operator for the verification result, and write it as `operator-confirmed` with any evidence the operator attaches.
2. WHEN the fact is written THEN candidates it satisfies SHALL re-derive, and recon intents blocked on it SHALL be re-queued (RoE-checked).

### Requirement 29 — Retest records (P2 · gate: always)
1. WHEN the operator runs `/retest <finding>` THEN the system SHALL show the finding, its evidence, and the recorded reproduction steps.
2. WHEN the operator records an outcome THEN the system SHALL store a `retest` node (`still_reproducible` / `fixed` / `cannot_confirm`, note, date, new evidence hashes) linked to the finding, without modifying the original finding or its evidence.

### Requirement 30 — Reports (P1 bug bounty, P3 pentest · gate: practice→live)
1. WHEN the operator requests a bug-bounty report for a finding THEN the system SHALL generate Markdown with: title, asset, severity (CVSS vector from operator-confirmed fields), summary, steps to reproduce, evidence (masked where sensitive), impact, remediation.
2. WHEN the operator requests a pentest report THEN the system SHALL generate Markdown (and PDF via a local converter) with: executive summary, scope and RoE, methodology and coverage appendix, findings by severity with evidence and latest retest status.
3. IF a finding has no evidence THEN the report SHALL exclude it from findings and list it under "unverified observations".
4. WHEN a model writes report prose THEN the prose SHALL pass the grounding guard; model-only leads SHALL be labeled **not verified**.
5. The system SHALL NOT submit or send a report anywhere; it SHALL write files for the operator to review.

### Requirement 31 — Engagement continuity (P3 · gate: always)
1. WHEN the operator runs `/pause` THEN the system SHALL checkpoint (graph snapshot reference, in-flight intents, coverage, RoE) and quiesce; `/resume` SHALL reload and re-run incomplete idempotent intents.
2. WHEN the operator runs `/digest` THEN the system SHALL summarize what changed, what is newly actionable, and what needs a decision since the last digest.
3. WHEN the operator runs `/handoff` THEN the system SHALL write a Markdown shift summary to the engagement folder.
4. WHEN several engagements exist THEN no engagement-scope fact, evidence, or ledger row SHALL appear in another engagement's retrieval, views, or reports.

---

## F. Frontend (P0 spike, P1–P3)

### Requirement 32 — Hermes TUI widgets (P0 spike, P1 · gate: always)
1. The frontend SHALL be `hermes --tui` plus SurfacePilot widget apps written in TypeScript and compiled to `.mjs` without package imports.
2. WHEN `/recon` is toggled THEN an ambient rail widget SHALL show engagement, window state, noise profile, wave progress, alert count, surface by category, coverage, and health, updating within 1 s of a state change.
3. WHEN the state channel has not updated for 10 s THEN widgets SHALL show `stale` and SHALL NOT crash the TUI.
4. Widgets SHALL hold no write path; every action SHALL go through the composer (commands or prose) to Hermes.
5. WHEN the classic `hermes` CLI is used THEN every widget view SHALL have a text command equivalent.
6. Focus views (`/recon-web` P1; `/recon-net`, `/recon-ad` P3), `/cov`, `/evidence`, `/why`, `/report`, `/digest`, and the `/alerts` card SHALL be provided per TUI Blueprint §5.

---

## G. Engineering (all phases)

### Requirement 33 — Honest failure and observability (always)
1. `[v1]` WHEN any step fails THEN the system SHALL degrade coverage, never correctness; partial runs SHALL persist and be answerable.
2. `[v1]` WHEN recon completes THEN the system SHALL emit a coverage summary.
3. Every claim of "done" in `tasks.md` SHALL cite evidence (a test, a recorded practice-gate result, or a ledger excerpt); anything not proven SHALL be a line in `gaps.md`.

### Requirement 34 — Performance discipline (always)
1. WHEN a performance problem is suspected THEN it SHALL be measured on the reference box before any change.
2. A component SHALL move to a PyO3 Rust extension only after profiling shows it as the bottleneck after Python-level fixes; the Python version SHALL remain as the test oracle.

---

## H. Execution capabilities (G-EXEC P2, G-AUTO P4)

Source: Execution & Autonomy Blueprint (`blueprints/05_EXEC_AUTO.md`). Both capabilities add gates behind the section A guardrails; neither removes one.

### Requirement 35 — Command execution by SurfacePilot / G-EXEC (P2 · gate: practice→live)
**User story:** As the operator, I want SurfacePilot to run an offensive command only after I confirm the exact command, so I stay the decision-maker for every action.

1. WHEN SurfacePilot would run an offensive command THEN the system SHALL evaluate it through an interception gate whose verdict is `allow`, `deny`, or `ask`, and the default for an offensive command SHALL be `ask`.
2. WHEN the verdict is `ask` THEN the system SHALL render the full argv, extract every target, compute a deterministic risk report, and SHALL NOT run the command until the operator confirms it.
3. WHEN the gate parses a command THEN it SHALL parse compound and nested forms (`&&`, `|`, `;`, `$( )`, `-c` payloads) with a real shell parser, and IF the parse hits a bound or fails THEN it SHALL treat the command as out-of-scope and high-risk (fail closed).
4. The risk report SHALL be computed without a model, from the parsed argv, and SHALL carry a level of `low`, `medium`, or `high`; an unparseable command SHALL be `high`.
5. WHEN the operator confirms a command THEN the confirmation token SHALL bind to the hash of the previewed command; IF the command to run does not match that hash THEN the system SHALL refuse it.
6. WHEN a confirmed command runs THEN it SHALL run inside the sandbox with a mandatory wall-clock timeout, bounded captured output, and a full ledger entry (argv, scope verdict, risk level, outcome); a timeout SHALL abort and reap the process tree.
7. The system SHALL NOT batch confirmations, remember a prior choice, or pre-authorize a command class; each offensive command SHALL be one confirmation.
8. The execution tool SHALL be reachable only through an operator command; the skill SHALL instruct Hermes never to call it autonomously.
9. `exec.run` SHALL refuse on `kind = "real"` until the operator promotes it; promotion SHALL NOT remove the per-command confirmation of criterion 1.

### Requirement 36 — Autonomy beyond recon / G-AUTO (P4 · gate: practice-only)
**User story:** As the operator, I want a bounded autonomous exploit loop on practice targets only, so I can measure end-to-end capability without ever pointing autonomy at a client.

1. WHEN the autonomous loop is armed or takes any action THEN the system SHALL require `engagement.kind = "practice"` by a code check, and SHALL refuse otherwise (fail closed).
2. The system SHALL provide no path to promote `auto.exploit` to `kind = "real"`; `promote auto.exploit` for real SHALL be refused.
3. WHEN the operator arms the loop THEN the system SHALL require a goal, a definition-of-done, and a budget (max actions, wall-clock, depth), and SHALL take a confirmation token; arming SHALL authorize execution within the frozen scope only.
4. WHILE the loop runs THEN every action SHALL pass the full barrier stack (scope, RoE, interception gate, sandbox, allowlist, ledger); a low/medium-risk action MAY proceed without a per-action confirm.
5. WHEN an action's risk level is `high` THEN the loop SHALL interrupt and SHALL require operator approval before that action runs.
6. WHEN the definition-of-done is met, a budget is hit, a watchdog anomaly occurs, or the operator disarms THEN the loop SHALL stop and record a replayable ledger chain; an interrupted loop SHALL be resumable from its checkpoint.
7. The loop MAY write engagement-scope facts; it SHALL NOT write general-scope knowledge, which SHALL require the operator-confirmed distillation path.
8. WHEN the loop discovers a new asset THEN it SHALL register it without authorizing execution against it; acting against it SHALL require re-arming.

---

## Validation goals per phase (what each phase must give evidence about)

| Phase | Evidence required at the practice gate |
|---|---|
| **P0** | Real models load one at a time within 12 GB (peak recorded); interpretation meets N/M/K on the practice set with the real CVE mirror; ledger chain verifies; v1 data migrated; Hermes contract test green; widget spike items 1–6 recorded. |
| **P1** | On ≥ 3 practice web targets: expected subdomains/endpoints found at the recorded bar; zero out-of-scope packets (allowlist log empty of in-scope violations, scope incidents explained); window and budgets honored; rate never above the profile; every finding has evidence; a bug-bounty report generated for a known finding with no grounding-guard flags. |
| **P2** | Candidate feasibility flips correctly on a scripted `/found` sequence; attack-path suggestions contain zero out-of-scope targets and zero invented entities; retest records round-trip; precondition evaluation returns the expected state for each scripted case (incl. `unknown` vs `unsatisfied`, AND/OR, `stale`); a retest `fixed` marks the expected dependents `stale`; the three-way retrieval comparison (R24.6) is recorded. **G-EXEC:** on the scripted candidate set, every run has a recorded confirmation; expected denies happen; a compound command hiding an out-of-scope target is denied (fail closed); each run is sandboxed, time-bounded, evidenced, and ledgered. |
| **P3** | On ≥ 2 practice AD/network labs: expected AD paths and services found; pentest report with coverage appendix; pause/resume loses at most the in-flight intent; a replay of the `write` ledger rows rebuilds a graph equal to the live one (R9.6); no cross-engagement leakage in a two-engagement test. |
| **P4** | **G-AUTO (practice only):** the armed loop refuses on a stubbed `kind = "real"` and refuses `promote auto.exploit` for real; on a known-solvable practice box it stops at the definition-of-done within budget, keeps every action in scope, interrupts for approval on a high-risk action, writes no general-scope knowledge, and leaves a complete ledger chain; an interrupted loop resumes from its checkpoint. |
| **P5** | Each new module clears its own bar; long-haul run of ≥ 12 h on a practice target with flat query latency and no resource growth beyond caps. |

A phase reaches its **live gate** only after every practice-gate item above is recorded as passed, or recorded as a finding with a decision, in `docs/VALIDATION.md`.
