# SurfacePilot — Design (full program, v2)

## Overview

This document fixes the **concrete contracts** for the full program: package layout, component interfaces, the v2 SQLite schema, the MCP surface, the state channel for the widgets, configuration, error handling, and test strategy. It extends the v1 design (archived in `specs/archive/v1-thin-slice/design.md`) without breaking it: every v1 interface (`ScopeGate`, `Workbench`, `ToolAdapter`, `ReconRunner`, `Interpreter`, `CveValidator`, `GraphStore`, `ModelProvider`, `CopilotQuery`, `ground_guard`) keeps its signature; v2 adds parameters with defaults and new components beside them.

Requirements are referenced as `[R#]` (`requirements.md`). Blueprint sections are referenced by name. **G-EXEC** (P2) and **G-AUTO** (P4, practice only) have concrete contracts here (components §14–§15, from `blueprints/05_EXEC_AUTO.md`); until `exec.run` is promoted the operator executes offensive commands, and `auto.exploit` never runs on `kind = "real"`.

---

## Architecture

```text
 hermes --tui ── transcript + composer (Copilot conversation)
      │            └── widgets (~/.hermes/tui-widgets/*.mjs) ◀── state channel (read-only)
      ▼
 HERMES (pinned) ── skill: surfacepilot (commands /engage-confirm /deep /found /retest /report …)
      │  MCP (stdio)
      ├─► surfacepilot-scope     RoE · ScopeGate · window · budgets · program rules
      ├─► surfacepilot-recon     WaveRunner → Workbenches → SandboxRunner (Docker, egress allowlist)
      │                        ├─ NoiseGovernor (rendered flags + proxy pacing)
      │                        ├─ RecordingProxy (mitmproxy dump) → EvidenceStore
      │                        └─ normalize → filter → interpret (CveValidator: OSV/NVD + KEV)
      ├─► surfacepilot-graph     GraphStore v2: asset graph · exploration graph · anchors · precondition model
      ├─► surfacepilot-copilot   ask (broker → reasoner → ground_guard) · paths · found · retest · report
      ├─► surfacepilot-cve       cve_lookup · kev
      ├─► surfacepilot-evidence  get · for_node
      └─► surfacepilot-ledger    trace · coverage · verify
      │
      ├─ Ledger (append-only, hash-chained) ◀── every model call + tool run
      ├─ StatePublisher ──▶ ~/.surfacepilot/state/<engagement>*.json (or state.sock)
      └─ Gates (practice set · promotions · demotions)

 Ollama (one local model resident) · DeepSeek V4 (practice only) · Docker (sandbox network)
```

**One writer.** All graph, evidence-index, and ledger writes go through one `WriteQueue` per engagement database (SQLite WAL) [R20.3].

---

## Package layout

```text
surfacepilot/
  config.py            engagement.toml v2 → Engagement + RoE              (v1, extended)
  scope.py             ScopeGate                                           (v1, unchanged)
  roe.py               RoE, RoEVerdict, window/budget/program-rule checks  (P1)
  governor.py          NoiseGovernor, HostBucket, profiles                 (P1)
  sandbox.py           SandboxRunner, EgressAllowlist                      (P1)
  workbench.py         Workbench / ToolAdapter / IntentSpec / RenderCtx    (v1, extended)
  adapters/            nmap, httpx (v1); subfinder, dnsx, katana, ffuf, nuclei (P1);
                       netexec, bloodhound (P3)
  recon.py             ReconRunner (v1) → WaveRunner (P1)
  normalize.py         canonicalize/normalize/dedup                        (v1)
  filter.py            NoiseFilter (rules + density; anomaly scorer P3)    (P1)
  interpret.py         Interpreter, CveValidator                           (v1, extended)
  vulndata.py          OsvMirror, KevCatalog, refresh job                  (P0)
  store.py             GraphStore v2 + migrations/                         (v1, extended)
  exploration.py       ExplorationWriter (goal/intent/fact + anchors)      (P1)
  evidence.py          EvidenceStore, RecordingProxy control               (P1)
  ledger.py            Ledger (append, verify, trace)                      (P0)
  gates.py             PracticeSet, GateRunner, Promotions                 (P0)
  models.py            providers, RoutedProvider, ResidencyManager         (v1)
  seats/               per-seat test suites (broker, analyst, offense, teacher) (P0)
  query.py             CopilotQuery, ground_guard                          (v1, extended)
  broker.py            Broker (pointer briefs)                             (P2)
  candidates.py        feasibility evaluation, chain enumeration           (P2)
  enrich.py            /found flow                                         (P2)
  retest.py            retest records                                      (P2)
  report.py            ReportBuilder (bug bounty P1, pentest P3)           (P1/P3)
  rag.py               hybrid retrieval (sqlite-vec + FTS5 + reranker)     (P2)
  state.py             StatePublisher (snapshot files / socket)            (P0 spike → P1)
  mcp/                 one module per MCP server (see MCP surface)
  skill/               SKILL.md + command definitions
widgets/
  src/*.ts             recon rail, focus views, alerts, cov, evidence, why, report, digest, engage
  sdk.d.ts             types copied from the pinned Hermes widget SDK
evals/
  practice_set.toml    labeled practice targets + bars
  models/<seat>.md     seat test results
hermes.lock            pinned Hermes version + contract-test result
```

