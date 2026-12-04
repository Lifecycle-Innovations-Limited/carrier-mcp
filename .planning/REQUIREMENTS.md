# Requirements: Carrier MCP

**Defined:** 2026-12-04  
**Core Value:** Agents can operate Carrier's connectivity platform through a complete, predictable, and safe MCP surface.

## v1 Requirements

Requirements for the initial planning milestone. Each is a hypothesis until verified against the authoritative implementation and shipped.

### Source Mapping

- [ ] **MAP-01**: A maintainer can identify the authoritative server source, published artifact, tool definitions, API contract, transports, credential gates, tests, and release workflows before implementation work is planned.

### Tool Surface and Access

- [ ] **SURF-01**: A maintainer can compare the registered MCP tools and prompts with the authoritative API/tool catalog and see intentional additions, removals, and scope changes.
- [ ] **AUTH-01**: Each tool declares its required credential and read, write, or admin scope, and `tools/list` exposes only tools enabled by the available credentials.
- [ ] **AUTH-02**: The server enforces credential and scope authorization when a tool is called, independent of client confirmation or MCP annotations.

### Safe Operations

- [ ] **SAFE-01**: Write and admin operations use stable idempotency where the Carrier API supports it and provide a safe reconciliation path when the outcome is unknown.
- [ ] **ORDR-01**: Agents can inspect and poll asynchronous order or issuance status and receive safe next steps for pending and partial outcomes without silently creating a duplicate operation.
- [ ] **SIM-01**: First-run guidance leads agents through the documented `test_global_1gb` test-eSIM flow and lets them verify its order status, with the test path and any live API effects clearly identified.

### Protocol and Distribution

- [ ] **MCP-01**: The stdio server preserves MCP JSON-RPC framing, keeps protocol output on stdout, and sends diagnostics to stderr.
- [ ] **MCP-02**: Local stdio and hosted Streamable HTTP transports preserve the same tool contracts and satisfy their documented session and authentication behavior.
- [ ] **REL-01**: Release checks detect mismatches between the authoritative package version and `server.json` registry package metadata before publication.
- [ ] **REL-02**: An npm release preserves the documented `carrier-mcp` install command and verifies compatibility with the Homebrew tap and Carrier CLI release contracts.
- [ ] **DOC-01**: Installation, credential requirements, tool and prompt counts, and registry/Smithery metadata agree with their authoritative sources or are generated from them.

## v2 Requirements

Deferred until source mapping, user need, and the existing contracts justify the work.

### Future Compatibility

- **FUT-01**: The project can migrate to the MCP TypeScript SDK v2 after a documented compatibility need and a regression plan are established.
- **FUT-02**: The MCP surface can add new resource types, tool families, or finer-grained roles when supported by validated product demand.

## Out of Scope

| Feature | Reason |
|---------|--------|
| Rebuilding Carrier's core connectivity platform or consumer storefront | This repository provides the agent-facing MCP interface to the platform. |
| Replacing the published SDK major version as a prerequisite | The published package uses SDK v1; first map the implementation and establish a concrete compatibility need. |
| Adding new tool families before validating the source catalog and product demand | The immediate goal is a correct, safe, maintainable surface, not a larger surface. |

## Traceability

Which phases cover each requirement. Populated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| MAP-01 | Pending | Pending |
| SURF-01 | Pending | Pending |
| AUTH-01 | Pending | Pending |
| AUTH-02 | Pending | Pending |
| SAFE-01 | Pending | Pending |
| ORDR-01 | Pending | Pending |
| SIM-01 | Pending | Pending |
| MCP-01 | Pending | Pending |
| MCP-02 | Pending | Pending |
| REL-01 | Pending | Pending |
| REL-02 | Pending | Pending |
| DOC-01 | Pending | Pending |

**Coverage:**
- v1 requirements: 12 total
- Mapped to phases: 0
- Unmapped: 12 ⚠️

---
*Requirements defined: 2026-12-04*  
*Last updated: 2026-12-04 after project initialization*
