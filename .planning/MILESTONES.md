# Milestones — Carrier MCP

| Milestone | Scope | Status (2026-12-06) | Evidence |
|---|---|---|---|
| v1.2 Growth + Operator Acquisition | Reliable v1 agent-facing MCP surface for Carrier connectivity: source mapping, tool surface & credential access, safe order lifecycle, stdio/Streamable HTTP parity, and metadata/release contracts (Phases 1–5) | Executing (Phase 1: Production Source Mapping; 0/5 phases complete = 0%, 0/0 plans defined) | `.planning/ROADMAP.md`, `.planning/STATE.md`, PR #5 (seed on `main`), `@carrierllc/mcp` published on npm & mirrored to Homebrew `0.13.102` (`CAR-642`), Linear `CAR-640` |

## Active Milestone: v1.2 — Growth + Operator Acquisition

- **Goal:** Agents can operate Carrier's programmable connectivity platform through a complete, predictable, and safe MCP surface across local stdio (`npx -y -p @carrierllc/mcp carrier-mcp`) and hosted Streamable HTTP, with a free `test_global_1gb` simulation on-ramp.
- **Current phase:** Phase 1 — Production Source Mapping (executing; 0 plans defined; 0/5 phases complete = 0%).
- **Delivery receipts on `main`:**
  - `26dd8b8` (PR #1): CI workflow validating `server.json` and `smithery.yaml`.
  - `033111c` (PR #2, `CAR-530`): SHA-pinned GitHub Actions workflow defaults.
  - `7d5f907` (PR #3): Smithery config passes `CARRIER_API_KEY` and corrects documented tool counts.
  - Upstream npm/Homebrew baseline: `@carrierllc/mcp@0.13.102` current in `homebrew-carrier` (`dccc60a2`, `carrier.llc` release-freshness run `47570723138`).
- **Archive note:** Completed milestone summaries move here when v1.2 closes.
