# SurfacePilot — TUI Blueprint

**Version:** 2.0
**Status:** Design baseline
**v2.0 — rewrite: Hermes TUI widgets replace the Rust TUI.** The frontend is now Hermes's own TUI (`hermes --tui`, React + Ink — a Claude-Code-style chat) extended with SurfacePilot **widget apps**: an **ambient recon side rail** that shows the work live beside the chat, and **modal focus views** bound to slash commands. The Rust / Ratatui client over ACP (v1.0–1.4) is retired: it would have rebuilt the chat Hermes already provides. Verified against the Hermes source (`ui-tui/src/sdk/`, commit `b5d7318b`, 2026-12-09); the Hermes version is pinned and the widgets are covered by the Hermes contract test (Main Proposal §2).
**v1.4 and earlier:** the Rust / Ratatui two-pane cockpit over ACP, its screens, and the long-haul UX. The screen *content* (recon overview, category focus views, coverage ledger, enrichment, digests) carries forward below; the *container* changed.
**Part of:** SurfacePilot. The **Main Proposal** is the source of truth for the program. This blueprint owns the **frontend**: which widgets exist, what each shows, how they get their data, and how the operator acts.

---

## 1. Role and Boundary

The frontend is **Hermes's TUI plus SurfacePilot widgets** — and only views. The chat (left, the transcript and composer) *is* the Copilot conversation, rendered by Hermes. The widgets render SurfacePilot state; they contain **no security logic, no model calls, no scope decisions, and no write path**. Everything that matters — recon, models, scope, the RoE — runs behind Hermes in the SurfacePilot MCP servers.

```text
   operator ──types──▶ composer ──▶ Hermes ──MCP──▶ SurfacePilot backend (Python)
                                                        │  writes state
                                                        ▼
   widgets  ◀──reads── state channel (snapshot file / local socket, read-only)
```

**Actions go through the composer, never through a widget.** The Hermes widget SDK gives a widget `openWidget` / `updateWidget` and rendering primitives, but no call that sends a command to the agent. So every action is a typed slash command or prose in the composer (`/deep api.acme.com`, `/found …`, "send admin.acme.com to the copilot"), handled by the SurfacePilot skill and MCP tools. Widgets show the key hints for those commands. This keeps one write path, through Hermes, where the RoE and the ledger see it.

The backend stays usable **headless** — classic `hermes` CLI, a schedule, a script — because the widgets only render state that already exists.

---

## 2. Tech Stack

- **Host:** `hermes --tui` (React + Ink, TypeScript) at the pinned Hermes version. Widgets do **not** render in the classic `hermes` CLI or in messaging gateways; there the same information is available as SurfacePilot commands that print text (`/recon-status`, `/cov`, …).
- **Widget format:** plain ESM JavaScript files in `~/.hermes/tui-widgets/`, each default-exporting `register(sdk)`. No JSX (`sdk.h` = `React.createElement`), no package imports; UI parts come from `sdk` (`Box`, `Text`, `Dialog`, `Overlay`, `WidgetGrid`, `GridAreas`, `Accordion`, `sparkline`, `gauge`, `hbars`, `ShimmerRows`, …). Hermes hot-reloads the directory; `/widgets-reload` forces a rescan.
- **Source language:** **TypeScript**, compiled with `tsc` to `.mjs` (ES2022 modules, no bundler, no imports in the output except `node:` built-ins for the state channel). Source lives in the repo under `widgets/src/`; `make widgets` builds into `widgets/dist/` and installs (copies) into `~/.hermes/tui-widgets/`. Types for the `sdk` object are a local `.d.ts` copied from the pinned Hermes version.
- **Modes and zones** (from the Hermes widget SDK):
  - `ambient` — glanceable, captures no keys (accordions respond to mouse clicks), never blocks the composer; the same command toggles it. Placed in a **rail** (`top-right` / `bottom-right` / `top-left` / `bottom-left`, a side column the transcript wraps around; `width` reserves that many columns) or a **dock** (`dock-top` / `dock-bottom`, full-width chrome rows, ≤ ~6 rows).
  - `modal` — owns every key until closed (`Esc` / `q` → `reduce` returns `null`); full overlay for detail. One modal at a time.