---

## Components and Interfaces

### 1. RoE  [R2]

```python
@dataclass(frozen=True)
class Window:
    starts_at: datetime; ends_at: datetime   # timezone-aware
    def open(self, now: datetime) -> bool: ...

@dataclass(frozen=True)
class Budgets:
    max_depth: int; max_tasks_per_wave: int; recon_wallclock_s: int; model_tokens: int

@dataclass(frozen=True)
class ProgramRules:
    exclude_paths: tuple[str, ...]          # glob patterns on URL path
    forbidden_intents: tuple[str, ...]      # intent names
    required_headers: tuple[tuple[str, str], ...]
    allow_aggressive: bool = False

class RoEVerdict(Enum): ALLOW, SKIP_SCOPE, SKIP_WINDOW, SKIP_BUDGET, SKIP_RULE

class RoE:
    gate: ScopeGate; window: Window; budgets: Budgets; rules: ProgramRules; profile: str; kind: str
    def check(self, intent: str, params: dict, now: datetime, spent: Spend) -> tuple[RoEVerdict, str]:
        """Order: window → budgets → forbidden_intents → exclude_paths → scope.
        Returns the verdict and the human-readable rule that decided it. Never raises:
        any internal error → (SKIP_SCOPE, 'roe-error: …') — fail closed."""
    @classmethod
    def load(cls, cfg: dict) -> "RoE":     # raises RoEInvalid with the bad field — caller refuses active recon
```
- Passive intents (`enumerate_subdomains` with passive sources) skip the window check; every other intent is active.
- `Spend` is tracked per engagement in the DB (`spend` table) so budgets survive restarts.

### 2. NoiseGovernor  [R3]

```python
PROFILES = {
  "quiet":      HostLimits(rps=1,  burst=2,  max_in_flight=1, jitter_ms=(500, 2500)),
  "balanced":   HostLimits(rps=5,  burst=10, max_in_flight=4, jitter_ms=(50, 400)),
  "aggressive": HostLimits(rps=30, burst=60, max_in_flight=16, jitter_ms=(0, 50)),
}

class NoiseGovernor:
    def __init__(self, profile: str, program_rps_cap: float | None) -> None: ...
    def limits_for(self, host_ip: str) -> HostLimits:      # current (possibly backed-off) limits
    def acquire(self, host_ip: str) -> float:               # seconds to wait before the next request
    def report(self, host_ip: str, status: int | None, reset: bool) -> None:
        """429/503/reset → halve rps (floor 0.2), mark backoff; recover ×1.25 per quiet minute."""
    def render_flags(self, tool: str, host_count: int) -> list[str]:  # used by adapters' render()
```
- The effective rps is `min(profile.rps, program_rps_cap)`.
- Enforced twice: as rendered tool flags, and in the `RecordingProxy` addon (delays a request until `acquire()` allows it) [R3.1–3.3].

### 3. SandboxRunner and EgressAllowlist  [R4]

```python
class EgressAllowlist:
    @classmethod
    def from_roe(cls, roe: RoE, resolved: dict[str, list[str]]) -> "EgressAllowlist": ...
    def cidrs(self) -> list[str]
    def digest(self) -> str                 # recorded in the ledger with each tool run

class SandboxRunner:
    def ensure(self, engagement_id: str, allow: EgressAllowlist) -> None:
        """Start/refresh the sandbox container on network `surfacepilot-sandbox-<eid>` with egress
        limited to `allow` (+ resolver IPs). Mechanism: Hermes Docker backend + egress proxy if it
        can express a destination allowlist; else nftables rules on the network bridge (decided in
        P1 by test, gap G-NET1). Raises SandboxUnavailable → caller refuses active recon."""
    def run(self, inv: ToolInvocation, timeout_s: int) -> RawOutput:
        """Exec argv inside the sandbox (no shell), stdout/stderr captured, hard timeout, reaped."""
    def drops(self, since: datetime) -> list[EgressDrop]   # scope incidents from the firewall log
```
- The sandbox network has no route to the host's SurfacePilot stores, Ollama, or other local services [R4.5].
- v1's in-process subprocess path stays for unit tests only, behind `SURFACEPILOT_SANDBOX=off`, and is refused when `kind = "real"`.

### 4. Workbench (extended)  [R11]

```python
@dataclass(frozen=True)
class RenderCtx:                     # new in v2 — everything the renderer needs besides the intent
    gated_ips: list[str]
    governor: NoiseGovernor
    rules: ProgramRules
    proxy_url: str | None            # set for web-category tools

class ToolAdapter(Protocol):
    name: str
    version_range: str                               # templates/parsers keyed by version
    def is_available(self) -> ToolStatus: ...
    def render(self, intent: str, params: dict, ctx: RenderCtx) -> list[ToolInvocation]: ...
    def parse(self, invocation: ToolInvocation, raw: RawOutput) -> list[Finding]: ...
    def self_test(self) -> bool: ...                 # fixture run; output must parse [R11.6]
```
- v1 adapters keep working: `render(intent, params, gated_ips)` is adapted by a shim that builds a `RenderCtx`.
- **Intent catalog** (`Workbench.intents()`) carries `status: available | degraded | unavailable` and is injected fresh into the model context on every planning call.
- **Web/OSINT intents (P1)** and their tools: see Auto-Recon §7.1. **Network/AD intents (P3)**: `discover_services(full)`, `enumerate_smb`, `enumerate_ldap`, `enumerate_kerberos`, `collect_ad` (needs credential).

