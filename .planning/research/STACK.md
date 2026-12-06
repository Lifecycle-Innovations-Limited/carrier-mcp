# Stack Research

**Domain:** Production TypeScript/Node MCP server (`@carrierllc/mcp`) — maintenance, compatibility, and release
**Researched:** 2026-12-04
**Confidence:** MEDIUM (official MCP/npm guidance: HIGH; Carrier implementation in this checkout: unverified — source not present)

## Checkout vs published package

| Source | What it proves |
|--------|----------------|
| **This git tree** (`gsd/planning-seed-20261204`) | README, `server.json`, `smithery.yaml`, CI that validates those files only. **No `package.json`, no `src/`, no test tree at HEAD.** |
| **npm registry** (`@carrierllc/mcp`, queried 2026-12-04) | Published artifact metadata: dependencies, engines, bins, scripts. Treat as ground truth for *what ships* until the full repo is checked out. |
| **Drift** | `server.json` in this tree lists **0.13.89**; npm **latest** is **0.13.99** — align `server.json` / `packages[].version` on the next release. |

**Verify in the real implementation repo before changing dependencies:** lockfile, `tsconfig`, transport code (stdio + `https://mcp.carrier.llc/mcp`), OAuth/hosted paths, and Homebrew/Carrier CLI release hooks (not visible here).

---

## Recommended stack (ongoing — do not greenfield-replace)

### Core technologies

