# Feature Research

**Domain:** Agent-facing MCP control plane for programmable eSIM / MVNO connectivity (operators, integrators, and automation agents — not retail end-customers)
**Researched:** 2026-12-04
**Confidence:** MEDIUM-HIGH (official Carrier catalogs and OpenAPI cross-checked; some marketing-page count drift remains)

## Feature Landscape

### Table Stakes (Users Expect These)

Features integrators and operator agents assume exist. Missing these makes the MCP server feel incomplete or unsafe for production operations.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **Full API parity via named MCP tools** | Agents adopt MCP to avoid hand-wrapping REST; gaps force fallback to raw HTTP | HIGH | Public catalog lists **161** tools with `name`, `scope`, `description` ([mcp-tools.json](https://carrier.llc/docs/mcp-tools.json)). Seed README matches **80 read / 61 write / 20 admin**. Treat count as **verified baseline**, not immutable contract — reconcile each release against catalog + OpenAPI (**188** paths, **20** tags). |
| **Discoverable tool list (`tools/list`)** | MCP clients load capabilities at session start | LOW | MCP spec requires paginated `tools/list`, `tools/call`, schemas, and execution errors in results ([MCP tools spec](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2025-06-18/server/tools.mdx)). |
| **Explicit read / write / admin separation** | Connectivity mutations affect live subscribers, balances, and inventory | MEDIUM | Each Carrier tool carries `scope: read|write|admin`. Product tiers map to Free / Pro / Enterprise ([Carrier MCP product](https://carrier.llc/products/carrier-mcp/)). Agents expect scope visible **before** invocation, not only in prose docs. |
| **Credential gating by capability** | Wrong token scope must not silently expose admin or OCS operations | MEDIUM | README documents `CARRIER_API_KEY`, `CARRIER_API_TOKEN`, `CARRIER_OCS_API_TOKEN`; hosted flow uses OAuth. **Admin** tools additionally require account tier + `CARRIER_ADMIN_ENABLED` per product page (not repeated in seed README — verify in server code). |
| **Subscriber / ICCID operations (read)** | Fleet operators live in subscriber records | MEDIUM | ~77 catalog tools reference subscribers in descriptions; API supports list/get, packages, usage, location, SMS, notes ([api.md](https://carrier.llc/docs/api.md)). |
| **Plans, packages, and catalog reads** | Agents cannot compose orders without plan metadata | MEDIUM | Plan/package/top-up language appears in ~69 tool descriptions; OpenAPI `Packages`, `Connectivity`, `Subscribers` tags. |
| **Order & intent lifecycle visiblity** | “Create eSIM” is async across payment, issuance, delivery | MEDIUM | REST: `POST /v1/connectivity/intents` (+ idempotency), confirm step, storefront order GET/cancel/rollback ([api.md](https://carrier.llc/docs/api.md)). Agents expect **status polling tools**, not one-shot “done” responses. |
| **Inventory issuance with idempotency** | Double-clicks and retries must not mint duplicate SIMs | HIGH | API: `issue-from-inventory` keyed by `X-Idempotency-Key`; rollback by key. Agent playbook: reuse stable `request_key`, stop on `OUTCOME_UNKNOWN` / `MANUAL_RECONCILIATION_REQUIRED` ([agents docs](https://www.carrier.llc/docs/agents/)). Only **1** catalog tool mentions “idempot” explicitly — documentation gap for agents. |
| **Actionable tool descriptions** | With 161 tools, descriptions are the primary UX | MEDIUM | Descriptions follow “Use this to…” pattern with params and risk notes; **48** mention `confirm`. Destructive admin tools include explicit warnings (e.g. `clean_all_packages` “DANGEROUS… irreversible”). |
| **Structured failures** | Agents need machine-parseable errors to recover | LOW | MCP: validation/execution failures as tool results with `isError: true`. Carrier API exposes HTTP status semantics in OpenAPI (agents should surface correlation ids where API provides them — verify per tool). |
| **stdio + hosted transports** | Claude Desktop/Cursor use stdio; cloud agents use HTTP | MEDIUM | stdio: `npx -y -p @carrierllc/mcp carrier-mcp`; hosted: `https://mcp.carrier.llc/mcp` with OAuth 2.1 + PKCE ([mcp-server page](https://carrier.llc/mcp-server/)). |
| **Fail-fast startup without credentials** | Prevents “empty” MCP that fails mid-task | LOW | Seed README: server exits if no env vars set. Operators expect clear error text listing which variable enables which tool families. |
| **Operator billing / account reads** | Resellers manage sub-accounts and balances | MEDIUM | Tools like `list_reseller_accounts`, `get_reseller_info`, `esim_status_per_account`; OpenAPI `Accounts`, `Reseller`, `Billing`. |
| **Webhook configuration (operator)** | Live operations integrate with external systems | MEDIUM | Five catalog tools reference webhooks; API supports connectivity webhook endpoints and Bridge4IP relay config ([api.md](https://carrier.llc/docs/api.md)). |
| **Release artifacts: npm, CLI bundle, registry metadata** | Downstream installs pin versions | MEDIUM | npm `@carrierllc/mcp` (latest observed **0.9.3**); MCP registry name `llc.carrier/mcp`. PROJECT requires Homebrew tap + CLI contract preservation. |
| **OpenAPI as source of truth for REST mapping** | SDK/MCP drift breaks trust | MEDIUM | Live spec: `https://api.carrier.llc/openapi.json`. Table-stakes process: codegen or CI diff against MCP catalog on release. |

### Differentiators (Competitive Advantage)

Not required for a minimal MCP wrapper, but aligned with Carrier’s “Stripe for telecom” positioning and PROJECT core value (complete, predictable, **safe** surface).

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Simulation-first onboarding (`test_*` plans)** | Try full order flow without spend or live network | MEDIUM | `test_global_1gb` documented as simulated, non-installable practice path ([developers](https://carrier.llc/developers/), [API product](https://carrier.llc/products/carrier-api/)). Differentiates from APIs that only offer sandbox keys without domain-specific simulation semantics. |
| **Thin “intent” MCP for first run** | Reduces tool sprawl for new agents | MEDIUM | `carrier-intent` + agent skill issues one connectivity intent with reuse label; full 161-tool server positioned for operators ([developers](https://carrier.llc/developers/)). |
| **Workflow MCP prompts** | Guides multi-step operator tasks | LOW-MEDIUM | Five server prompts in catalog: `fleet_health_report`, `subscriber_deep_dive`, `revenue_optimization`, `coverage_analysis`, `bulk_operations_planner` ([mcp-tools.json](https://carrier.llc/docs/mcp-tools.json)). Separate copy-paste prompts for MCP/CLI/REST onboarding ([agent-prompts.json](https://carrier.llc/docs/agent-prompts.json)). README “5 prompts” likely means server prompts only — document both sets. |
| **CLI ↔ MCP parity** | Humans and agents share muscle memory | HIGH | **164** CLI commands documented with `--json`, `--confirm`, `--commit` dry-run gates ([cli.md](https://carrier.llc/docs/cli.md)). Strong differentiator vs MCP servers that are thin search wrappers. |
| **Intelligence / analytics tools** | Operational insight without separate BI export | MEDIUM | Product page cites **8** intelligence tools; catalog keyword hits for `intelligence` / `ai_` / `radar`. |
| **Storefront / white-label operator UI tools** | MVNO operators run branded shops, not only raw OCS | HIGH | ~21 `ui_*` tools + storefront order APIs — agent can configure commerce surface, not only connectivity core. |
| **Hosted MCP without shared long-lived OCS secrets** | Enterprise security story for cloud agents | HIGH | Product page emphasizes per-user encrypted credentials on hosted endpoint vs pasting OCS tokens into local env. |
| **Machine-readable public catalogs** | Registry, docs agents, and CI can consume same manifest | LOW | `mcp-tools.json`, `mcp-tools.md`, `llms-full.txt` linked from [llms.txt](https://carrier.llc/llms.txt). |
| **Agent skills distribution** | One-command install into Cursor / Claude Code | LOW | `npx skills add` flow on developers page. |
| **Geographic / network coverage context in tools** | Connectivity is inherently network-specific | MEDIUM | Marketing cites 134 networks / 52 countries on MCP product page; steering list / sponsor list reads support operator network planning. |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| **Expose all 161 tools on first agent run** | “Show me everything” | Overwhelms models; increases accidental write/admin calls | Default to intent/skill path + read-only exploration; escalate to write after explicit operator intent |
| **Single mega-tool (“manage_carrier”)** | Fewer tokens in tool list | Hides risk, breaks discoverability, weak schemas | Named tools per API operation (current design) |
| **Auto-execute write/admin without human or `--confirm` parity** | Speed | Real money, live SIM state, irreversible package wipes | Mirror CLI `--confirm` / dry-run semantics in MCP layer; agent docs already say “ask before write/admin” |
| **Paste OCS master token into agent sessions** | Quick setup | Blast radius = entire operator | `CARRIER_API_KEY` / OAuth hosted MCP; inventory tools via scoped `CARRIER_API_TOKEN` only ([agents docs](https://www.carrier.llc/docs/agents/)) |
| **Retry issuance with new idempotency key after unknown outcome** | “Just try again” | Duplicate SIMs / billing incidents | Stop; manual reconciliation per agent playbook |
| **Treat tool counts as marketing constants** | Simple positioning | Docs already drift (134 vs 145 vs 161 tools cited across pages) | Publish catalog version + `tool_count` field; CI gate on drift |
| **Consumer checkout UX inside MCP** | “Let my agent buy travel eSIM” | End-customer flows need storefront identity, payments UI, fraud controls | Storefront HTTP APIs + separate lightweight intent MCP |
| **MCP as replacement for webhooks push** | Agents want “tell me when” | Polling 161 tools is fragile | Configure webhooks via tools; agent subscribes downstream |
| **Implicit MCP `readOnlyHint` / `destructiveHint` without server enforcement** | Client auto-approval | MCP annotations are **untrusted hints** per spec | Scope field + description warnings + server-side permission checks |
| **Silent API breaking changes between npm releases** | Fast iteration | Breaks pinned `npx` and Homebrew consumers | Semver, changelog, catalog diff, OpenAPI version alignment |
| **Building core connectivity / storefront product in this repo** | Scope creep | Violates PROJECT out-of-scope | Keep repo as interface layer only |

## Feature Dependencies

```
Credential gating (env / OAuth)
    └──requires──> tools/list exposes only entitled scopes

Read tools (catalog, subscriber GET, order GET)
    └──requires──> Valid API key or token

Write tools (modify_*, assign_*, create_*)
    └──requires──> Write-scoped credentials
    └──requires──> Read tools for preflight (plan id, ICCID, account id)

Admin tools (template modify, account balance, clean_all_packages)
    └──requires──> Admin tier + CARRIER_ADMIN_ENABLED (product docs)
    └──requires──> Explicit operator confirmation workflow

Simulation path (test_global_1gb)
    └──requires──> Connectivity intent/create order tools
    └──enhances──> Safe onboarding before write tier

Idempotent issuance
    └──requires──> Stable client-generated idempotency key
    └──enhances──> Safe write tools under retries

CLI parity (--confirm / --commit)
    └──enhances──> MCP write safety semantics

Release (npm @carrierllc/mcp)
    └──requires──> MCP catalog == implemented tools
    └──requires──> Homebrew formula + embedded CLI version lock

Webhook-driven automation
    └──requires──> Webhook config write tools
    └──conflicts──> Polling-only agent design at scale
```

### Dependency Notes

- **Write tools require read preflight:** Nearly all mutations need identifiers obtained via list/get tools (ICCID, reseller id, template id). Roadmap should not ship write surfaces before corresponding reads are trustworthy.
- **Simulation enhances safe writes:** `test_*` plans depend on intent/order pipeline but must not trigger live provisioning paths; verify server-side enforcement, not only plan name convention.
- **Admin conflicts with “safe defaults” for general agents:** Admin tier should remain opt-in so default integrations cannot call `clean_all_packages`-class tools.
- **Catalog parity blocks release:** npm `0.9.3` ships zero-length readme on registry — operators rely on carrier.llc docs; release process should treat **published JSON catalog** as part of the distribution contract.

## MVP Definition

For **this repository** at v1.2 “Growth + Operator Acquisition”, MVP means a trustworthy agent control surface, not a minimal subset of telecom features.

### Launch With (v1)

- [ ] **161-tool surface matches live catalog and OpenAPI** — prevents agent drift; verify counts programmatically each release.
- [ ] **Scope (`read`/`write`/`admin`) accurate on every tool** — core safety UX; mismatches are severity-1 bugs.
- [ ] **Simulation path for `test_global_1gb` documented and functional** — PROJECT core value; includes order/status reads.
- [ ] **Idempotency semantics documented for issuance and intents** — extend beyond single-tool mention; align with REST headers.
- [ ] **stdio + hosted install paths stay compatible** — `npx`, registry id, OAuth hosted URL unchanged without migration notes.
- [ ] **npm + Homebrew + CLI distribution contracts** — PROJECT constraint; version bumps propagate to tap.
- [ ] **Destructive tools carry description-level warnings** — already present for worst cases; enforce pattern in codegen/review.

### Add After Validation (v1.x)

- [ ] **MCP `ToolAnnotations` (`readOnlyHint`, `destructiveHint`)** — spec-supported client UX; today **0/161** tools in public JSON include annotations (gap).
- [ ] **`tools/list_changed` notifications** — if tools can change per deployment without restart.
- [ ] **Structured `outputSchema` on high-traffic tools** — better agent parsing than prose-only descriptions.
- [ ] **Catalog changelog in package** — consumers detect added/removed/renamed tools.
- [ ] **Unify prompt story** — reconcile 4 onboarding prompts vs 5 workflow prompts vs README wording.

### Future Consideration (v2+)

- [ ] **MCP Resources for stable URIs** (e.g. `carrier://subscriber/{iccid}`) — spec supports `resources/list`; not evident in current catalog-first design.
- [ ] **Role-based tool subsets beyond three scopes** — e.g. billing-only, network-only agent profiles.
- [ ] **End-customer conversational commerce** — defer to storefront product; anti-feature for this repo.
- [ ] **Multi-tenant agent delegation** — sub-api-keys with fine-grained ACLs mirroring reseller hierarchy.

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Catalog/API parity CI gate | HIGH | MEDIUM | P1 |
| Accurate read/write/admin scope | HIGH | LOW (if codegen) | P1 |
| Simulation (`test_*`) path | HIGH | MEDIUM | P1 |
| Idempotency docs + tool params surfaced | HIGH | MEDIUM | P1 |
| Release: npm/Homebrew/CLI lockstep | HIGH | MEDIUM | P1 |
| Confirm/dry-run parity with CLI | HIGH | HIGH | P1 |
| MCP tool annotations | MEDIUM | MEDIUM | P2 |
| Workflow prompts maintenance | MEDIUM | LOW | P2 |
| Intelligence tool expansion | MEDIUM | HIGH | P2 |
| MCP resources layer | LOW | HIGH | P3 |
| Fine-grained RBAC profiles | MEDIUM | HIGH | P3 |

**Priority key:** P1 = must hold for production operator agents; P2 = sharpens UX/competition; P3 = after fit.

## Competitor Feature Analysis

| Feature | Stripe MCP (payments analogue) | Typical connectivity REST API | Carrier MCP approach |
|---------|-------------------------------|------------------------------|----------------------|
| Read/write split | Separate `stripe_api_read` vs `stripe_api_write` tools ([Stripe MCP docs](https://docs.stripe.com/mcp)) | Often one REST client with all verbs | Per-operation tools + `scope` field (finer granularity, higher count) |
| Tool approval | Documented client-side approval | N/A (human writes code) | Description `confirm` hints + operator agent discipline; should add MCP annotations |
| Onboarding | API keys + test mode | Sandbox SIMs vary by vendor | Named simulation plans + dedicated intent MCP |
| Discoverability | Small tool set | OpenAPI only | OpenAPI **plus** `mcp-tools.json` + CLI mirror |
| Irreversible ops | Rare; refunds constrained | Package wipes, SIM status changes | Explicit DANGEROUS descriptions on admin tools |
| Hosted MCP | Stripe-hosted endpoint | Uncommon in telecom | `mcp.carrier.llc` with OAuth |

## Verification Notes & Uncertainty

| Claim | Status | Source |
|-------|--------|--------|
| 161 tools; 80/61/20 scopes | **Verified** (2026-12-04) | [mcp-tools.json](https://carrier.llc/docs/mcp-tools.json) |
| 5 MCP server prompts | **Verified** | same JSON `prompts` array |
| 4 copy-paste onboarding prompts | **Verified** | [agent-prompts.json](https://carrier.llc/docs/agent-prompts.json) |
| `CARRIER_ADMIN_ENABLED` gates admin | **Documented on product page**; not in seed README | [products/carrier-mcp](https://carrier.llc/products/carrier-mcp/) — confirm in implementation |
| MCP tool annotations present | **Not in public catalog** (0 tools) | mcp-tools.json analysis |
| Tool count in marketing pages | **Inconsistent** (134/145/161) | agents vs mcp-server pages — prefer JSON |
| Intelligence = 8 tools | **Marketing only** | Not separately tagged in JSON scopes — needs implementation audit |

## Sources

- Seed repo: `/tmp/gsd-seed-work/carrier-mcp/README.md`, `.planning/PROJECT.md`
- Carrier MCP catalog: https://carrier.llc/docs/mcp-tools.json
- Carrier agent guidance: https://www.carrier.llc/docs/agents/
- Carrier developers / simulation: https://carrier.llc/developers/
- Carrier REST surface: https://carrier.llc/docs/api.md , https://api.carrier.llc/openapi.json
- Carrier MCP product & hosting: https://carrier.llc/products/carrier-mcp/ , https://carrier.llc/mcp-server/
- Carrier CLI command registry: https://carrier.llc/docs/cli.md
- Carrier LLM index: https://carrier.llc/llms.txt
- MCP tools specification: https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2025-06-18/server/tools.mdx
- MCP prompts specification: https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2025-06-18/server/prompts.mdx
- MCP tool annotations (hints): https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/
- npm package metadata: https://registry.npmjs.org/@carrierllc/mcp
- Stripe MCP read/write pattern (analogue): https://docs.stripe.com/mcp

---
*Feature research for: Carrier MCP (programmable eSIM / connectivity agent interface)*
*Researched: 2026-12-04*