### 5. WaveRunner  [R11, R12, R21]

```python
class WaveRunner:
    def run_wave(self, eng: Engagement, wave: Literal["W0","W1","W2","W3"],
                 plan: list[PlannedIntent]) -> WaveResult:
        """For each planned intent: RoE.check → (skip + record) | render → SandboxRunner.run →
        parse → normalize → filter → persist (asset graph) → ExplorationWriter (intent + facts +
        anchors) → Ledger.append(tool row) → StatePublisher.bump(). Interpret per host after the
        wave (batched). Never aborts on one failure."""
```
- `PlannedIntent` = intent name + typed params + parent `goal` id. In P1 the plan for W0/W1 is fixed; W2 is chosen by the analyst seat from the intent catalog over the W0/W1 learning docs (bounded by budgets).
- Steering (`/deep <asset>`) creates a `goal` and a W2 plan aimed at that asset.

### 6. EvidenceStore and RecordingProxy  [R22]

```python
class EvidenceStore:
    root: Path                                         # ~/.surfacepilot/engagements/<eid>/evidence/
    def put(self, data: bytes, kind: str, meta: dict) -> str:      # returns "sha256:<hex>"; idempotent
    def get(self, ref: str, unmask: bool = False) -> EvidenceItem
    def link(self, ref: str, node_id: int) -> None                 # evidence_link row

class RecordingProxy:
    """mitmproxy in the sandbox network, with a SurfacePilot addon that: (1) applies NoiseGovernor
    pacing per host, (2) injects ProgramRules.required_headers, (3) writes each request/response
    pair to EvidenceStore (bodies capped at EVIDENCE_BODY_CAP, original length recorded),
    (4) marks secrets (Authorization, Set-Cookie, token-like values) as sensitive, (5) tags each
    exchange with the current intent id (via a header the adapter sets and the addon strips)."""
```
- Web adapters set `HTTP(S)_PROXY` to the proxy and trust its CA inside the sandbox only.
- A finding's `raw_ref` becomes an evidence ref; findings without one are rejected at `GraphStore.upsert_finding` (except `kind = 'observation'`) [R22.2].

### 7. Ledger  [R9]

```python
class Ledger:
    def append_model(self, row: ModelCall) -> int
    def append_tool(self, row: ToolRun) -> int
    def append_write(self, row: GraphWrite) -> int  # every authoritative graph write, any writer [R9.5]
    def replay(self, eng: str) -> GraphSnapshot    # rebuild from `write` rows; must equal the live graph [R9.6]
    def verify(self) -> VerifyResult              # recompute the hash chain
    def trace(self, ref: str) -> list[LedgerRow]  # by answer id, finding id, or intent id
```
- `row_hash = sha256(prev_hash || canonical_json(row))`; canonical JSON = sorted keys, fixed separators, UTC timestamps from the row itself.
- Prompts are stored as a digest plus the fact ids; the full prompt text is stored once in `ledger_blob` (deduplicated by digest).
- `append_write` is called by the `WriteQueue` itself, inside the same transaction as the graph write, so no authoritative write can exist without its row. `GraphWrite` = target (table, id), before/after (canonical JSON), provenance class, writer (`recon` / `copilot` / `operator`), cause ref.
- The recon sprint-block chain (Auto-Recon §7.6) is lineage and checkpoint structure. Rebuild-by-replay is claimed only for the ledger `write` rows [R9.6].

### 8. GraphStore v2 and ExplorationWriter  [R20, R21, R23]

```python
class GraphStore:                                   # v1 methods unchanged
    def migrate(self) -> int                        # applies migrations/NNN_*.sql in order; returns version
    def upsert_asset(self, a: Asset) -> int         # v2: kind ∈ {root_domain, subdomain, host, service, web_endpoint, app}, parent_id
    def add_xnode(self, kind: str, data: dict, provenance: str) -> int
    def add_xedge(self, src: int, dst: int, kind: str) -> None
    def anchor(self, xnode_id: int, asset_id: int) -> None
    def coverage(self, asset_id: int | None = None) -> list[CoverageRow]

class ExplorationWriter:
    def goal(self, text: str, source: str) -> int
    def intent(self, goal_id: int, intent: str, params: dict, verdict: RoEVerdict, outcome: str,
               assets: list[int]) -> int
    def fact(self, intent_id: int, finding_id: int, asset_id: int) -> int
```

### 9. Vulnerability data  [R8]

