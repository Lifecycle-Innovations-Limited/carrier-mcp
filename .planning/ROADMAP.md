# Roadmap: Carrier MCP

## Active Milestone: v1.2 — Growth + Operator Acquisition

Phase 1 is executing with zero defined plans; progress remains unmeasured.

**Mode:** MVP  
**Granularity:** Standard

## Overview

Deliver a reliable v1 agent surface for operating Carrier connectivity through five dependency-ordered phases. Phase 1 is a blocking source map: no implementation plan should name modules or propose code changes until the authoritative repository, shipped artifact, API contracts, credentials, transports, tests, and release paths are verified. Later phases close confirmed gaps while preserving existing contracts; this roadmap does not assume a new source layout, rewrite, or SDK major migration.

## Milestones

- 🚧 **v1.2 Growth + Operator Acquisition** — v1 MVP, Phases 1–5.

**Validation rule:** Treat catalog counts, credential-to-tool mapping, idempotency support, asynchronous status semantics, test-eSIM effects, transport/session/auth behavior, package version authority, and downstream release automation as findings to verify against authoritative sources. Implement only gaps confirmed by that evidence. Research reports version disagreements; no reported version is treated as authoritative yet.

## Phases

- [ ] **Phase 1: Production Source Mapping** - Identify the authoritative implementation and map its API, security, transport, test, and release contracts.
- [ ] **Phase 2: Tool Surface & Credential Access** - Align the agent-visible catalog with the API and enforce credential scopes.
- [ ] **Phase 3: Safe Order Lifecycle** - Make live writes recoverable and guide agents through the verified test-eSIM order flow.
- [ ] **Phase 4: MCP Transport Compatibility** - Preserve the same tool behavior over local stdio and hosted Streamable HTTP.
- [ ] **Phase 5: Metadata & Release Contracts** - Keep registry metadata, installation, npm, Homebrew, and Carrier CLI releases consistent.

## Phase Details

### Phase 1: Production Source Mapping
**Goal**: Maintainers know which production source and artifact are authoritative and can plan against verified API, credential, transport, test, and release contracts.
**Depends on**: Nothing (first phase)
**Requirements**: MAP-01
**Success Criteria** (what must be TRUE):
  1. A maintainer can identify the authoritative server repository and published artifact, and can distinguish both from this planning/registry seed.
  2. A maintainer can trace the existing tool definitions to their API/catalog sources and inspect the current tool and prompt inventory without treating documented counts as implementation facts.
  3. A maintainer can find the credential gates, stdio and hosted transport paths, existing tests, and npm, Homebrew, and Carrier CLI release workflows in their authoritative sources.
  4. A maintainer can resolve which source controls the published package version before acting on conflicting version reports.
**Plans**: TBD

### Phase 2: Tool Surface & Credential Access
**Goal**: Agents see the tools their credentials permit, with tool scopes aligned to Carrier's authoritative API and catalog.
**Depends on**: Phase 1
**Requirements**: SURF-01, AUTH-01, AUTH-02
**Success Criteria** (what must be TRUE):
  1. A maintainer can compare registered tools and prompts with the authoritative API/tool catalog and identify intentional additions, removals, and scope changes.
  2. For each credential profile, `tools/list` exposes only enabled tools, and each tool declares its required credential and read, write, or admin scope.
  3. A call lacking the required credential or scope is rejected by the server, regardless of client confirmation or MCP annotations.
**Plans**: TBD

### Phase 3: Safe Order Lifecycle
**Goal**: Agents can make and recover from connectivity orders safely, including the documented test-eSIM first run.
**Depends on**: Phase 2
**Requirements**: SAFE-01, ORDR-01, SIM-01
**Success Criteria** (what must be TRUE):
  1. Repeating a supported write with the same idempotency identity does not create a second operation, and an unknown outcome gives the agent a safe reconciliation path.
  2. Agents can inspect and poll asynchronous order or issuance status; pending and partial outcomes explain safe next steps without prompting a duplicate operation.
  3. An agent can follow the `test_global_1gb` first-run flow and inspect its order status, with the path and any live API effects clearly identified.
**Plans**: TBD

### Phase 4: MCP Transport Compatibility
**Goal**: MCP clients receive reliable protocol behavior through both documented transports.
**Depends on**: Phase 3
**Requirements**: MCP-01, MCP-02
**Success Criteria** (what must be TRUE):
  1. A stdio client completes MCP JSON-RPC exchanges with protocol output on stdout and diagnostics on stderr.
  2. Local stdio and hosted Streamable HTTP clients receive the same tool contracts and follow their documented authentication and session behavior.
**Plans**: TBD

### Phase 5: Metadata & Release Contracts
**Goal**: Maintainers can publish and install compatible releases with registry metadata that matches authoritative sources.
**Depends on**: Phase 4
**Requirements**: REL-01, REL-02, DOC-01
**Success Criteria** (what must be TRUE):
  1. A release check detects a mismatch between the authoritative package version and the version declared in `server.json` before publication.
  2. The documented `carrier-mcp` npm install command works, and the release is compatible with the Homebrew tap and Carrier CLI distribution contracts.
  3. Installation guidance, credential requirements, tool and prompt counts, and registry/Smithery metadata match their authoritative sources or are generated from them.
**Plans**: TBD

## Progress

**Execution Order:** Phases run in sequence because each later phase depends on contracts established by earlier evidence and work.

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Production Source Mapping | 0 defined | Executing, progress unmeasured | - |
| 2. Tool Surface & Credential Access | 0/TBD | Not started | - |
| 3. Safe Order Lifecycle | 0/TBD | Not started | - |
| 4. MCP Transport Compatibility | 0/TBD | Not started | - |
| 5. Metadata & Release Contracts | 0/TBD | Not started | - |