| Technology | Version (verified 2026-12-04) | Purpose | Why (official / npm) |
|------------|-----------------------------|---------|----------------------|
| **Node.js** | `>=22` (package `engines`; npm `@carrierllc/mcp`) | Runtime for stdio + build | Matches published Carrier constraint; MCP TS SDK v2 requires `>=20`, v1 SDK `>=18` — Carrier already above both. |
| **`@modelcontextprotocol/sdk`** | **`1.32.2`** latest; published Carrier uses `^1.32.2` | MCP server/client wiring (v1 unified package) | Tier 1 official TypeScript SDK; **published Carrier depends on v1**, not v2 split. Stay on v1 for compatibility work until a deliberate migration phase. [SDKs hub](https://modelcontextprotocol.io/docs/2026-07-28/sdk) |
| **MCP protocol revision** | **Current spec: `2026-07-28`** | Wire compatibility with hosts | Date-based versions; incompatible changes bump the date. Negotiation is per-request via `_meta` / HTTP header; optional `server/discover`. [Versioning](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning) |
| **Zod** | Published Carrier: `^4.6.6`; SDK v1 peer: `^3.25 \|\| ^4.0` | Tool/prompt input schemas | Aligns with v2 SDK direction (Standard Schema + Zod 4); keep compatible with `@modelcontextprotocol/sdk` peer range when bumping. |
| **Transports** | **stdio** (npm/npx local); **streamable HTTP** (hosted remote) | Client connectivity | Declared in `server.json`: stdio package + `remotes[].type: streamable-http`. [Streamable HTTP spec](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) |

### Supporting libraries (from published `@carrierllc/mcp` — confirm in repo)

| Library | Version (npm) | Purpose | When to touch |
|---------|---------------|---------|----------------|
| `commander` | `^15.0.0` | CLI (`carrier-mcp`, `carrier`, `mcp` bins) | CLI contract / Homebrew entrypoint changes |
| `@modelcontextprotocol/ext-apps` | `^1.7.5` | MCP Apps extension | Only if UI-app tools are in scope |
| `@clerk/backend` | `^3.18.1` | Hosted auth (inferred) | Remote HTTP / OAuth paths — **not verifiable in seed checkout** |
| `@sentry/cloudflare` | `^10.65.0` | Hosted telemetry (inferred) | Production HTTP deployment only |
| `aws4fetch`, `@noble/hashes`, etc. | per npm | API/signing helpers | Carrier API integration — verify in `src/` |

### Development & release tooling (published scripts — verify locally)

| Tool | Purpose | Notes |
|------|---------|-------|
| **pnpm** | Install/build (inferred from scripts) | Scripts use `pnpm run`, not `npm run` |
| **tsup** | Bundle (`build`, `build:test`) | `prepublishOnly`: build before npm publish |
| **`tsc --noEmit`** | Type-check | `type-check` script |
| **ESLint** | `lint` on `src` | |
| **Node.js test runner** | `node --test` (+ concurrency 1) | Primary automated tests after build |
| **`@modelcontextprotocol/inspector`** | **2.17.0** (npm latest, 2026-12-04) | Interactive + **CLI** protocol smoke tests | Official first-line debugger. [Inspector CLI](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/cli) |
| **`mcp-publisher`** | Registry publish | Pin release binary; OIDC recommended. [GitHub Actions guide](https://modelcontextprotocol.io/registry/github-actions) |

---

## Packaging & registry contracts

### npm (`@carrierllc/mcp`)

- **Public registry only** for MCP Registry verification. [Package types — npm](https://modelcontextprotocol.io/registry/package-types)
- **`mcpName` in `package.json` MUST match `server.json` `name`:** `llc.carrier/mcp` (verified on npm; matches this tree’s `server.json`).
- **Bins to preserve:** `carrier-mcp` (documented install path), `carrier`, `mcp` — breaking renames break `npx -y -p @carrierllc/mcp carrier-mcp`, Smithery, and README.
- **Install contract (README / Smithery):** `npx -y -p @carrierllc/mcp carrier-mcp` with env `CARRIER_API_KEY` / `CARRIER_API_TOKEN` / `CARRIER_OCS_API_TOKEN`.

### `server.json` (MCP Registry manifest)

- **Schema:** `https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json` (present in this checkout).
- **Version rules:** unique per publication; semver recommended; **align top-level `version` with `packages[].version` for npm** (and bump together on release). [Registry versioning](https://modelcontextprotocol.io/registry/versioning)
- **stdio metadata:** `packages[].transport.type: "stdio"` for the npm package; **hosted** endpoint under `remotes` with `streamable-http`.

### CI in this seed vs production expectations

| This checkout’s `.github/workflows/ci.yml` | Production recommendation |
|---------------------------------------------|---------------------------|
| Validates `server.json` + `smithery.yaml` only | Keep these checks **plus** `npm ci`, `pnpm test`, `type-check`, build, and MCP Inspector CLI gates (see Testing) |
| No SDK/protocol tests | Add protocol smoke tests on tag/main |

Official release order on tag `v*`: test → build → **npm publish** → **`mcp-publisher publish`** (with verified `mcp-publisher` artifact). [Automate publishing](https://modelcontextprotocol.io/registry/github-actions)

---

## Protocol & SDK compatibility governance

### What to optimize for (production server)

1. **Patch/minor bumps of `@modelcontextprotocol/sdk` within `^1.32.x`** after reading [typescript-sdk releases](https://github.com/modelcontextprotocol/typescript-sdk) and running full `node --test` + Inspector CLI.
2. **Dual-era or modern server behavior** for maximum client reach: spec recommends dual-era servers that answer `server/discover` / modern `_meta` **and** legacy `initialize` where needed. **Whether Carrier already implements dual-era is unknown in this checkout** — confirm in transport setup before assuming. [Compatibility matrix](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning#backward-compatibility-with-initialization-based-versions)
3. **Advertise supported protocol versions** in discover/errors so modern clients can retry; hosted HTTP must honor `MCP-Protocol-Version` where applicable.
4. **Spec release cadence:** MCP spec ~every 6 months (March/September); SDK betas ~1.5 months before spec publish. Plan compatibility work each cycle, not ad-hoc major bumps. [Release cycle](https://modelcontextprotocol.io/community/release-cycle)

### TypeScript SDK v2 (`@modelcontextprotocol/server` / `client` **2.4.0**)

- **Official stable line for new servers**; docs/tutorials use `McpServer` + `registerTool` from `@modelcontextprotocol/server`. [Build server](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server)
- **v1 `@modelcontextprotocol/sdk`:** maintenance on `v1.x` (README: bug/security fixes for ≥6 months after v2 release **2026-07-27**).
- **Recommendation for Carrier milestone:** **remain on v1 SDK** until a dedicated migration phase; published npm already uses v1. Schedule v2 against [upgrade-to-v2](https://ts.sdk.modelcontextprotocol.io/v2/migration/upgrade-to-v2) — package split, `registerTool` API, Zod v4 import paths, optional `@modelcontextprotocol/node` / `express` for HTTP.

---

## Testing & debugging (official + Carrier npm scripts)

### Layered strategy

| Layer | Practice | Authority |
|-------|----------|-----------|
| **Unit/integration** | `pnpm run build && pnpm run build:test && node --test …` (as on npm) | Published `@carrierllc/mcp` scripts |
| **Protocol smoke (local stdio)** | `npx @modelcontextprotocol/inspector --cli node dist/index.js --method initialize` then `tools/list`, `prompts/list` | [Debugging](https://modelcontextprotocol.io/docs/2026-07-28/tools/debugging), [Inspector CLI](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/cli) |
| **Schema portability gate** | `… --method tools/list --strict` (exit `6` on unportable tool schemas) | Inspector CLI CI gates |
| **Hosted HTTP** | `… --server-url https://mcp.carrier.llc/mcp --transport http --stored-auth-only --method tools/list` | Remote testing; CI needs stored OAuth tokens, not interactive browser |
| **Manual** | MCP Inspector UI; client logs (Claude/Cursor) | Debugging guide |

### Logging rules (stdio)

- **Never log to stdout** on stdio transport (corrupts JSON-RPC). Use **stderr** or structured logging. [Debugging — server-side logging](https://modelcontextprotocol.io/docs/2026-07-28/tools/debugging)
- On streamable HTTP, prefer **OpenTelemetry** / server-side aggregation; `notifications/message` logging is **deprecated** as of `2026-07-28`.

### Example CI snippet (stdio, credentialed)

```bash
set -euo pipefail
npx @modelcontextprotocol/inspector --cli \
  npx -y -p @carrierllc/mcp carrier-mcp \
  --method tools/list --strict --format json \
  -e CARRIER_API_KEY="${CARRIER_API_KEY:?}"
```

Adjust spawn form to match built artifact in the full repo (`node dist/index.js` is faster in CI than `npx`).

---

## Installation (reference — full repo)

```bash
# In the implementation repository (not this planning seed):
pnpm install
pnpm run build
pnpm test
```

Dependency pin example for **compatibility maintenance** (illustrative — match lockfile in real repo):

```bash
pnpm add @modelcontextprotocol/sdk@^1.32.2
# After validation only:
# pnpm add @modelcontextprotocol/server@^2.4.0  # v2 migration phase only
```

---

## Alternatives considered

| Recommended | Alternative | When alternative makes sense |
|-------------|-------------|------------------------------|
| Stay on `@modelcontextprotocol/sdk` v1 | Migrate to `@modelcontextprotocol/server` v2 | New major feature needing 2026-07-28-only APIs, or v1 maintenance ends; requires full regression + Inspector matrix |
| `node --test` + Inspector CLI | Only manual Inspector UI | UI-only misses CI regression on tool schemas and protocol version |
| Align `server.json` version with npm | Registry-only prerelease (`1.2.3-1`) | Metadata-only registry updates without new npm tarball |
| semver for releases | Date versions in registry | Allowed by registry but semver sorting/latest semantics are safer for `@carrierllc/mcp` |

---

## What NOT to use

| Avoid | Why | Use instead |
|-------|-----|-------------|
| Replacing stack from this seed alone | No implementation in checkout; would break npm/Homebrew/CLI contracts | Incremental bumps verified against full repo + tests |
| Unpinned `mcp-publisher` (`releases/latest`) | Supply-chain risk | Pin `MCP_PUBLISHER_VERSION` + Sigstore verify per [registry GH Actions doc](https://modelcontextprotocol.io/registry/github-actions) |
| Version ranges in `server.json` (`^1.0.0`) | **Prohibited** by registry | Exact semver per publication |
| stdout logging in stdio server | Breaks protocol | stderr / OTel |
| Assuming README tool counts (161) invariant | PRODUCT.md says verify against implementation | Automated `tools/list` count in CI optional guardrail |

---

## Stack patterns by deployment surface

**If shipping npm stdio only (local clients):**
- Keep `carrier-mcp` bin, `engines.node >=22`, and Smithery `commandFunction` passing `config.apiKey` → `CARRIER_API_KEY`.
- Test with Inspector stdio CLI after every SDK bump.

**If shipping hosted streamable HTTP (`mcp.carrier.llc`):**
- Follow [connect remote servers](https://modelcontextprotocol.io/docs/2026-07-28/develop/connect-remote-servers) and streamable HTTP validation rules.
- CI auth: `--stored-auth-only`; document token refresh for pipelines.
- Remote API version alignment: registry recommends aligning `server.json` version with API version when applicable.

**If Homebrew / Carrier CLI distribution (out of seed scope):**
- Treat npm version as source of truth; verify formula points at same semver as `server.json` / npm **before** tagging.

---

## Version compatibility

| Package | Compatible with | Notes |
|---------|-----------------|-------|
| `@modelcontextprotocol/sdk@1.32.2` | `zod@^3.25 \|\| ^4.0` (peer) | Carrier uses Zod 4.x — OK |
| `@modelcontextprotocol/sdk@1.32.x` | Protocol revisions supported by that SDK release | Check SDK release notes per bump; run Inspector with target clients |
| `@modelcontextprotocol/server@2.4.0` | Node `>=20` | Migration target only; not current published Carrier dep |
| `server.json` schema `2025-12-11` | `mcp-publisher` compatible release | Bump schema URL when registry documents newer schema |
| MCP spec `2026-07-28` | Clients sending `_meta.protocolVersion` | Dual-era recommended for mixed legacy/modern hosts |

---

## Pre-change checklist (dependencies & releases)

1. Full repo checkout with lockfile.
2. `pnpm test` + `type-check` + `check:pack` (if still present).
3. Inspector: `initialize`, `tools/list --strict`, critical `tools/call` (e.g. test eSIM path).
4. Bump **`package.json` version**, **`server.json` version**, and **`packages[].version`** together.
5. Confirm `mcpName` ↔ `server.json` name unchanged unless registry migration planned.
6. npm publish → registry publish → downstream Homebrew/CLI per existing org runbooks.

---

## Sources

| Source | Verified | Confidence |
|--------|----------|------------|
| [MCP SDKs](https://modelcontextprotocol.io/docs/2026-07-28/sdk) | 2026-12-04 | HIGH |
| [MCP versioning (learn)](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning) | 2026-12-04 | HIGH |
| [Spec versioning & compatibility](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) | 2026-12-04 | HIGH |
| [Debugging](https://modelcontextprotocol.io/docs/2026-07-28/tools/debugging) | 2026-12-04 | HIGH |
| [Inspector CLI](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/cli) | 2026-12-04 | HIGH |
| [Registry package types (npm / mcpName)](https://modelcontextprotocol.io/registry/package-types) | 2026-12-04 | HIGH |
| [Registry versioning](https://modelcontextprotocol.io/registry/versioning) | 2026-12-04 | HIGH |
| [Registry GitHub Actions](https://modelcontextprotocol.io/registry/github-actions) | 2026-12-04 | HIGH |
| [Release cycle](https://modelcontextprotocol.io/community/release-cycle) | 2026-12-04 | HIGH |
| [typescript-sdk README (v1/v2 split)](https://github.com/modelcontextprotocol/typescript-sdk/blob/main/README.md) | 2026-12-04 | HIGH |
| [v2 migration guide](https://ts.sdk.modelcontextprotocol.io/v2/migration/upgrade-to-v2) | Linked from SDK README | MEDIUM (not fully fetched) |
| `npm view` for `@carrierllc/mcp`, `@modelcontextprotocol/sdk`, `@modelcontextprotocol/server`, `@modelcontextprotocol/inspector` | 2026-12-04 | HIGH for registry metadata |
| This repo `server.json`, `smithery.yaml`, `ci.yml`, `README.md` | 2026-12-04 | HIGH for seed; **LOW** for runtime implementation |

---
*Stack research for: Carrier MCP — MCP SDK, protocol, packaging, testing, and release compatibility*
*Researched: 2026-12-04*