```python
class OsvMirror(CveSource):       # local SQLite built from OSV/NVD bulk exports; lookup(cve_id) → CveRecord
    def refresh(self) -> RefreshReport    # scheduled via Hermes cron; records time + count
    def age(self) -> timedelta
class KevCatalog:
    def contains(self, cve_id: str) -> bool
    def refresh(self) -> RefreshReport
```
- `CveRecord.affected` gains version **ranges** (introduced / fixed) from OSV; `CveValidator._version_excluded` evaluates ranges with a semver-tolerant comparator (closes v1 gap G-CVE2).
- `build_cve_validator()` prefers `OsvMirror`; the v1 `JsonCveSource` remains for tests.

### 10. Model seats and gates  [R7, R10]

```python
class SeatSuite(Protocol):
    seat: Literal["broker", "analyst", "offense", "teacher"]
    def run(self, provider: ModelProvider) -> SeatResult   # json/grammar, tool-calls, knowledge, latency, peak VRAM

class PracticeSet:                                          # evals/practice_set.toml
    def targets(self, capability: str) -> list[PracticeTarget]

class GateRunner:
    def run(self, capability: str) -> GateResult            # measured vs bar, stored in gate_result
class Promotions:
    def promote(self, capability: str, operator: str) -> None   # requires a passing result newer than the capability's fingerprint
    def is_live(self, capability: str) -> bool
    def on_change(self, fingerprint_change: FingerprintChange) -> None   # re-run; demote on failure
```
- A **capability fingerprint** = hash of (code module version, model ids per seat it uses, prompt template hashes, tool versions it uses). Any change → re-run the gate [R10.5].
- Every entry point that can act on a target calls `Promotions.require_live(capability)` when `kind = "real"`.

### 11. CopilotQuery, Broker, candidates  [R24, R26, R27]

```python
class CopilotQuery:                                   # v1 signature kept
    def answer(self, question: str, model: ModelProvider, broker: Broker | None = None) -> Answer

class Broker:
    def brief(self, question: str, eng: str) -> Brief
        # Brief = {mandatory: MandatorySection, focus: str, refs: [node ids], why: str}; refs validated to exist
        # MandatorySection is built by deterministic code, never by the broker model [R24.4]:
        #   RoE constraints + scope status of each named asset; decisive facts (those whose state decides a
        #   candidate or claim in scope of the question); every conflicted/stale mark among them.
        # Trim order on budget overflow: refs first, mandatory never; mandatory overflow ⇒ answer says incomplete [R24.5].

def ground_guard(answer: str, facts: list[Fact], extra: EntitySets | None = None) -> tuple[str, list[str]]
    # v2: also checks URL paths, parameters, credential principals (EntitySets) [R26.3]

class Truth(Enum): SATISFIED, UNSATISFIED, UNKNOWN, CONFLICTED, STALE           # [R23.4]

Precond = Leaf(predicate: str, args: dict) | AllOf(list[Precond]) | AnyOf(list[Precond]) | Not(Precond)   # [R23.5]

def evaluate(p: Precond, snapshot: GraphSnapshot) -> tuple[Truth, list[LeafResult]]
    # Leaf: covering facts → SATISFIED; explicit negative fact → UNSATISFIED; none → UNKNOWN [R23.6];
    #       positive and negative facts both present → CONFLICTED; only stale support → STALE.
    # AllOf: any UNSATISFIED → UNSATISFIED; all SATISFIED → SATISFIED; else the weakest of
    #        CONFLICTED > STALE > UNKNOWN (reported as the blocking leaves).
    # AnyOf: any SATISFIED → SATISFIED; all UNSATISFIED → UNSATISFIED; else as AllOf's 'else' over the rest.
    # Not:   swaps SATISFIED/UNSATISFIED; other states pass through unchanged.

def feasibility(candidate: Candidate, snapshot: GraphSnapshot) -> Feasibility   # ready | conditional(leaves) | blocked(by) [R23.7]
def enumerate_chains(start: list[int], snapshot: GraphSnapshot, max_depth=4, max_branch=6) -> list[Chain]
```
- Every command string in a path suggestion is passed through `ScopeGate` target extraction; out-of-scope targets are marked in the text [R1.5, R27.2].

### 11a. Invalidation through provenance  [R20.5, R20.6]

```python
def invalidate(cause_ref: str, reason: Literal["stale","contradicted","superseded","unavailable","retest_fixed"]) -> list[NodeRef]
    # Walks derived_from / proves / satisfies edges downstream from the cause (bounded, cycle-safe: visited set),
    # sets status='stale' on each dependent finding / xnode / kg_node, writes one `invalidation` row per node,
    # and appends a ledger `write` row per status change. Never deletes. Returns the marked nodes.
```
- Triggers: retest `fixed` or `cannot_confirm` (P2.3.3), a `superseded_by` edge, a contradicting higher-authority fact, evidence GC (P5).
- `evaluate()` (§11) reads `status = 'stale'` as `Truth.STALE`; reports list stale items with their cause (R30).

### 12. Enrichment, retest, reports  [R28–R30]

