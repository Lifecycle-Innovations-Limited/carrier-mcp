# carrier-mcp — registry listing, not the server

This repo contains no server code. It's the public listing for the Carrier MCP
server: `server.json` for the MCP registry (name `llc.carrier/mcp`),
`smithery.yaml` for Smithery, and the README people install from. The actual
server ships as the npm package `@carrierllc/mcp` and runs hosted at
`mcp.carrier.llc`, and both live in the Carrier codebase, not here. If a tool
behaves wrong, the fix doesn't belong in this repo.

## Checks

CI's required "Validate config" job parses `server.json` and `smithery.yaml`.
That's the whole gate, which means it won't catch a stale claim. When the tool
count, the install command, or the environment variables change in Carrier,
this README is the copy that goes stale, so verify numbers against the live
server rather than copying them forward.

## Branches and merging

`main` only, changes by pull request. Nobody reviews by hand here: no human,
external, or second reviewer is required anywhere in the org. When CI is green,
including the AI reviewer once one exists in this repo, the pull request is
mergeable, and no comments are open, merge it yourself.

## Care points

- The README shows `CARRIER_API_KEY`, `CARRIER_API_TOKEN`, and
  `CARRIER_OCS_API_TOKEN` as placeholders. Keep them placeholders.
- Install instructions are the product here. Test the `npx` command and the
  JSON config block as written before you change either one.
- Don't promise tools the hosted server doesn't expose yet. The listing
  follows the server, never the other way around.
