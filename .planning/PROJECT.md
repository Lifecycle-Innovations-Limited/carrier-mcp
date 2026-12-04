# Carrier MCP

## What This Is

Carrier MCP is the agent-facing control surface for Carrier's programmable eSIM and mobile connectivity platform. It lets agents and MCP clients manage connectivity through read, write, and admin tools, with a free test eSIM simulation as the on-ramp to live use.

## Core Value

Agents can operate Carrier's connectivity platform through a complete, predictable, and safe MCP surface.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Keep the MCP tool and prompt surface complete and consistent with Carrier's live API.
- [ ] Make read, write, and admin capabilities clear, correct, safe, and predictable for agents.
- [ ] Preserve a safe test-eSIM simulation path before live connectivity operations.
- [ ] Make npm releases predictable and preserve the Homebrew tap and Carrier CLI distribution contracts.

### Out of Scope

- Building Carrier's core connectivity platform or its user-facing storefront — this repository provides the MCP interface to that platform.
- Changing live connectivity behavior without explicit safety, idempotency, and compatibility requirements — write and admin operations affect live service.

## Context

- This repository is the primary agent-facing product surface for Carrier, part of the joint Carrier and Mango platform goal.
- The current platform milestone is v1.2 Growth + Operator Acquisition.
- At seed time, the README describes 161 tools (80 read, 61 write, 20 admin) and 5 prompts. Treat these counts as a baseline to verify against the implementation and live API, not as an invariant if the product evolves.
- The server is distributed as `@carrierllc/mcp`; its release workflow also updates the `homebrew-carrier` tap formula. Local stdio installation uses `npx -y -p @carrierllc/mcp carrier-mcp`.
- The documented free `test_global_1gb` test eSIM supports a simulation-first onboarding path.

## Constraints

- **Safety**: Write and admin tools act on live connectivity; safe defaults and idempotency semantics are part of the product.
- **Compatibility**: Releases must preserve the npm, Homebrew tap, and Carrier CLI contracts.
- **Platform dependency**: Tool behavior depends on Carrier APIs and their current contracts.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Treat the MCP server as Carrier's primary agent-facing product surface | This repository is the agent interface through which users operate the platform | — Pending |
| Keep simulation as the safe on-ramp to live operations | Users should be able to try the ordering flow before affecting live connectivity | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? Move to Out of Scope with reason.
2. Requirements validated? Move to Validated with phase reference.
3. New requirements emerged? Add to Active.
4. Decisions to log? Add to Key Decisions.
5. Update this description if the product has drifted.

**After each milestone** (via `/gsd-complete-milestone`):
1. Review all sections and confirm the core value still sets the right priority.
2. Audit Out of Scope and its reasoning.
3. Update Context with the current platform state, feedback, and metrics.

---
*Last updated: 2026-12-04 after project initialization*