```python
def found(eng: str, fact: OperatorFact, verification: str, evidence: list[bytes]) -> FoundResult
def record_retest(finding_id: int, outcome: Literal["still_reproducible","fixed","cannot_confirm"],
                  note: str, evidence: list[bytes]) -> int

class ReportBuilder:
    def bug_bounty(self, finding_id: int) -> Report       # Markdown
    def pentest(self, eng: str) -> Report                 # Markdown (+ PDF via pandoc if installed)
```
- Report templates are Jinja2 files in `surfacepilot/report_templates/`; model-written fields (summary, impact, remediation) pass `ground_guard`; findings without evidence move to the "unverified observations" section [R30.3–30.4].

### 13. StatePublisher and widgets  [R32]

```python
class StatePublisher:
    def bump(self, eng: str, reason: str) -> None    # debounced (≤ 4/s) rebuild of the snapshot
    def view(self, eng: str, name: str, on: bool)    # per-view detail files while a view is open
```
- Snapshot format: TUI Blueprint §3. Atomic write: temp file + `os.replace`.
- Widgets: TypeScript in `widgets/src/`, `tsc` → `widgets/dist/*.mjs`, `make widgets` installs to `~/.hermes/tui-widgets/`. No package imports; `node:fs` (or `node:net`) only.

### 14. InterceptionGate, RiskReport, ExecRunner — G-EXEC  [R35]

```python
@dataclass(frozen=True)
class RiskReport:                 # deterministic, no model, re-scored each read (Exec&Auto §4.2)
    score: int                    # 0..100
    level: Literal["low","medium","high"]
    reasons: list[str]

@dataclass(frozen=True)
class ArgvParse:                  # real shell parser (e.g. tree walk); bounded
    targets: list[str]            # every host/IP/URL across compound + nested forms
    failed_closed: bool           # True when a bound/parse error forced fail-closed ⇒ treat as high-risk

class InterceptionGate:
    def evaluate(self, intent: Intent, rendered_argv: list[str]) -> GateVerdict
        # verdict ∈ {allow, deny, ask}; deny before any confirm on scope/RoE fail or failed_closed
    def preview(self, intent: Intent) -> ExecPreview       # argv, targets+scope verdicts, RoE verdict, RiskReport, dry_run?
    def risk(self, parse: ArgvParse, rendered_argv: list[str]) -> RiskReport

class ExecRunner:
    def run(self, intent: Intent, confirm_token: str) -> ExecResult
        # runs iff confirm_token matches sha256(previewed argv); sandbox only;
        # mandatory wall-clock timeout; bounded captured output; full ledger entry
    def abort(self, run_id: str) -> None                   # reap process tree; keep partial evidence
```
- `GateVerdict = allow | deny(reason) | ask(pending_id)`. An `ask` creates a pending record and waits; a pending request **times out to deny** (fail-closed) [R35.1, R35.2].
- Argv parsing walks compound/nested commands; a bound or parse error sets `failed_closed=True` ⇒ out-of-scope + high-risk [R35.3].
- `confirm_token` binds to the previewed command hash; a mismatch refuses [R35.5]. No batch, no remembered choice [R35.7].
- `ExecRunner` and `preview` are reachable only through an operator command; the skill forbids autonomous calls [R35.8]. `exec.run` refuses on `kind="real"` until promoted [R35.9].

### 15. AutoLoop — G-AUTO (practice only)  [R36]

```python
class AutoLoop:
    def arm(self, goal: str, budget: Budget, confirm_token: str) -> ArmResult
        # refuses unless engagement.kind == "practice"; authorizes the frozen scope only
    def step(self) -> StepResult
        # each action passes scope+RoE+InterceptionGate+sandbox+allowlist+ledger;
        # RiskReport.level == "high" ⇒ interrupt(await operator); else proceed
    def on_interrupt(self, interrupt_id: str, decision: Literal["approve","deny"], token: str) -> None
    def status(self) -> AutoStatus
    def disarm(self) -> None                               # clean interrupt + stop + handoff

@dataclass(frozen=True)
class Budget:
    max_actions: int; max_wallclock_s: int; max_depth: int
```
- Entry and every `step` assert `kind == "practice"` (code check) [R36.1]. No promotion path to real exists [R36.2].
- Stop on: definition-of-done, budget, watchdog anomaly, or `disarm`; interrupts reuse the §7 checkpoint/resume substrate (Main §7) [R36.6].
- The loop writes engagement-scope facts only; general-scope writes go through the operator-confirmed distillation path [R36.7]. A discovered asset is registered, not authorized [R36.8].

---

## MCP surface

