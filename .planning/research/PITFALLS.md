# Pitfalls Research

**Domain:** MCP server managing live Carrier eSIM/connectivity inventory, orders, plans, and multi-channel distribution (npm, Homebrew tap, Carrier CLI, hosted HTTP)
**Researched:** 2026-12-04
**Confidence:** MEDIUM — MCP protocol and telecom/eSIM API patterns are well documented; Carrier-specific handler behavior is **unverified in this git checkout** (planning seed only; implementations live in published `@carrierllc/mcp` per ARCHITECTURE.md)

## Scope note

Pitfalls below target **agent-controlled live connectivity**: autonomous retries, tool mis-selection across 161 tools, credential subsets, async order state, and release channels that silently float versions (`npx -y -p @carrierllc/mcp`). Generic advice is omitted unless tied to a concrete failure in this product.

---

## Critical Pitfalls

### Pitfall 1: Admin/write tools reachable with credentials that only imply “management”

**What goes wrong:**
An agent orders, suspends, reassigns, or deletes live profiles because the MCP session exposes **write (61) and admin (20) tools** alongside reads, while the user believed they only connected a storefront or trial key. A single successful `tools/call` can change billing, inventory, or subscriber connectivity.

**Why it happens:**
- MCP hosts vary in whether they **require confirmation for sensitive tool calls**; the protocol recommends it but does **not enforce** it ([MCP tools spec](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/server/tools.mdx)).
- Carrier MCP uses **three optional credentials** (`CARRIER_API_KEY`, `CARRIER_API_TOKEN`, `CARRIER_OCS_API_TOKEN`); each unlocks different tool families (`server.json`, `README.md`). Users and agents conflate “server started” with “safe/read-only.”
- Tool **annotations** (`readOnlyHint`, `destructiveHint`) are **untrusted metadata** unless the client trusts the server; they must not be the only safety layer (same MCP tools spec).

**How to avoid:**
- Register tools only for the **resolved credential profile**; fail closed when a handler’s required credential is missing (documented PRODUCT intent; verify in npm `dist`).
- Surface **tier in tool descriptions** (read / write / admin) and repeat in server `instructions` / prompts (5 documented prompts).
- For admin tier: require **explicit parameters** (e.g. `confirm_live_action: true`, target environment) where the API allows; map 403 from Carrier to clear `isError` text (“admin credential required”).
- Document per-host behavior: Claude/Cursor may not gate every write — **never rely on the client alone**.

**Warning signs:**
- Support tickets: “I only ran the test eSIM prompt but my fleet changed.”
- Integration tests pass with a **full** key but production Smithery config only passes `CARRIER_API_KEY` (`smithery.yaml` → storefront key only).
- `tools/list` count unchanged when rotating to a least-privilege key (should drop write/admin).

**Phase to address:**
**Phase: Tool surface & credential gating** — registry + bootstrap filter + annotation policy aligned with MCP spec.

---

### Pitfall 2: Agent retries create duplicate live orders (missing or opaque idempotency)

**What goes wrong:**
After a timeout or ambiguous MCP error, the agent retries `order_*` / `create_*` tools. The platform creates **two billable orders** or two profile allocations because the retry used a **new** idempotency key or none at all. User sees one “failed” tool result and one succeeded order in the portal.