- **Theming:** theme tones only (`t.color.primary/label/muted/ok/error/…`), never fixed colors, so widgets follow `/skin` and light/dark.
- **Stable sizing:** fixed `Dialog` widths, padded numbers, constant row counts per phase — a ticking widget must never resize.

---

## 3. The State Channel (decided by the P0 spike)

Widgets need live SurfacePilot state. Two candidate mechanisms; the **P0 widget spike** picks one by test:

| | A. Snapshot file (default) | B. Local Unix socket |
|---|---|---|
| Backend side | MCP servers rewrite `~/.surfacepilot/state/<engagement>.json` **atomically** (write temp + rename) on every state change, debounced to ≤ 4 writes/s | A small read-only server on `~/.surfacepilot/state.sock` streams JSON-lines events |
| Widget side | `node:fs` `watch` + read on change | `node:net` connect, parse lines, reconnect with backoff |
| Pros | Trivial, crash-proof, inspectable with `cat` | Lower latency, no file churn |
| Cons | File churn on busy waves | One more long-lived process to supervise |

**Spike pass criteria:** (1) a widget file can import `node:fs` / `node:net` under the pinned Hermes loader; (2) an update reaches the rail within 1 s; (3) killing and restarting the backend leaves the widget showing a clear `stale` badge, then recovering — never crashing the TUI.

**Snapshot shape** (both mechanisms carry the same document; versioned):

```json
{
  "v": 1,
  "engagement": {"id": "acme-bb", "kind": "real", "mode": "white", "target": "acme.com",
                  "window": {"starts_at": "…", "ends_at": "…", "open": true},
                  "noise_profile": "balanced"},
  "wave": {"name": "W2", "progress": 0.71, "running": 3, "queued": 12, "paused": false},
  "budgets": {"depth_left": 2, "tasks_left": 140, "wallclock_left_s": 9300},
  "alerts": [{"id": "a7", "severity": "critical", "title": "exposed admin creds",
              "asset": "admin.acme.com", "kev": false}],
  "categories": [{"name": "web", "assets": 14, "findings": 6, "interesting": true}],
  "coverage": {"ok": 31, "fail": 2, "skip": 4, "scope_incidents": 0},
  "models": {"resident": "foundation-sec-8b", "reasoner": "local"},
  "health": {"gpu_util": 0.78, "mem_ok": true, "backoff_hosts": 1},
  "updated_at": "…"
}
```

Detail for focus views (asset lists, candidates, coverage rows) is read from per-view snapshot files (`<engagement>.web.json`, `.ad.json`, `.cov.json`, …) written only while that view is open, so the main snapshot stays small.

---

## 4. Layout

