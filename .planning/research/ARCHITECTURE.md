# Architecture Research

**Domain:** Production MCP server surface for a live telecom/connectivity API (Carrier MCP)
**Researched:** 2026-12-04
**Confidence:** MEDIUM (protocol mechanics HIGH; in-repo implementation LOW — see observed facts)

## Observed facts (this checkout)

These are verifiable in `/tmp/gsd-seed-work/carrier-mcp` at seed time. They are **not** inferred modules.

| Fact | Source |
|------|--------|
| Planning seed only: no `package.json`, no `src/`, no tool implementations in git tree at `HEAD` | `git ls-tree -r HEAD` |
| Documented surface: **161 tools** (80 read / 61 write / 20 admin), **5 prompts** | `README.md`, `smithery.yaml`, `.planning/PROJECT.md` |
| npm package **`@carrierllc/mcp`**, registry id **`llc.carrier/mcp`**, CLI entry **`carrier-mcp`** | `README.md`, `server.json` |
| **`server.json` version `0.13.89`** (published npm at research time: **`0.13.99`** — drift to reconcile) | `server.json`, `npm view` |
| **stdio** local transport; **streamable HTTP** hosted at `https://mcp.carrier.llc/mcp` | `server.json`, `README.md` |
| **Three credential env vars** gate startup and tool families: `CARRIER_API_KEY`, `CARRIER_API_TOKEN`, `CARRIER_OCS_API_TOKEN`; **server exits if none set** | `README.md`, `server.json` |
| On-ramp: free test eSIM **`test_global_1gb`** / simulation-first ordering | `README.md`, `.planning/PROJECT.md` |
| Release contracts called out: npm, **Homebrew tap**, **Carrier CLI** | `.planning/PROJECT.md` |
| CI in this repo validates **`server.json`** and **`smithery.yaml`** only (no compile/test of server code here) | `.github/workflows/ci.yml` |
| Published npm metadata (not source): depends on **`@modelcontextprotocol/sdk`**, **zod**, **commander**; bins `carrier-mcp`, `carrier`, `mcp` → `dist/*` | `npm view @carrierllc/mcp` |

**Implication for roadmap:** First implementation phase must **map the real codebase** (likely full `main` branch and/or unpacked npm `dist`) before naming files or refactoring. Recommendations below are **target boundaries** for evolving the existing product, not a greenfield layout.

---

## Standard Architecture

### System Overview