**Why it happens:**
- Telecom/eSIM order APIs commonly return **201/202 + pending** and complete provisioning asynchronously ([1GLOBAL Connect quickstart](https://docs.conect-api.staging.1global.com/getting-started/quickstart/), [eSIM partner patterns summarized in industry docs](https://docs.esimhub.link/)).
- MCP `tools/call` has **no built-in idempotency**; correctness is entirely server-side.
- LLM agents **default to retry** unless tool descriptions forbid it and return **dedupe hints**.

**How to avoid:**
- Thread **`Idempotency-Key` / partner order id** from tool input (or deterministic hash of normalized args) through to Carrier APIs where supported.
- On duplicate key: return **200 + same order id** with `replayed: true` in structured content (pattern used by multiple MVNO APIs).
- Tool descriptions: “On timeout, **call get_order_status** with order_id; do **not** re-invoke create unless status is definitively failed.”
- Return **correlation id** in every write response for support cross-reference.

**Warning signs:**
- Duplicate orders within seconds sharing the same SKU/plan and ICCID/eSIM slot.
- Logs show two HTTP POSTs with different idempotency headers for one agent turn.
- Spike in partial-refund or cancel-after-duplicate ops.

**Phase to address:**
**Phase: Write-path safety & API client** — idempotency contract tests against Carrier sandbox/live test SKUs.

---

### Pitfall 3: Treating async “pending” as failure and compensating with destructive actions

**What goes wrong:**
Order tool returns `pending` or MCP surfaces a slow response as error. Agent calls **cancel**, **delete**, or **re-order** tools. Outcome: canceled live profile mid-provisioning, stuck OCS state, or duplicate entitlements.

**Why it happens:**
- eSIM provisioning is **multi-step** (order → profile generation → download/enable); status lags behind HTTP response ([async order pattern across eSIM APIs](https://developer.telgea.com/docs/partner/guides)).
- Agents optimize for **terminal success/failure** in one turn.
- Read tools for status may be **named similarly** to write tools (`get_order` vs `cancel_order`), worsening tool-space interference ([Microsoft Research: tool-space interference](https://www.microsoft.com/en-us/research/blog/tool-space-interference-in-the-mcp-era-designing-for-agent-compatibility-at-scale/)).

**How to avoid:**
- Standardize **state machine documentation** in tool outputs: `status`, `next_safe_actions`, `estimated_wait`.
- Write tools return **non-terminal** as success with `isError: false` when HTTP 202/accepted.
- Pair every async write with a **canonical poll tool** referenced in description.
- Block cancel tools unless status ∈ `{failed, stale_pending}` per policy (**unverified**: exact Carrier statuses must be mapped from live API).

**Warning signs:**
- High cancel rate immediately after create.
- Orders in `processing` with agent-attributed `cancel_order` in audit log.
- Customer-facing “QR not ready” followed by agent-driven delete.

**Phase to address:**
**Phase: Order lifecycle & agent ergonomics** — async semantics, prompts, golden-path tests for `test_global_1gb`.

---

### Pitfall 4: `test_global_1gb` simulation conflated with live inventory APIs

**What goes wrong:**
User completes the documented first-run flow (“order the free test eSIM `test_global_1gb`”) then pastes a **production API token**. The agent applies **live mutations** using mental model from the sandbox flow (wrong base URL, wrong auth, or tools that accept both). Alternatively, live tools run against **test SKU** assumptions and corrupt production reporting.

**Why it happens:**
- Onboarding is **simulation-first** by design (`.planning/PROJECT.md`, `README.md`) but implementation may be **the same tool names** against a free product SKU rather than isolated mock (**assumption** until codebase mapped).
- Three credential types increase chance of **cross-API calls** (storefront key for an OCS-only tool).

**How to avoid:**
- Make **environment / SKU explicit** in tool inputs where the platform supports it; reject live tier tools when `sku === test_global_1gb` and credential is production-admin (**policy TBD with API facts**).
- Prompts: first-run prompt only lists **allowlisted tools** for trial.
- Responses label `connectivity_mode: simulation | live` in structured content.

**Warning signs:**
- Live dashboard shows test SKU on paying accounts.
- OCS token used only in trial docs but appears in live fleet audit.
- User reports charges associated with “free test” wording.

**Phase to address:**
**Phase: Simulation on-ramp & prompts** — explicit contracts in README + MCP instructions.

---

### Pitfall 5: Partial failure across multi-step agent plans (inventory + order + assign)

**What goes wrong:**
Agent runs `create_order` (succeeds), `assign_package` (fails), then `retry assign` with wrong package id. Fleet ends with **orphan orders**, SIMs unassigned, or packages double-assigned to different ICCIDs.

**Why it happens:**
- Durable inventory tools require **`CARRIER_API_TOKEN`** while storefront flows use **`CARRIER_API_KEY`** (`server.json`). An agent session may have **only one** env var set (Smithery passes key only).
- No distributed transaction across MCP tool calls; each call is independent.
- Partial errors returned as generic strings → agent improvises recovery.

**How to avoid:**
- Return **structured errors**: `failed_step`, `recoverable`, `existing_resource_ids`.
- Document **minimum credential set** per workflow in prompts (“assign flow needs API token”).
- Implement **read-before-write** helpers or composite tools for critical flows (**product tradeoff**: fewer, coarser tools vs fine-grained 161 tools).

**Warning signs:**
- Inventory drift: orders without matching assign records.
- 403 on assign after successful order (token missing).
- Support playbooks mention “run assign again” without idempotency.

**Phase to address:**
**Phase: API client & workflow documentation** — credential matrix + composite golden paths.

---

### Pitfall 6: API drift — MCP schemas stale vs live Carrier API

**What goes wrong:**
Agent supplies arguments matching MCP `inputSchema` but Carrier returns **422/400** for renamed fields, new required enums, or deprecated endpoints. Agent loops variants, eventually hits a **write** with unsafe defaults or wrong enum (e.g. wrong plan region → wrong roaming charges).

**Why it happens:**
- **161 tools** baseline is hard to hand-maintain (README, smithery, registry).
- CI in this repo **only validates `server.json` / `smithery.yaml`**, not tool/API parity (`.github/workflows/ci.yml`).
- `server.json` version **0.13.89** already lags published npm **0.13.99** at architecture research time — signals release-metadata drift.

**How to avoid:**
- Contract tests: **OpenAPI diff** or recorded fixtures vs tool schemas (`api_coverage_gate` in project config).
- Fail release if breaking API change without **semver minor/major** bump on `@carrierllc/mcp`.
- `tools/list` **version** field or server capability advertising API revision.

**Warning signs:**
- Sudden cluster of validation errors on one tool after Carrier backend deploy.
- npm download spike + GitHub issues “tool X broken.”
- Registry `server.json` version ≠ npm latest.

**Phase to address:**
**Phase: Tool inventory & CI** — schema drift gates beyond JSON presence checks.

---

### Pitfall 7: Large tool catalog → wrong-tool selection and cross-tier mistakes

**What goes wrong:**
Agent invokes **`delete_*`** instead of **`get_*`**, or picks **admin** variant among near-duplicate names. One wrong call alters live connectivity; with 161 tools, probability rises per turn ([AWS MCP tool design — overlap and vague naming](https://aws.amazon.com/blogs/machine-learning/mcp-tool-design-practical-approaches-and-tradeoffs/), [tool-space interference](https://www.microsoft.com/en-us/research/blog/tool-space-interference-in-the-mcp-era-designing-for-agent-compatibility-at-scale/)).

**Why it happens:**
- MCP clients preload tool definitions into context; **large catalogs** degrade selection ([community reports on MCP tool count](https://www.reddit.com/r/mcp/comments/1xxrumi/loading_dozens_of_mcp_tools_burns_system_prompt/)).
- Similar descriptions across read/write pairs.
- **Tool poisoning** risk if descriptions ever incorporate untrusted API text ([OWASP MCP Tool Poisoning](https://community.owasp.org/attacks/MCP_Tool_Poisoning)).

**How to avoid:**
- Naming convention: **tier prefix** or consistent verb (`read_`, `update_`, `admin_`) — avoid `get_foo` vs `remove_foo` ambiguity.
- Paginate `tools/list`; consider **tool search** prompt or subset servers for narrow roles (**unverified** if already implemented in SDK server).
- Keep descriptions **short, distinct first line** stating tier and live-impact.
- Never embed user-controlled strings in tool metadata.

**Warning signs:**
- Telemetry: high call rate on destructive tools from chat-only sessions.
- Users report “agent deleted instead of listed.”
- A/B on description tweaks changes write call rate.

**Phase to address:**
**Phase: Tool inventory & agent UX** — naming audit, pagination, prompt subsets.

---

### Pitfall 8: `npx -y` and multi-channel release desync (npm vs Homebrew vs CLI)

**What goes wrong:**
- User installs via documented `npx -y -p @carrierllc/mcp carrier-mcp` and gets **latest npm** on every spawn while Homebrew pin or Carrier CLI bundles **older** behavior → incompatible env vars, missing tools, or changed CLI flags.
- Release pipeline updates npm but **forgets homebrew-carrier formula** or `carrier` CLI wrapper → `brew upgrade` users stuck; CI here does not catch it.

**Why it happens:**
- `-y` **always resolves** current registry version ([npm `npx` behavior](https://docs.npmjs.com/cli/v11/commands/npx)).
- Homebrew third-party taps track **formula commits**, not npm automatically ([Homebrew language formulae guidance](https://github.com/Homebrew/brew/blob/main/docs/Language-Specific-Formulae.md)).
- Multiple bins in published package: `carrier-mcp`, `carrier`, `mcp` (per ARCHITECTURE npm metadata).

**How to avoid:**
- Single **release checklist**: bump `@carrierllc/mcp`, `server.json` `version`, tap formula, CLI vendored version, changelog with **breaking tool renames**.
- Document **pinning**: `npx -p @carrierllc/mcp@<version>` for reproducible agents.
- Automated job: `npm view version` == `server.json` == tap `url` version.

**Warning signs:**
- Issue: “works in Cursor, fails in brew-installed carrier.”
- MCP registry schema version mismatch with npm.
- Post-release uptick in “tool not found” (removed/renamed tool with floating npx).

**Phase to address:**
**Phase: Release & distribution contracts** — coupled versioning and pin documentation.

---

### Pitfall 9: Hosted HTTP MCP auth scopes vs stdio env — privilege expansion

**What goes wrong:**
User authenticates to `https://mcp.carrier.llc/mcp` with Google/GitHub; session receives **broader Carrier scopes** than intended. Agent performs admin writes that stdio users with only `CARRIER_API_KEY` cannot — or the opposite, silent failure mid-workflow.

**Why it happens:**
- MCP HTTP transport supports **OAuth and step-up scopes** ([MCP authorization](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/index.mdx)); mapping OAuth identity → Carrier credentials is easy to get wrong.
- Same tool names on stdio and remote; agents assume parity.

**How to avoid:**
- **Parity matrix**: tool visible iff backend credential allows, per transport.
- Log **auth mechanism + effective tier** server-side (no secrets in logs).
- Document that hosted login may attach **full account** access — encourage least-privilege API keys for automation where product allows.

**Warning signs:**
- Remote-only admin incidents.
- tools/list cardinality differs stdio vs hosted for same user story.

**Phase to address:**
**Phase: Hosted transport & auth** — scope mapping tests.

---

### Pitfall 10: Error bodies leak PII/secrets into agent context

**What goes wrong:**
Carrier API error includes MSISDN, ICCID, API key echo, or JWT snippet. MCP returns raw body to agent → **exfiltration via next tool** or stored in client logs ([MCP attack surface surveys](https://unit42.paloaltonetworks.com/model-context-protocol-attack-vectors/)).

**Why it happens:**
- Quick integration maps HTTP errors 1:1 to tool text.
- Agents are **exfiltration channels** when combined with other MCP servers.

**How to avoid:**
- Sanitize errors: stable `code`, public `message`, internal `detail_id`.
- Never return full auth headers or QR activation payloads in errors.
- Redact in structured content; full detail only in server-side audit.

**Warning signs:**
- Agent transcripts contain ICCID/IMSI patterns in tool errors.
- Security scan flags PII regex in MCP responses.

**Phase to address:**
**Phase: API client & security** (`security_enforcement` / ASVS in project config).

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Expose all 161 tools whenever any credential is set | Simple bootstrap | Wrong-tier accidents; huge agent context | Never for production keys |
| Hand-maintained tool schemas | Ship one-off tools fast | Drift, 422 loops, silent wrong enums | Only with codegen pipeline planned same milestone |
| Retry HTTP 5xx without idempotency keys | Higher success rate in demos | Duplicate live orders | Never on billing/order create |
| Rely on MCP client confirmation for writes | Less server code | Inconsistent protection across hosts | Never as sole control |
| `npx -y` in all install docs | Always latest features | Non-reproducible incidents, tap skew | Document alongside pinned install |
| Smithery only passes `CARRIER_API_KEY` | Simple onboarding | Assign/inventory flows fail or confuse | OK for storefront-only listing if tools gated |

---

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Carrier storefront API (`CARRIER_API_KEY`) | Using for `assign_package` / inventory | Require `CARRIER_API_TOKEN`; clear MCP error |
| Carrier OCS (`CARRIER_OCS_API_TOKEN`) | Mixing with storefront order IDs | Separate tool namespace; document ID spaces |
| Async order APIs | Polling create endpoint | Poll dedicated status resource; document TTL |
| Idempotency | New UUID per agent retry | Stable key from client-supplied `client_request_id` |
| MCP Streamable HTTP | Treating like stateless REST | Honor `Mcp-Session-Id`; session-bound auth |
| Smithery `commandFunction` | Assuming all env vars from registry | Only `CARRIER_API_KEY` injected; document gaps |
| MCP registry `server.json` | Version field cosmetic | Keep equal to npm release artifact |

---

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| `tools/list` returns 161 full schemas every session | Slow MCP init; token burn | Pagination, lazy schema, or tiered lists | ~50+ tools with fat JSON schemas |
| Agent polls order status in tight loop | Rate limits; account lock | Backoff + `retry_after` in tool output | High-traffic hosted MCP |
| Synchronous wait inside `tools/call` for provisioning | Client timeouts → duplicate retries | Return early pending + poll tool | Profile gen > MCP host timeout |
| Logging full API bodies | Disk + leak risk | Structured concise logs | First production traffic |

---

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Admin tools without server-side tier check | Full account takeover via prompt injection | Credential + role check per handler |
| Trusting `destructiveHint: false` from server | Client skips confirmation | Server-side policy independent of hints |
| Hosted MCP session fixation | Cross-user tool calls | Bind session to auth principal |
| Prompt injection via order notes / SIM labels echoed in tool descriptions | Tool poisoning chain | Sanitize third-party fields before catalog |
| Passing API keys through tool arguments | Keys in chat logs | Env-only secrets; reject inline keys in schema |

---

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| “Server exits if no env” with no hint which of three vars | Abandoned install | Actionable stderr: which credential unlocks which tier |
| Write succeeds message without order id | Agent cannot poll | Always return ids + next step |
| Test eSIM and live SKUs share labels | Accidental spend | Visible `live: true` in human-readable output |
| 161 tools in first message | Overwhelmed integrators | 5 prompts + narrow first-run tool allowlist |

---

## "Looks Done But Isn't" Checklist

- [ ] **Test eSIM path:** Verifies end-to-end **status polling**, not only create returns 200 — check terminal state `active`/`ready` (**Carrier states unverified**).
- [ ] **Write tools:** Idempotency proven under **duplicate `tools/call`** simulation, not only happy path.
- [ ] **Credential gating:** `tools/list` count changes when removing `CARRIER_API_TOKEN` / OCS token — inventory tools actually absent.
- [ ] **MCP annotations:** Destructive admin tools have `destructiveHint: true` and descriptions state live impact.
- [ ] **Release:** `server.json` version matches npm; Homebrew tap PR merged (**not validated in this repo CI**).
- [ ] **API drift:** CI fails on OpenAPI/schema diff, not only JSON valid.
- [ ] **Hosted vs stdio:** Same tool name maps to same backend authorization test vectors.
- [ ] **Errors:** Sample 403/422 responses contain **no** ICCID/keys in agent-visible text.

---

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Duplicate order | MEDIUM | Identify idempotency collision in billing; cancel/refund per Carrier policy; fix agent prompt |
| Wrong live write (suspend/delete) | HIGH | Restore from backup/suspend reversal APIs if exist; incident comms; disable admin tools via credential rotation |
| Orphan order after partial assign | MEDIUM | Reconcile via inventory read tools; manual assign with idempotent key |
| Schema drift in production | LOW–MEDIUM | Hotfix npm; pin users; rollback tap formula |
| Credential over-exposure in chat | HIGH | Rotate keys; scrub logs; narrow tool surface |

---

## Pitfall-to-Phase Mapping

Recommended roadmap phases (align when `ROADMAP.md` is generated):

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| Credential / tier boundary | Tool surface & credential gating | tools/list cardinality per env profile |
| Duplicate orders / retries | Write-path safety & API client | Duplicate-call integration test |
| Async pending mishandled | Order lifecycle & prompts | State machine test on `test_global_1gb` |
| Simulation vs live confusion | Simulation on-ramp & prompts | Structured `connectivity_mode` in responses |
| Multi-step partial failure | API client & workflow docs | Key-only vs token-required E2E scripts |
| API / schema drift | Tool inventory & CI | OpenAPI diff gate in release |
| Wrong-tool selection (161 tools) | Tool inventory & agent UX | Naming lint; destructive call rate metric |
| npm/Homebrew/CLI desync | Release & distribution | Version equality automation |
| Hosted auth scope mismatch | Hosted transport & auth | Parity tests stdio vs HTTP |
| PII in errors | API client & security | Redaction unit tests |

---

## Sources

### Official / high authority
- [MCP Specification — Tools](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/server/tools.mdx) — annotations, sensitive operations, client confirmation (HIGH)
- [MCP Specification — Authorization](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/index.mdx) — OAuth, step-up scopes (HIGH)
- [MCP apps authorization extensions](https://apps.extensions.modelcontextprotocol.io/api/documents/authorization.html) (MEDIUM)
- Carrier MCP product docs in-repo: `README.md`, `server.json`, `.planning/PROJECT.md` (HIGH for product intent)
- CI scope: `.github/workflows/ci.yml` (HIGH, observed)

### Industry patterns (telecom / eSIM APIs)
- [1GLOBAL Connect — idempotency quickstart](https://docs.conect-api.staging.1global.com/getting-started/quickstart/) (MEDIUM)
- [eSIMHub API docs](https://docs.esimhub.link/) (MEDIUM)
- [Telgea partner guides — async flows](https://developer.telgea.com/docs/partner/guides) (MEDIUM)

### MCP ecosystem / agent behavior
- [AWS — MCP tool design tradeoffs](https://aws.amazon.com/blogs/machine-learning/mcp-tool-design-practical-approaches-and-tradeoffs/) (MEDIUM)
- [Microsoft Research — Tool-space interference](https://www.microsoft.com/en-us/research/blog/tool-space-interference-in-the-mcp-era-designing-for-agent-compatibility-at-scale/) (MEDIUM)
- [OWASP — MCP Tool Poisoning](https://community.owasp.org/attacks/MCP_Tool_Poisoning) (MEDIUM)
- [Unit 42 — MCP attack vectors](https://unit42.paloaltonetworks.com/model-context-protocol-attack-vectors/) (MEDIUM)

### Distribution
- [npm npx command behavior](https://docs.npmjs.com/cli/v11/commands/npx) (HIGH)
- [Homebrew — Language-specific formulae](https://github.com/Homebrew/brew/blob/main/docs/Language-Specific-Formulae.md) (MEDIUM)

### Internal research cross-reference
- `.planning/research/ARCHITECTURE.md` — observed seed facts, npm metadata, version drift note (HIGH for repo state)

### Unverified assumptions (must validate against `@carrierllc/mcp` source / Carrier API)
- Exact idempotency header support on Carrier backends
- Whether `test_global_1gb` uses same tools as live with SKU filter vs separate endpoints
- Current use of MCP `tools/list` pagination for 161 tools
- Homebrew tap automation details (referenced in PROJECT, not in this checkout)

---
*Pitfalls research for: Carrier MCP — agent-controlled live eSIM/connectivity*
*Researched: 2026-12-04*