```text
┌─ hermes --tui ──────────────────────────────────┬─ /recon  (ambient, top-right rail, w=44) ─┐
│ transcript: the Copilot conversation            │ RECON  acme.com · real · white            │
│  (Hermes renders it; tool calls inline)         │ window open · noise balanced              │
│                                                 │ wave W2 ███████░░░ 71%  run 3 · q 12      │
│                                                 │ ⚠ 2 critical                               │
│                                                 │ web   14 assets ·  6 findings ◆            │
│                                                 │ net   22 hosts  · 39 services              │
│                                                 │ cov   ok 31 · fail 2 · skip 4              │
│                                                 │ ▸ alerts (click)   ▸ budgets (click)       │
├─────────────────────────────────────────────────┴───────────────────────────────────────────┤
│ › composer: prose → Copilot · /commands → SurfacePilot skill                    [Hermes status] │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Transcript + composer** — Hermes's own; the Copilot conversation.
- **Recon rail** — `/recon` toggles it. Width 44 by default (`SURFACEPILOT_RAIL_WIDTH`, 36–46). At terminal widths below ~110 columns the operator can move it to a dock (`/recon dock`) showing a 4-row summary instead.
- **Focus views** — modal overlays opened by command; `Esc` returns to the chat with the rail still live.

---

## 5. Widgets

### 5.1 Engagement start (`/engage` — modal form)

A modal form collects the RoE; on `Enter` it does **not** start anything itself — it writes the form into the composer as a `/engage-confirm …` command for the operator to send, so the start goes through Hermes and the ledger (§1). The backend validates the RoE (fail closed), runs the tool-doctor preflight, and prints the preflight result in the transcript.

```text
┌─ SurfacePilot · NEW ENGAGEMENT ──────────────────────────────────────────────┐
│ name          ┃ acme-bb                                                  │
│ kind          ┃ ( • ) real   ( ) practice                                │
│ in scope      ┃ *.acme.com, 203.0.113.0/24                               │
│ out of scope  ┃ blog.acme.com                                            │
│ window        ┃ 2026-12-09 09:00 → 2027-01-09 18:00 (+07)                │
│ noise         ┃ ( ) quiet ( • ) balanced ( ) aggressive  [program: 10 rps]│
│ program rules ┃ exclude /logout,/delete* · header X-Bug-Bounty: <handle>  │
│ [Tab] field  [Space] toggle  [Enter] → composer   [Esc] cancel          │
└───────────────────────────────────────────────────────────────────────────┘
```

`aggressive` is refused for `kind = real` unless the program rules allow it. Capabilities not yet promoted through the live gate are listed in the preflight output as `practice-only` (Main Proposal §3.4).

### 5.2 Recon rail (`/recon` — ambient, the side panel)

The default working view (§4 layout). Regions, top to bottom: **engagement line** (target, kind, mode, window state, noise profile — a closed window shows `WINDOW CLOSED · passive only`); **wave** (gauge, running/queued, `paused`); **alerts** count; **surface by category** (assets, findings, ◆ where interesting); **coverage** (ok/fail/skip, scope incidents in red when > 0); **accordions** (click) for the alert list and budgets left. A `stale` badge appears when the state channel has not updated for 10 s.

### 5.3 Focus — Web (`/recon-web` — modal)

```text
┌─ SurfacePilot · RECON ▸ WEB ──────────────────[ 14 hosts · 6 findings · Esc back ]─┐
│ HOST                TECH / SERVER       STATUS  NOTES                          │
│ ⚠ admin.acme.com    nginx · PHP 7.4     200     exposed .git · login form      │
│ ◆ api.acme.com      nginx · Node 18     200     /v2 swagger open · JWT         │
│   dev.acme.com      Jenkins 2.x         403     login                          │
│ ───────────────────────────────────────────────────────────────────────────── │
│ ▸ admin.acme.com                                                               │
│   endpoints   /admin  /login  /.git/HEAD  /api/v1/users                        │
│   params      ?id= (admin)   ?redirect= (login)                                │
│   defenses    Cloudflare WAF · no rate-limit on /login                         │
│   candidates  ● ready        exposed .git → source disclosure                  │
│               ◐ conditional  IDOR /api/v1/users — needs: valid session         │
│               ○ blocked      SQLi /search — blocked by WAF → needs bypass       │
│   tried       probe_web ✓ · crawl ✓ · discover_content ✓ · check_known_vulns ✗ │
│   evidence    3 exchanges (sha256:9f2c… · 41ab… · 7d0e…)                        │
│   commands    /deep admin.acme.com · /send admin.acme.com · /evidence 9f2c     │
└────────────────────────────────────────────────────────────────────────────────┘
```

`j`/`k` move between hosts, `Enter` expands one. The **tried** line comes from the exploration graph via anchors (Knowledge §3.1); **evidence** lists hashes from the evidence store. The **commands** line is a hint: the operator types them in the composer after closing the view (or copies with `c`).

### 5.4 Focus — Network (`/recon-net`) and AD (`/recon-ad`) — modal, P3

Same frame, category-specific fields. Network: IP, open ports, services + versions, OS guess, validated CVEs (KEV-marked). AD:

```text
┌─ SurfacePilot · RECON ▸ AD ───────────────────[ corp.acme.local · Esc back ]──────┐
│ DOMAIN  corp.acme.local     users 412 · groups 38 · computers 96               │
│ ⚠ KERBEROASTABLE (3)        svc_sql · svc_backup · svc_web                      │
│ ⚠ AS-REP ROASTABLE (1)      j.doe                                               │
│ ◆ ACL PATHS                 Helpdesk → GenericAll → Domain Admins               │
│   SHARES                    \\fs01\backups (read) · \\fs01\hr$ (denied)         │
│   TRUSTS                    corp.acme.local ↔ legacy.acme.local                 │
└────────────────────────────────────────────────────────────────────────────────┘
```

Cloud and apps views follow in P5 with their own fields (resource type / exposure / IAM; endpoints / secrets / dependencies).

### 5.5 Critical alerts (`/alerts` — ambient, `dock-top`)

When the snapshot gains a new critical alert (CVSS ≥ 9, CISA KEV match, exposed secrets, unauthenticated admin surface), the rail widget calls `sdk.openWidget` on the alerts card, which docks under the top status bar:

```text
┌ ⚠ CRITICAL · exposed admin creds · admin.acme.com /.git/config · /alert a7 · /alerts to hide ┐
```

The backend also prints one transcript line, so the alert is visible in the classic CLI too. Non-critical notices (tool-doctor notes, coverage gaps) are batched into the digest (§6), never into this card. *(Opening a widget from another widget's state change is a P0 spike check.)*

### 5.6 Coverage ledger (`/cov` — modal)

```text
┌─ SurfacePilot · COVERAGE ──────────────────────────────────────[ Esc back ]─┐
│ ok 31 · fail 2 · skip 4 · scope incidents 0                              │
│ ✓ web/probe_web · web/crawl · net/discover_services(top) · osint/subs …  │
│ ✗ web/check_known_vulns admin.acme.com  timeout ×3   → /retry-intent 88  │
│ ✗ net/discover_services(full) 203.0.113.7  unreachable → /retry-intent 91 │
│ ⤿ web/discover_content /delete*  skipped — program rule exclude_paths     │
│ ⤿ all active  14:00–14:20  skipped — authorized window closed             │
└──────────────────────────────────────────────────────────────────────────┘
```

Built from intents and outcomes in the exploration graph (Auto-Recon §7.7). RoE skips name the rule that blocked them.

### 5.7 Enrichment (`/found` — chat + rail)

The operator types `/found cred svc_admin:… @ admin.acme.com` (or says it in prose). The **transcript** shows the Copilot's confirm-by-reasoning and the operator's own verification result; on confirmation the fact is written and the **rail** and any open focus view update from the snapshot: the credential appears, `◐ conditional` candidates it satisfies flip to `● ready`, and any re-recon sprint it unblocks shows in the wave line. (Architecture: Copilot §7.9.)

### 5.8 Evidence and ledger (`/evidence <hash>`, `/why <id>` — modal)

- `/evidence <hash>` — shows a captured request/response (headers + truncated body, `sensitive` values masked; `u` to unmask locally).
- `/why <answer-or-finding-id>` — the ledger chain behind an answer or finding: facts retrieved, model and seat, grounding-guard result, the intents and tool runs that produced the facts (Copilot §13.6).

### 5.9 Report preview (`/report` — modal)

`/report bb <finding>` (bug bounty) or `/report pentest` renders the generated Markdown in a scrollable modal; `e` writes it to `~/.surfacepilot/reports/…` (and PDF for pentest). Findings without evidence appear in a red "unverified observations" box; nothing is submitted anywhere (Copilot §7.11).

---

## 6. Long-haul UX — digests, pause, handoff

- **Digest (`/digest` — modal; also auto-offered after a pause).** "What changed / newly actionable / needs you" since the last digest: new findings, candidates that flipped, coverage gaps, backoff hosts, window changes. Alert batching widens as a run lengthens (Main Proposal §7).
- **Pause / resume (`/pause`, `/resume` — commands).** Backend checkpoint + graceful quiesce; the rail shows `paused`.
- **Handoff (`/handoff` — command).** Writes a Markdown shift summary (state, open threads, candidates in play, suggested next steps) to the engagement folder and prints its path.
- **Health on the rail.** GPU utilization, memory state, and backoff-host count, so a paced or backed-off recon looks paced, not stalled.
- **Bounded memory.** Widgets hold only the current snapshot; history lives in the backend and the ledger, never in the TUI process.

---

## 7. Commands and Keys

| Command | Kind | Effect |
|---|---|---|
| `/recon` · `/recon dock` | widget toggle | Recon rail (side) or dock (narrow terminals) |
| `/recon-web` · `/recon-net` · `/recon-ad` | modal widget | Category focus views |
| `/alerts` | widget toggle | Critical-alert card |
| `/cov` | modal widget | Coverage ledger |
| `/engage` | modal widget | RoE form → writes `/engage-confirm …` into the composer |
| `/evidence <hash>` · `/why <id>` · `/report …` · `/digest` | modal widget | Evidence, ledger trace, report preview, digest |
| `/deep <asset>` | skill command | Steer deep recon (Main Proposal §3.3) |
| `/send <asset>` | skill command | Push an asset + its findings into the conversation |
| `/found <fact>` | skill command | Enrichment (Copilot §7.9) |
| `/retest <finding>` | skill command | Record a retest outcome (Copilot §7.10) |
| `/retry-intent <id>` | skill command | Re-run a failed intent (RoE-checked) |
| `/mode white` · `/mode red` | skill command | Switch recon posture |
| `/pause` · `/resume` · `/handoff` | skill command | Long-haul controls |
| `/promote <capability>` | skill command | Live gate (Main Proposal §3.4) |

Keys inside modal widgets: `j`/`k` or `↑`/`↓` move, `Enter` expands, `c` copies the selected value or command, `Esc`/`q` closes. Ambient widgets take no keys (clicks on accordions only). *(How the SurfacePilot skill registers its slash commands in the pinned Hermes version is a P0 spike check.)*

---

## 8. P0 Widget Spike — checklist

The spike is throwaway code that answers these before any widget is built for real:

1. A compiled `.mjs` from TypeScript loads; `/widgets-reload` lists it under `loaded:`.
2. `node:fs` and `node:net` imports work inside a widget file under the pinned loader.
3. An ambient `top-right` rail of width 44 renders the §5.2 regions at 120 columns and stays readable at 110.
4. A snapshot update reaches the rail in ≤ 1 s; a killed backend shows `stale`, then recovers.
5. A widget can open another widget (`sdk.openWidget`) on a state change (needed for §5.5).
6. The SurfacePilot skill can expose slash commands (`/deep`, `/found`, …) under the pinned Hermes version, and a modal can place text into the composer (needed for §5.1); if it cannot, `/engage` falls back to printing the command for the operator to copy.

Each item is recorded pass/fail in `specs/gaps.md` (G-W1…G-W6) until closed.

---

## 9. Realistic Notes

- **The rail is narrow.** ~44 columns fits a summary, not a table. Detail lives in modal views; if daily use shows the rail is too cramped, a separate full-screen view in a split terminal (`surfacepilot watch`, a terminal program reading the same state channel) is the fallback — not planned now.
- **Widgets depend on Hermes internals.** The SDK is not a public, versioned API. The version pin and the contract test (Main Proposal §2) are the defense; a breaking SDK change costs a widget update, never an engagement.
- **The TUI never blocks on the backend.** Widgets render the last snapshot; a slow backend shows as `stale`, never as a frozen screen.
- **Classic CLI parity.** Every widget view has a text command equivalent, so the work never depends on the TUI being up.