| Server | Tools |
|---|---|
| `surfacepilot-scope` | `scope_check(asset)`, `resolve_and_gate(target)` (v1); `roe_status()`, `roe_check(intent, params)` |
| `surfacepilot-recon` | `run_recon(target)` (v1); `run_wave(wave, plan?)`, `deep(asset)`, `retry_intent(id)`, `pause()`, `resume()`, `intent_catalog()` |
| `surfacepilot-graph` | `graph_query`, `graph_findings` (v1); `assets(kind?)`, `coverage(asset?)`, `candidates(asset?)`, `node(id)`, `neighbors(id, edge?)` |
| `surfacepilot-copilot` | `ask(question)` (v1); `paths(goal?)`, `found(fact, verification)`, `retest(finding, outcome, note)`, `report(kind, ref?)`, `digest()`, `handoff()` |
| `surfacepilot-cve` | `cve_lookup(id)`, `cve_search(keyword)`, `kev(id)`, `vulndata_status()` |
| `surfacepilot-evidence` | `evidence_get(ref, unmask=false)`, `evidence_for(node_id)` |
| `surfacepilot-ledger` | `trace(ref)`, `ledger_verify()` |
| `surfacepilot-gates` | `gate_run(capability)`, `gate_status()`, `promote(capability)` (`promote(auto.exploit)` for real is refused) |
| `surfacepilot-exec` | `exec_preview(intent)`, `exec_run(intent, confirm_token)`, `exec_abort(run_id)` — G-EXEC [R35] |
| `surfacepilot-auto` | `auto_arm(goal, budget, confirm_token)`, `auto_status()`, `auto_approve(interrupt_id, token)`, `auto_deny(interrupt_id)`, `auto_disarm()` — G-AUTO [R36] |

Write tools (`found`, `retest`, `promote`, `run_wave`, `deep`, `exec_run`, `auto_arm`) are only reachable through SurfacePilot skill commands the operator types; the skill tells Hermes never to call `promote`, `exec_run`, or `auto_arm` on its own.

---

## Data Models

### Finding (v1, extended)
`raw_ref` now holds an evidence ref (`sha256:…`); new optional fields `kev: bool`, `intent_id: int | None`. All v1 fields unchanged.

### SQLite schema v2 (per-engagement DB + one global DB)

Per-engagement database `~/.surfacepilot/engagements/<eid>/graph.sqlite` (isolation by file [R31.4]); global database `~/.surfacepilot/global.sqlite` for vulnerability data, general scope, promotions, and gate results.

```sql
-- migrations/002_v2.sql  (v1 tables kept; columns added; new tables)
PRAGMA journal_mode = WAL;

ALTER TABLE engagement ADD COLUMN kind TEXT NOT NULL DEFAULT 'practice';
ALTER TABLE engagement ADD COLUMN roe  TEXT;                      -- JSON snapshot of the loaded RoE

ALTER TABLE asset ADD COLUMN parent_id INTEGER REFERENCES asset(id);
-- asset.kind now ∈ root_domain | subdomain | host | service | web_endpoint | app
ALTER TABLE finding ADD COLUMN kev INTEGER NOT NULL DEFAULT 0;
ALTER TABLE finding ADD COLUMN status TEXT NOT NULL DEFAULT 'active';     -- active | stale  [R20.5]
ALTER TABLE finding ADD COLUMN provenance_class TEXT NOT NULL DEFAULT 'tool-observed';

CREATE TABLE xnode (                       -- exploration graph
  id INTEGER PRIMARY KEY, engagement_id TEXT NOT NULL,
  kind TEXT NOT NULL,                      -- goal | intent | fact | finding | retest | note
  data TEXT NOT NULL,                      -- JSON
  provenance_class TEXT NOT NULL, created_at TEXT NOT NULL);
CREATE TABLE xedge (
  src INTEGER NOT NULL REFERENCES xnode(id), dst INTEGER NOT NULL REFERENCES xnode(id),
  kind TEXT NOT NULL,                      -- spawns | yields | derived_from | proves | of
  UNIQUE(src, dst, kind));
CREATE TABLE exploration_anchor (
  xnode_id INTEGER NOT NULL REFERENCES xnode(id), asset_id INTEGER NOT NULL REFERENCES asset(id),
  UNIQUE(xnode_id, asset_id));

CREATE TABLE kg_node (                     -- precondition model (P2): technique, credential, defense, cve, vulnerability
  id INTEGER PRIMARY KEY, kind TEXT NOT NULL, scope TEXT NOT NULL, data TEXT NOT NULL,
  provenance_class TEXT NOT NULL, status TEXT NOT NULL DEFAULT 'active',
  created_at TEXT NOT NULL, last_confirmed TEXT);
CREATE TABLE kg_edge (
  src_kind TEXT NOT NULL, src INTEGER NOT NULL, dst_kind TEXT NOT NULL, dst INTEGER NOT NULL,
  kind TEXT NOT NULL, weight REAL NOT NULL DEFAULT 1.0, data TEXT,
  UNIQUE(src_kind, src, dst_kind, dst, kind));      -- src/dst may be asset, xnode, or kg_node

CREATE TABLE evidence (
  ref TEXT PRIMARY KEY,                    -- sha256:<hex>
  kind TEXT NOT NULL,                      -- http_exchange | tool_slice | screenshot | operator_file
  path TEXT NOT NULL, size INTEGER NOT NULL, orig_size INTEGER, sensitive INTEGER NOT NULL DEFAULT 0,
  intent_id INTEGER, meta TEXT, created_at TEXT NOT NULL);
CREATE TABLE evidence_link (ref TEXT NOT NULL REFERENCES evidence(ref), node_kind TEXT NOT NULL,
  node_id INTEGER NOT NULL, UNIQUE(ref, node_kind, node_id));

CREATE TABLE ledger (
  seq INTEGER PRIMARY KEY, kind TEXT NOT NULL,      -- model | tool | gate | operator | write
  row TEXT NOT NULL, prev_hash TEXT NOT NULL, row_hash TEXT NOT NULL, created_at TEXT NOT NULL);
CREATE TABLE ledger_blob (digest TEXT PRIMARY KEY, body TEXT NOT NULL);

CREATE TABLE invalidation (               -- why a node became stale  [R20.5]
  node_kind TEXT NOT NULL, node_id INTEGER NOT NULL, cause_ref TEXT NOT NULL,
  reason TEXT NOT NULL, created_at TEXT NOT NULL);

CREATE TABLE spend (engagement_id TEXT PRIMARY KEY, tasks INTEGER, wallclock_s INTEGER, tokens INTEGER);
CREATE TABLE schema_version (version INTEGER NOT NULL);
```