Carrier MCP is best modeled as a **thin protocol adapter** over **Carrier API clients**, with **credential-dependent capability gating** and **shared core** for both stdio and hosted HTTP.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     MCP clients (Claude, Cursor, VS Code, Smithery)      │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ JSON-RPC (stdio │ Streamable HTTP)
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Transport adapters (thin)                                                │
│  • stdio: newline-delimited JSON on stdin/stdout; logs on stderr only   │
│  • HTTP: single MCP endpoint; Mcp-Session-Id; auth at edge (hosted)     │
├─────────────────────────────────────────────────────────────────────────┤
│ MCP session core (@modelcontextprotocol/sdk server)                     │
│  • initialize / capabilities (tools, prompts, listChanged)              │
│  • tools/list (+ pagination) │ tools/call │ prompts/*                   │
│  • optional: instructions string for agent onboarding                   │
├─────────────────────────────────────────────────────────────────────────┤
│ Tool surface layer                                                       │
│  • Tool catalog (inventory): name, schemas, tier read/write/admin      │
│  • Registration: filter by resolved credentials                        │
│  • Handler dispatch → validate (zod) → policy → API client             │
│  • Annotations: readOnlyHint / destructiveHint / openWorldHint          │
├─────────────────────────────────────────────────────────────────────────┤
│ Policy & safety                                                          │
│  • Credential → enabled tool sets                                      │
│  • Write/admin guards (idempotency keys, confirmation metadata)           │
│  • Simulation path (test_global_1gb) vs live mutations                 │
│  • Rate limits, error sanitization, audit logging                       │
├─────────────────────────────────────────────────────────────────────────┤
│ API client layer (Carrier platform)                                     │
│  • Storefront / management API (API key)                                 │
│  • Durable inventory API (API token)                                     │
│  • OCS API (OCS token)                                                  │
│  • Shared: retries, timeouts, correlation IDs, structured errors         │
└─────────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
                    Carrier live connectivity platform
```

### Component Responsibilities

| Component | Responsibility | Notes for Carrier MCP |
|-----------|----------------|------------------------|
| **Tool inventory / contracts** | Single source of truth for tool names, `inputSchema`/`outputSchema`, descriptions, tier (read/write/admin), API mapping | Must stay aligned with live Carrier OpenAPI or internal route map; README counts are **baseline to verify**, not invariant |
| **API client / auth** | Resolve credentials at bootstrap; build authenticated HTTP clients; map 401/403 to MCP `isError` results | Three env vars → **partial tool surface**; document which tools require which credential |
| **Transport / session** | stdio subprocess lifecycle; HTTP Streamable MCP with optional `Mcp-Session-Id`; no non-JSON on stdout (stdio) | Hosted remote per `server.json`; local `npx -y -p @carrierllc/mcp carrier-mcp` |
| **Simulation vs live** | Safe onboarding via `test_global_1gb`; prevent accidental live writes during “try it” flows | Product requirement: simulation-first; implementation may be API-backed (free SKU) not local mock |
| **Generated docs / tests** | Registry docs, schema drift checks, contract/snapshot tests against API | Large tool count (161+) needs generation or codegen pipeline, not hand-maintained duplicates |
| **Release coupling** | Version sync: npm, `server.json`, MCP registry, Homebrew formula, `carrier` CLI | PROJECT constraint: predictable npm + tap + CLI contracts |

---

## Workstream boundaries (recommended)

Structure work **by dependency**, not by transport or by “one folder per tool.”

### 1. Tool inventory and contracts

**Owns:** Canonical tool registry, JSON Schema for inputs/outputs, tier metadata, mapping to Carrier API operations, MCP annotations.

**Does not own:** HTTP wire format, Clerk/session auth for hosted, Homebrew formulas.

**Boundary rules:**

- Handlers consume **registry entries** by id; no ad-hoc tool definitions in transport code.
- **Read / write / admin** is product taxonomy; express in registry and mirror in MCP `annotations` (`readOnlyHint` for read; write/admin typically `readOnlyHint: false`, `destructiveHint` as appropriate; `openWorldHint: true` for all live API tools).
- Prefer **`outputSchema` + `structuredContent`** for high-volume tools so agents parse consistently (MCP spec: optional but valuable at scale).

**Unknown until mapped:** Whether tools are generated from OpenAPI, maintained in TS objects, or hybrid; pagination of `tools/list` for 161 tools.

### 2. API client and authentication

**Owns:** Startup credential detection, client factories, request signing/headers, error normalization, per-API base URLs.

**Does not own:** MCP `initialize` or Smithery `commandFunction` (only consumes env shape).

**Observed contract:** At least one of `CARRIER_API_KEY`, `CARRIER_API_TOKEN`, `CARRIER_OCS_API_TOKEN` required or process exits (`README.md`, `server.json`). Subsets enable different tool families (storefront vs inventory vs OCS).

**Recommended pattern:**

```
Bootstrap → CredentialProfile { key?, token?, ocs? }
         → EnabledToolSets = f(profile)
         → HttpClients per backend
         → Inject into ServerContext for handlers
```

### 3. Transport and session behavior

**Owns:** Wiring MCP SDK to stdio vs HTTP; session headers; graceful shutdown.

**Authoritative MCP rules (stdio):** Messages on stdout only; newline-delimited JSON; stderr for logs ([Transports — stdio](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)).

**Authoritative MCP rules (HTTP):** Streamable HTTP POST/GET on one endpoint; optional `Mcp-Session-Id` after `initialize`; `MCP-Protocol-Version` header; auth and Origin validation required for public endpoints ([Transports — Streamable HTTP](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)).

**Lifecycle:** `initialize` → `initialized` → operation → transport shutdown ([Lifecycle](https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle)).

**Boundary:** Transport adapters call **one** `createMcpServer(context)` factory; no duplicate tool lists per transport.

**Inferred (npm deps, unverified in repo):** Hosted path may use **Clerk** + **Cloudflare/Sentry** — confirm in full codebase before changing auth.

### 4. Simulation vs live operations

**Owns:** Onboarding flows, documentation/prompts that steer to `test_global_1gb`, guardrails on write/admin tools (idempotency, dry-run semantics if API supports).

**Does not own:** Carrier core billing/provisioning logic.

**Recommended layering:**

| Layer | Role |
|-------|------|
| **Prompts** (5 documented) | First-run playbook: install → order test eSIM → show status |
| **Tool descriptions** | Explicit “live connectivity” vs test SKU |
| **Handler policy** | Optional server-side checks: block destructive admin without explicit flags when using limited credentials |
| **API** | Free test product is likely **real API** with safe SKU, not an in-process simulator — verify with platform team |

Anti-goal: a second parallel “fake API” unless maintenance cost is justified.

### 5. Generated documentation and tests

**Owns:** Tool list exports for README/Smithery, JSON Schema diff vs live API, regression tests for handlers.

**Does not own:** Marketing site copy beyond generated counts.

**Recommended pipeline (order):**

1. **Inventory snapshot test** — tool count by tier matches published baseline (or intentional delta with changelog).
2. **Schema validation** — every registered tool has valid JSON Schema; zod aligns with `inputSchema`.
3. **Contract tests** — recorded HTTP fixtures per tool against sandbox/staging Carrier API (no secrets in repo).
4. **MCP protocol smoke** — `tools/list`, sample `tools/call` read-only tools via stdio integration test.
5. **Doc generation** — README tool counts, `server.json` / Smithery descriptions from same registry.

This seed repo’s CI is a **downstream consumer** of that pipeline once server source lives here or in the same monorepo branch.

### 6. npm / Homebrew / CLI release coupling

**Owns:** Version bumps, publish artifacts, tap formula update, CLI compatibility.

**Observed entrypoints (npm):** `carrier-mcp` (server), `carrier` (CLI), `mcp` (alias to server).

**Coupling matrix:**

| Artifact | Must stay in sync |
|----------|-------------------|
| `@carrierllc/mcp` version | `server.json` `version`, package `packages[].version` |
| MCP registry | `server.json` `name`, env var docs |
| Smithery | `smithery.yaml` startCommand + npx `-p @carrierllc/mcp` |
| Homebrew tap | Formula version + URL/checksum of release tarball or npm |
| Carrier CLI | Expects compatible MCP version or embedded runner |

**Recommended release train:** single version bump → build `dist` → test → `npm publish` → update tap → verify `npx` and Homebrew install → tag.

---

## Recommended project structure (evolutionary)

**Not asserted as current layout** — use after codebase mapping confirms or adapts:

```
src/
├── index.ts              # stdio entry (carrier-mcp)
├── cli.ts                # carrier CLI
├── server/
│   ├── create-server.ts  # MCP SDK wiring, capabilities, instructions
│   └── context.ts        # CredentialProfile, clients, enabled tools
├── transport/
│   ├── stdio.ts
│   └── http.ts           # if in same package
├── tools/
│   ├── registry.ts       # or generated registry/
│   ├── tiers.ts          # read | write | admin metadata
│   └── handlers/         # thin: validate → client call → map result
├── api/
│   ├── storefront-client.ts
│   ├── inventory-client.ts
│   └── ocs-client.ts
├── policy/
│   ├── simulation.ts
│   └── idempotency.ts
└── prompts/

generated/                # optional: OpenAPI → tools
scripts/
├── sync-server-json.ts
├── sync-readme-counts.ts
└── verify-tool-inventory.ts
tests/
├── inventory.test.ts
├── mcp-smoke.test.ts
└── contracts/
```

**Rationale:** Keeps **161+ tools** from collapsing into one file; keeps **transports** and **releases** from forking business logic.

---

## Data flow

### Request flow (tools/call)

```
Agent client
    → MCP tools/call { name, arguments }
Transport adapter
    → McpServer handler lookup
Tool handler
    → zod / JSON Schema validate
    → Policy (tier, credentials, simulation)
    → Carrier API HTTP request
    → Map response → ToolResult (content + structuredContent, isError)
    ← JSON-RPC result
```

### Credential → visible tools

```
Env vars at process start
    → CredentialProfile
    → Filter registry → tools/list result
    → (optional) notifications/tools/list_changed if dynamic upgrade
```

If credentials can change without restart (hosted OAuth), **`listChanged: true`** and session-scoped profile updates are required per [Tools capability](https://modelcontextprotocol.io/specification/2025-06-18/server/tools).

### stdio vs hosted

| Aspect | stdio (`npx carrier-mcp`) | Hosted (`https://mcp.carrier.llc/mcp`) |
|--------|---------------------------|----------------------------------------|
| Auth | User env vars | Sign-in (README: Google/GitHub/email) + server-side token mapping |
| Session | Process lifetime | HTTP `Mcp-Session-Id` |
| Scaling | One user, one subprocess | Multi-tenant; isolate session state |
| Logging | stderr only | Structured logs; no secret leakage in tool results |

---

## Dependency-aware build order (roadmap phases)

Use this order to **extend** the production server without a rewrite:

```
Phase A: Codebase & API map (blocking)
    └── Inventory existing tools, handlers, clients, transports in full repo/npm

Phase B: Contract layer
    └── Single registry + tier/annotation rules + inventory tests
    └── Depends on: A

Phase C: API client hardening
    └── Unified errors, timeouts, idempotency for write/admin
    └── Depends on: A

Phase D: MCP core + transport parity
    └── Shared create-server; stdio + HTTP behavior per spec
    └── Depends on: B, C

Phase E: Simulation / onboarding
    └── Prompts + test_global_1gb path + write guards
    └── Depends on: B, C (can overlap D)

Phase F: Docs & CI depth
    └── Generated counts, contract tests, MCP smoke in CI
    └── Depends on: B

Phase G: Release train
    └── server.json sync, npm, Homebrew, CLI verification
    └── Depends on: F (or minimal F for publish gates)
```

Parallelism: **B + C** after **A**; **D** after B/C; **G** gates on green F.

---

## Scaling considerations

| Scale | Adjustment |
|-------|------------|
| Tool count ~160+ | Registry generation, `tools/list` pagination, lazy handler loading |
| Many stdio users | npm package size, cold start via npx; document pinning version |
| Hosted multi-tenant | Per-session credential vault, strict session isolation, rate limits |
| API churn | Contract tests + automated OpenAPI diff; block release on breaking mapping |

**First bottleneck:** Schema drift between MCP tools and Carrier API — fix with generated contracts and CI, not manual README edits.

---

## Anti-patterns

### Duplicating tool definitions per transport

**Wrong:** Separate tool arrays for stdio and HTTP. **Instead:** One registry; transports only differ in auth/session.

### Treating README counts as source of truth

**Wrong:** Hand-edit “161 tools” without registry test. **Instead:** Generate counts; PROJECT.md already says verify against implementation.

### Logging on stdio stdout

**Wrong:** `console.log` debugging in server process. **Breaks MCP clients** (stdio transport). **Instead:** stderr only.

### Security from annotations alone

**Wrong:** Rely on `readOnlyHint` for authorization. **Instead:** Enforce tier + credential at handler; annotations for UX only (spec: annotations untrusted unless trusted server).

### Big-bang rewrite for “clean architecture”

**Wrong:** New repo layout before inventory. **Instead:** Strangle: extract registry and clients incrementally behind existing handlers.

---

## Integration points

### External services

| Service | Pattern | Notes |
|---------|---------|-------|
| Carrier APIs | REST via typed clients (aws4fetch per npm) | Three credential families |
| MCP registry | `server.json` schema 2025-12-11 | Keep env docs accurate |
| Smithery | stdio `commandFunction` passes `CARRIER_API_KEY` | Validated in CI |
| npm | `@carrierllc/mcp` | `npx -y -p` install path |
| Hosted auth | Likely Clerk (npm dep) | Verify in full source |

### Internal boundaries

| Boundary | Communication |
|----------|----------------|
| Registry ↔ Handlers | Stable tool id + typed context |
| Handlers ↔ API clients | Request DTOs; no raw fetch in handlers |
| Policy ↔ Handlers | Pre-call hook / wrapper |
| Release scripts ↔ Registry | Read version + tool counts at build time |

---

## Unknowns requiring codebase mapping

Before detailed phase plans, confirm in **full `Lifecycle-Innovations-Limited/carrier-mcp` main** (or published `dist`):

1. Where tool definitions live and whether OpenAPI/codegen is used.
2. How `CARRIER_API_*` maps to each tool group (machine-readable matrix).
3. Whether hosted HTTP lives in this package or a separate worker repo.
4. Homebrew tap location and formula update automation.
5. Existing idempotency patterns for write/admin tools.
6. Whether `tools/list` is paginated today for 161 tools.
7. Version drift process between `server.json` (0.13.89) and npm (0.13.99).

---

## Sources

- [MCP Transports (2025-06-18)](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports) — stdio, Streamable HTTP, sessions
- [MCP Lifecycle (2025-06-18)](https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle) — initialize, capabilities
- [MCP Tools (2025-06-18)](https://modelcontextprotocol.io/specification/2025-06-18/server/tools) — list/call, schemas, security
- Repo: `README.md`, `server.json`, `smithery.yaml`, `.planning/PROJECT.md`, `.github/workflows/ci.yml`
- Published package metadata: `npm view @carrierllc/mcp` (version/deps/bins only)

---
*Architecture research for: Carrier MCP production server surface*
*Researched: 2026-12-04*
