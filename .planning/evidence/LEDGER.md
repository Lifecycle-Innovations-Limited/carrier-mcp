# Demand Evidence — Carrier MCP

One section per milestone. Evidence entries are append-only; verdicts update in place with a date. Facts only — every entry names its source. Maintained under `ops-pmf`.

## v1.2 — Growth + Operator Acquisition

- Payer: AI agent builders and operator teams activating paid Carrier connectivity tiers / prepaid wallets after trying the free `test_global_1gb` simulation on-ramp (billing occurs on the Carrier platform via Clerk Billing / Stripe MoR, not in this registry/planning repo)
- First euro: UNVERIFIED in this repo — MCP registry and planning repository only; no counted paid operator conversion or Stripe revenue receipts are stored in this repository
- Evidence tier: E0
- Verdict: EVIDENCE-PENDING (gate run: 2026-12-06)

### Evidence (counted facts only, each with a source)

| Date | Type | Tier | Fact | Source |
| ---- | ---- | ---- | ---- | ------ |
| 2026-12-04 | planning baseline | E0 | Repository hosts `server.json` and `smithery.yaml` metadata validated in CI (`PR #1`–`#3`); no counted paying MCP users or payment records live in this repository | `.planning/PROJECT.md`, `.planning/ROADMAP.md`, commit `7d5f907` |
| 2026-12-05 | distribution freshness | E0 | Upstream `@carrierllc/mcp@0.13.102` is published on npm and current in the Homebrew tap; distribution freshness does not count as E2/E3 demand proof | `homebrew-carrier` PR #72 (`dccc60a2`), `carrier.llc` run `47570723138`, Linear `CAR-642` |

### Evidence plan (while verdict is EVIDENCE-PENDING)

- Test: Complete Phase 1 production source mapping (distinguishing authoritative server source in `carrier.llc` from this registry repo) and link counted MCP-sourced operator activations / paid conversions from Carrier platform telemetry (`carrier.llc` v1.2).
- Owner: Carrier coordinator
- Deadline: 2026-12-20
- Pass threshold: Counted paying MCP operator activations or linked Carrier platform E2/E3 demand proof recorded here with source, or explicit update of this verdict.

### Gate notes

- 2026-12-06 — Seeded from `.planning/PROJECT.md`, `.planning/ROADMAP.md`, `.planning/STATE.md`, and verified `main` + upstream release receipts (`7d5f907`, `dccc60a2`).