Global DB (`global.sqlite`): `osv_vuln`, `osv_affected` (product, ecosystem, introduced, fixed), `kev`, `vulndata_refresh`, `gate_result`, `promotion`, `capability_fingerprint`, and general-scope `kg_node` / `kg_edge` (P5).

### Migration from v1
`store.migrate()` runs `001_v1.sql` (the v1 DDL, idempotent) then `002_v2.sql`. v1 `run_log` rows are copied into `ledger` as `kind='tool'|'model'` rows with a migration marker and chained from a genesis hash. v1 `interpretation.provenance` finding ids become `xedge` `proves` links where possible. A v1 database opened by v2 is backed up first (`graph.sqlite.v1.bak`).

---

## Configuration

### `engagement.toml` v2

```toml
[engagement]
name   = "acme-bb"
target = "acme.com"
kind   = "real"            # 'real' (authorized IRL) | 'practice' (HTB/CTF/lab)
mode   = "white"           # 'white' | 'red' (P5)

[roe]
in_scope     = ["*.acme.com", "acme.com", "203.0.113.0/24"]
out_of_scope = ["blog.acme.com"]
starts_at    = "2026-12-09T09:00:00+07:00"
ends_at      = "2027-01-09T18:00:00+07:00"
noise        = "balanced"  # quiet | balanced | aggressive
program_rps_cap = 10       # the program's published limit, if any

[roe.budgets]
max_depth = 4
max_tasks_per_wave = 200
recon_wallclock_s = 28800
model_tokens = 2000000

[roe.rules]
exclude_paths     = ["/logout", "/account/delete*"]
forbidden_intents = []
required_headers  = [["X-Bug-Bounty", "<handle>"]]
allow_aggressive  = false

[models]                     # seat → model id (must have passed its seat suite)
broker   = "qwen3-4b-thinking-2507"
analyst  = "foundation-sec-8b-reasoning"
offense  = "deephat-v1-7b"
teacher  = "deepseek-v4-flash"     # used only when kind = 'practice'

[recon]
tool_timeout_secs = 300
evidence_body_cap = 262144
```
v1 files (`[engagement]` with `in_scope` / `out_of_scope`, no `[roe]`) still load for `kind = "practice"` with default window (open), default budgets, and `balanced`; a `real` engagement without `[roe]` is refused [R2.2].

### `evals/practice_set.toml`

```toml
[[target]]
id = "htb-example-web"
kind = "practice"
address = "10.10.11.0/24"            # lab address space only
[target.truth]
services = [{port = 80, product = "nginx", version = "1.18.0"}, {port = 22, product = "OpenSSH"}]
endpoints = ["/admin", "/api/v1/users"]
cves = ["CVE-2021-23017"]
[target.bars]
"recon.web"       = {min_endpoints = 2, max_out_of_scope = 0}
"interpret"       = {n = 2, m = 2, k = 0}
"report.bugbounty"= {max_guard_flags = 0}
```

Execution-capability gates add three tables (used in `evals/practice_set.toml`):
- `[[target.exec_candidate]]` — a scripted command for `exec.run`: `cmd`, `expect_verdict` (`allow`/`deny`/`ask`), `expect_risk` (`low`/`medium`/`high`), optional `expect_run` (`ran`/`refused_hash_mismatch`/`timed_out`) [R35].
- `[target.auto]` — an `auto.exploit` box: `goal`, `definition_of_done`, `objective_proof`, `budget = {max_actions, max_wallclock_s, max_depth}`, `expect_high_risk_action` [R36].
- `[gate."exec.run"]` / `[gate."auto.exploit"]` — cross-target aggregate bars (e.g. `reaches_objective = {n, m}`), read by `surfacepilot gate run <capability>`.

---

## Error Handling

| Failure | Behavior |
|---|---|
| RoE missing / invalid | Refuse active recon; name the bad field [R2.2] |
| Window closed | Active intents → `SKIP_WINDOW`; passive continues; alert on close/open |
| Budget exhausted | Graceful stop; coverage note naming the budget |
| Sandbox / allowlist unavailable | Refuse active recon (fail closed) [R4.6] |
| Egress drop | Scope incident: ledger row + alert + coverage counter |
| Host backoff (429/503/resets) | Governor halves rate; defensive-intel note on the asset |
| Tool missing / broken version | Fallback tool → else capability gap; intent marked degraded |
| Tool timeout / crash | Kill + reap; classify; bounded retry for transient |
| Malformed output | Salvage, mark partial, parse warning |
| Evidence write fails | Finding stored as `observation` (not a finding) with the error; never silently evidence-less |
| Ledger append fails | Stop the action that needed the row (no unlogged actions); alert |
| Ledger verify fails | Alert; mark the engagement `ledger-broken`; reports carry a warning |
| Local model unavailable | Per-host interpretation error; findings persist; `ask` degrades with a clear message |
| Cloud teacher fails (practice) | Bounded retry → local fallback; report which reasoner answered |
| CVE mirror stale / missing | Warn; validator fail-safe (drop asserted CVEs) |
| Capability not promoted on `real` | Refuse with the capability name and the command to run its gate |
| State channel write fails | Widgets show `stale`; backend continues |

Principle (unchanged from v1): **degrade coverage, never correctness** — and never act unlogged.

---

## Testing Strategy

1. **Unit — guardrails first.** RoE (window edges incl. timezone, budgets, rule precedence, fail-closed on errors), NoiseGovernor (bucket math, backoff/recovery, program cap), EgressAllowlist generation, ScopeGate (v1 suite).
2. **Unit — parsers per adapter** against real captured fixtures (v1 pattern), plus a malformed fixture each; `self_test()` per adapter.
3. **Unit — stores.** Migration v1→v2 on a copy of a real v1 DB (no data loss, counts equal); exploration writes + anchors; evidence put/get idempotency, masking; ledger chain verify detects an edited row.
4. **Unit — model-side guards.** CVE validator with OSV version ranges; ground guard incl. new entity types; report generation refuses evidence-less findings.
5. **Integration — sandbox.** A local lab container on the sandbox network: in-scope request succeeds; an out-of-scope request (and a redirect to one) is dropped and logged.
6. **Integration — waves.** W0→W1→W2 against a local lab web app: expected endpoints, evidence for each finding, coverage complete, rate never above the profile (measured at the proxy).
7. **Practice gates.** `surfacepilot gate run <capability>` against `evals/practice_set.toml`; results stored and shown in `docs/VALIDATION.md`.
8. **Seat suites.** Per-seat model tests on the reference box (`evals/models/`).
9. **Hermes contract test.** Run on every Hermes pin change (`hermes.lock`).
10. **Widgets.** `tsc --noEmit` + a headless render test of each widget against fixture snapshots (Ink test renderer from the pinned Hermes TUI dev dependencies), and the P0 spike checklist (TUI Blueprint §8).
11. **Regression.** v1 `tests/regression/eval_set.json` stays; each promoted capability's gate re-runs on fingerprint change.
12. **Interception gate (G-EXEC).** `exec_run` refuses without a matching `confirm_token` and on hash mismatch; a pending request times out to deny; the argv parser extracts targets from compound/nested commands and fails closed on a bound; the RiskReport scores a known destructive command and an unparseable one `high`, with no model call; a confirmed command is sandboxed, time-bounded, and evidenced.
13. **Autonomy fence (G-AUTO).** `auto_arm` and each `step` refuse on a stubbed `kind = "real"`; `promote(auto.exploit)` for real is refused; on a known-solvable practice box the loop stops at the definition-of-done within budget, interrupts on a stubbed high-risk action and resumes/stops on the decision, writes no general-scope knowledge, and resumes from a checkpoint after an interrupt.
14. **Precondition logic.** Table-driven tests of `evaluate()`: each leaf state, AND/OR/NOT combinations, `unknown` never reported as `unsatisfied`, conflicted and stale propagation, and the feasibility mapping [R23.4–23.7].
15. **Mandatory brief.** A brief under a tiny budget keeps every mandatory item and drops refs; a mandatory overflow makes the answer say it is incomplete [R24.4, R24.5].
16. **Invalidation.** A retest `fixed` marks exactly the expected downstream nodes `stale` (fixture graph with a cycle), writes `invalidation` and ledger rows, deletes nothing [R20.5].
17. **Replay.** Rebuild from `write` rows equals the live graph after a scripted mix of recon, `/found`, `/retest`, and invalidation writes [R9.6].
18. **Retrieval comparison.** `surfacepilot eval retrieval` runs the fixed question set (`evals/questions.toml`) through (a) hybrid RAG, (b) graph + RAG, (c) graph + `evaluate()` + RAG, and records correctness, evidence coverage, guard flags, context tokens, latency, peak memory in `docs/VALIDATION.md` [R24.6].

---

## Execution capabilities — contracts above

- **G-EXEC** — command execution by SurfacePilot: components §14 (InterceptionGate, RiskReport, ExecRunner), MCP `surfacepilot-exec`, tests 12 [R35].
- **G-AUTO** — autonomy beyond recon (practice targets only): component §15 (AutoLoop), MCP `surfacepilot-auto`, tests 13 [R36].

Both are designed in `blueprints/05_EXEC_AUTO.md` and add gates only; neither weakens a guardrail above (RoE, sandbox, allowlist, ledger, gates). `exec.run` is `practice→live`; `auto.exploit` is `practice-only` with no live gate.
