# Project Research Summary

**Project:** Carrier MCP  
**Domain:** Productie-MCP-interface voor Carrier eSIM- en connectiviteitsbeheer  
**Researched:** 2026-12-04  
**Confidence:** MEDIUM

## Executive Summary

Carrier MCP is de bestaande agentinterface voor live Carrier-connectiviteit, met gedocumenteerde read-, write- en admin-tools, prompts en een gratis test-eSIM als onboardingpad. Deze checkout is echter alleen een plannings- en registry-seed: er staat geen serverpakket of implementatiebron in. De genoemde toolaantallen, runtime-eigenschappen en veiligheidsclaims zijn daarom onderzoeksbaselines, geen door deze checkout bewezen implementatiefeiten. Begin met het vinden en mappen van de echte broncode en vergelijk die met het gepubliceerde pakket en de live API voordat er code of concrete bestandsindeling wordt gepland.

Behoud daarna de bestaande product- en distributiecontracten en verbeter gericht. De gepubliceerde package metadata wijst op Node.js 22+, TypeScript en `@modelcontextprotocol/sdk` v1; blijf op die gepubliceerde v1-lijn totdat broncode-audit een concrete compatibiliteitsbehoefte aantoont die een v2-migratie rechtvaardigt. Prioriteer correct tool/scope-aanbod per credential, veilige en idempotente live writes, expliciete statusafhandeling voor asynchrone orders, een aantoonbaar veilige `test_global_1gb`-route, protocolgedrag voor stdio en hosted HTTP, en gesynchroniseerde npm-, registry-, Homebrew- en CLI-releases. De grootste risico’s zijn onbedoelde live acties, dubbele orders na retries en drift tussen API, tools en gepubliceerde metadata.

## Key Findings

### Recommended Stack

De aanbeveling is onderhoud van de gepubliceerde stack, geen herbouw op basis van de seed. npm-metadata en officiële MCP-documentatie ondersteunen Node.js `>=22`, TypeScript en de bestaande `@modelcontextprotocol/sdk` v1-afhankelijkheid. Gebruik MCP Inspector en de bestaande test-/buildketen zodra die in de bronrepo is vastgesteld. Protocoltests moeten stdio-JSON-RPC op stdout schoon houden en de hosted Streamable HTTP-variant controleren. De seed toont metadata-drift: `server.json` meldt `0.13.89`, terwijl npm op onderzoeksdatum `0.13.99` meldt; bevestig dit bij de echte releasebron.

**Core technologies:**

- **Node.js `>=22`**: runtime volgens gepubliceerde package-metadata.
- **`@modelcontextprotocol/sdk` v1 (`^1.32.2` volgens metadata)**: huidige gepubliceerde MCP-integratie; behoud voor compatibiliteit totdat mapping een concrete migratiereden oplevert.
- **Zod 4 en TypeScript**: toolinvoer en typecontrole volgens gepubliceerde metadata; compatibiliteit met de SDK-peer-range bewaken.
- **stdio en Streamable HTTP**: gedocumenteerde lokale en hosted transports; verifieer implementatie en sessie/authgedrag in de echte bron.
- **MCP Inspector CLI**: aanbevolen protocol- en schema-smoketests naast de tests die al bestaan.

Zie [STACK.md](STACK.md) voor versies, test- en releasegates en officiële MCP-bronnen.

### Expected Features

De feature-audit kruist de publieke toolcatalogus en OpenAPI met Carrier-documentatie. Die bronnen documenteren 161 tools verdeeld over 80 read, 61 write en 20 admin, en vijf MCP-prompts. Dit is een geverifieerde publieke catalogusbaseline, geen bewijs dat de checkout de tools daadwerkelijk implementeert of dat de aantallen een blijvende productinvariant zijn.

**Must have (table stakes):**

- Toolinventaris en schemas blijven aantoonbaar afgestemd op live OpenAPI/catalogus, met een bewuste wijzigingsregistratie.
- Read/write/admin-scope en credentialvereisten zijn juist en vóór uitvoering zichtbaar; server-side autorisatie blijft leidend.
- Schrijfoperaties zijn idempotent waar de API dat ondersteunt; retries en onzekere uitkomsten geven veilige vervolgstappen.
- Asynchrone order- en issuance-status is zichtbaar via read/poll-tools; `pending` mag niet als mislukking tot cancel of een nieuwe bestelling leiden.
- npm, registrymetadata, Homebrew en Carrier CLI blijven release-op-release compatibel.
- Beide transportpaden, stdio en hosted HTTP/OAuth, behouden hun gedocumenteerde install- en protocolcontracten.

**Should have (competitive):**

- Veilige, van live beheer onderscheidbare onboarding met `test_global_1gb`, inclusief statuscontrole na het aanmaken.
- Duidelijke workflowprompts, toolbeschrijvingen en gestructureerde fouten/uitkomsten met resource-ID’s en veilige vervolgstappen.
- Geautomatiseerde catalogus-, schema-, protocol- en distributiechecks om drift vroeg te vinden.
- MCP toolannotaties en gestructureerde outputs waar die clientervaring aantoonbaar verbeteren; annotaties zijn hints en vervangen autorisatie niet.

**Defer (v2+):**

- SDK v2-migratie zonder concrete compatibiliteitsnoodzaak.
- MCP Resources, fijnmaziger RBAC of nieuwe toolfamilies voordat codebase-mapping en actieve productvraag dit onderbouwen.
- Consumentencheckout of kernplatformfunctionaliteit in deze interface-repo; die vallen buiten de projectscope.

Zie [FEATURES.md](FEATURES.md) voor catalogusbronnen, prioriteiten, anti-features en verificatie-notities.

### Architecture Approach

Behandel dit als een evolutionaire uitbreiding van een productieproduct. Eerst de echte bron, API-relaties, transports, credentialmapping en releaseroutes mappen. Als de inventarisatie dit bevestigt, houd dan één toolcontract/inventaris als bron voor registratie en documentatie; laat handlers via gevalideerde invoer en expliciete policy naar API-clients lopen; deel dezelfde serverlogica tussen transports. Stel geen bestaande interne modules of codegeneratie als feit voor: de seed bevat geen `src/` en bevestigt niet of de tools handgeschreven, gegenereerd of hybride zijn.

**Major components (doelgrenzen, te bevestigen in de bronrepo):**

1. **Codebase- en API-inventaris** — legt bestaande tooldefinities, handlers, API-clients, credentials, transports en tests vast vóór implementatiekeuzes.
2. **Toolcontract en scope/policy** — bewaakt schemas, read/write/admin-toegang, credentialfilters, live-impact en eventuele annotaties.
3. **API-client- en workflowlaag** — handelt auth, foutnormalisatie, retries/idempotency en asynchrone status af; scheidt de test-eSIM-route aantoonbaar van onbedoelde live effecten.
4. **MCP-transports en sessies** — verifieert stdio en hosted HTTP/OAuth met gedeelde toolsemantiek en passend sessiegedrag.
5. **Verificatie en distributie** — koppelt catalogus/API/protocoltests aan versie-sync en npm, Homebrew en CLI-contracten.

### Critical Pitfalls

1. **Credential geeft onbedoeld write/admin-toegang** — map elk tool naar benodigde credential en tier; filter tools en handhaaf autorisatie server-side. Vertrouw niet op hostbevestigingen of MCP-annotaties.
2. **Retries maken dubbele live orders** — gebruik een stabiele idempotency key waar ondersteund; behandel onzekere uitkomsten als reconcile/poll, niet als nieuwe order. Bevestig Carrier-specifieke semantics in API en broncode.
3. **`pending` wordt als fout behandeld** — documenteer statusovergangen en veilige vervolgstappen; koppel mutaties aan canonical statusreads en voorkom voortijdige cancel/retry.
4. **Test-eSIM wordt verward met live operatie** — volg de echte requestroute en credential-/SKU-semantiek; verifieer de volledige `test_global_1gb`-order en status zonder alleen op de SKU-naam te vertrouwen.
5. **Catalogus en distributie lopen uiteen** — voeg checks toe voor API/toolschemas, server/registry/npm-versies en Homebrew/CLI; behoud de gepubliceerde package- en bin-contracten.

[ARCHITECTURE.md](ARCHITECTURE.md) en [PITFALLS.md](PITFALLS.md) bevatten aanvullende patronen, risico’s en bronverwijzingen.

## Implications for Roadmap

Op basis van de afhankelijkheden in het onderzoek, aanbevolen fasering:

### Phase 1: Map the production codebase and contracts

**Rationale:** Blokkerend: deze seed bevat geen serverpakket of bron. Zonder mapping zijn codegrenzen, bestaande bescherming, testdekking en releaseautomatisering onbekend.  
**Delivers:** Verifieerbare kaart van de echte repo/distributie, toolinventaris en OpenAPI-relatie, credentials per tool/workflow, stdio/hosted paden, bestaande tests en npm/Homebrew/CLI releaseketen; lijst van concrete afwijkingen.  
**Addresses:** Pariteit, scope, credentialvereisten, protocol- en distributiecontracten.  
**Avoids:** Een greenfield-herbouw, aannames over gegenereerde code of niet-gevalideerde implementatieclaims.

### Phase 2: Tool, scope and credential integrity

**Rationale:** Veiligheidsgrenzen en betrouwbare reads vormen de basis waarop live writes steunen. Leg de bestaande implementatie vast en dicht alleen bewezen gaten.  
**Delivers:** Geverifieerde inventaris/scope-matrix; least-privilege toolzichtbaarheid en server-side checks; read-preflight en duidelijke, gestructureerde fouten.  
**Addresses:** Correcte toolcatalogus, read/write/admin-separatie, API-pariteit en begrijpelijke credentialvereisten.  
**Avoids:** Admin- of schrijftools die beschikbaar zijn op credentials die alleen een beperkter gebruik impliceren; afhankelijkheid van client-side confirmation.

### Phase 3: Safe write lifecycle and test-eSIM onboarding

**Rationale:** Writes vereisen betrouwbare reads en scopebeleid. Bouw idempotency en asynchrone statussemantiek samen met de gratis oefenroute, zodat dezelfde flows veilig te controleren zijn.  
**Delivers:** Gedocumenteerde en geteste idempotency/reconciliation, polling voor asynchrone orders, veilige partial-failure-instructies, en end-to-end `test_global_1gb`-onboarding inclusief status.  
**Addresses:** Veilige live mutaties, test-eSIM als on-ramp, workflowprompts en order lifecycle.  
**Avoids:** Dubbele orders, pending als mislukking behandelen, en test/live verwarring. Product- en API-semantiek eerst bevestigen.

### Phase 4: Protocol and transport compatibility

**Rationale:** Valideer de gedocumenteerde lokale en hosted installaties op gedeelde toolsemantiek. Houd SDK-verandering los van functionele veiligheidsreparaties.  
**Delivers:** Protocol-smoketests en regressiedekking voor stdio en Streamable HTTP/OAuth, sessies en schemas; bevestigde ondersteuning voor relevante clients.  
**Uses:** Gepubliceerde v1 SDK; Inspector CLI naast de bronrepo’s vastgestelde testketen.  
**Avoids:** stdout-vervuiling bij stdio, sessie-/authverschillen tussen transports en onnodige major migratie.

### Phase 5: Metadata, CI and downstream release contracts

**Rationale:** Na contract- en protocolverificatie kunnen releases tegen één geautomatiseerde distributiecheck worden gevalideerd.  
**Delivers:** Catalogus/API-driftchecks, protocolgate, versie-sync voor package en `server.json`/registry, plus aantoonbare npm-, Homebrew- en Carrier CLI-installatiecontracten en changelog/pinninginformatie.  
**Addresses:** Betrouwbare releases, metadata-sync, installaties en API-/cataloguspariteit.  
**Avoids:** Stille versieverschillen, vlottende `npx`-versies die niet overeenkomen met Homebrew/CLI en uitsluitend metadata-validatie in CI.

### Phase Ordering Rationale

- Codebase-mapping is een expliciet toegangspunt, niet een korte setupsubtaak; pas daarna zijn concrete implementatie- en bestandsplannen verantwoord.
- Scope/credentialintegriteit en betrouwbare reads komen vóór writes; writes, test-eSIM en statuspolling vormen vervolgens één gecontroleerde workflow.
- Transportcompatibiliteit gebruikt dezelfde toolcontracten en wordt na de inventarisatie en veiligheidsgrenzen getest.
- CI- en releasegates sluiten aan op geverifieerde contracten zodat metadata en downstream consumers met de productieversie meegaan.
- Paralleliseer alleen na Phase 1: toolinventaris en API-client/security-audit kunnen los worden uitgewerkt; integreer hun contracten vóór transport- en workflowwijzigingen.

### Research Flags

Phases likely needing deeper research during planning:

- **Phase 1:** Vind en map de volledige implementatierepo en/of gepubliceerde artifact; verifieer welke daarvan de gezaghebbende bron is.
- **Phase 2:** Carrier-specifieke credential/tiermatrix, admin-gates en hosted OAuth-principalmapping zijn niet uit deze checkout bewezen.
- **Phase 3:** Idempotencyheaders, statusmachine, compensatie-/reconciliatiegedrag en exacte `test_global_1gb`-effecten verifiëren tegen API en implementatie.
- **Phase 5:** Homebrew tap- en Carrier CLI-releaseautomatisering opsporen; bestaande release-eigenaren en versiebron vaststellen.

Phases with standard patterns (skip research-phase):

- **Phase 4:** MCP stdio/Streamable HTTP protocol smoke checks en Inspectorgebruik zijn officieel gedocumenteerd; eerst vaststellen hoe de productiecode deze al implementeert.

### Source disagreements and unknowns

- De publieke JSON-catalogus en seed noemen 161 tools (80/61/20) en vijf prompts; marketingpagina’s noemen wisselende totalen. Gebruik de machineleesbare catalogus als onderzoeksbaseline en bevestig runtimeregistratie in de echte bron.
- Onderzoeksbestanden noemen verschillende npm-versies: STACK/ARCHITECTURE melden `0.13.99` op onderzoekstijd tegenover `server.json` `0.13.89`; FEATURES noemt npm `0.9.3`. Dit kan uit verschillende metadata-/onderzoeksroutes komen en is niet opgelost. Controleer live registry én package in de autoritatieve repo vóór releasebeslissingen.
- `CARRIER_ADMIN_ENABLED` wordt in featureonderzoek aan productdocumentatie toegeschreven, maar staat volgens dat onderzoek niet in de seed-README. Implementatiegate niet als bewezen behandelen.
- SDK v1/v2-advies is verenigbaar: v2 is de moderne lijn voor nieuwe servers, maar de bestaande gepubliceerde Carrier-package gebruikt v1. Voor deze onderhoudstaak blijft v1 de aanbeveling tot een concrete compatibiliteitsbehoefte een migratie rechtvaardigt.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | Officiële MCP-documentatie en npm metadata zijn sterk voor protocol en gepubliceerd artifact; dependency tree, scripts en bronconfig ontbreken in deze checkout. |
| Features | MEDIUM-HIGH | Publieke catalogus/OpenAPI zijn gekruist; marketingaantallen verschillen en productdocumentatie bewijst niet dat alle claims in de runtime zijn geïmplementeerd. |
| Architecture | MEDIUM | Seed-feiten zijn direct verifieerbaar; runtimegrenzen, codegeneratie, transportauth en interne structuur zijn aanbevelingen of onbekend. |
| Pitfalls | MEDIUM | MCP- en industriepatronen zijn goed onderbouwd; Carrier-specifieke foutkansen en bestaande mitigaties vereisen bron/API-audit. |

**Overall confidence:** MEDIUM

### Gaps to Address

- **Gezaghebbende implementatie ontbreekt:** haal de echte `carrier-mcp`-bronrepo in beeld en bepaal of gepubliceerde `dist` alleen tijdelijke inspectie is; map vóór faseplannen of codeverandering.
- **Versieconflict:** onderzoek `0.9.3` tegenover `0.13.99` en `server.json` `0.13.89`; noteer welke bron leidend is en herstel metadata bij de passende release.
- **Credential- en authmatrix:** verifieer elke tool en workflow tegen API key, API token, OCS token en hosted OAuth, inclusief admin-voorwaarden.
- **Live write semantics:** bevestig idempotency, pending-statussen, herstelpaden en veilige cancelregels met Carrier API-gedrag; externe eSIM-patronen zijn geen bewijs van Carrier-implementatie.
- **Simulatiegedrag:** bepaal of `test_global_1gb` een veilige API-backed SKU of een afzonderlijk geïsoleerd pad is; test order én status, zonder productclaims uit de seed als implementatiebewijs te gebruiken.
- **Transport en distributie:** controleer SDK-versie, pagination, stdout/stderr, OAuth/session-isolatie, CLI-bins en Homebrew-formule in de productiebron.

## Sources

### Primary (HIGH confidence)

- [MCP SDK- en protocolbronnen](https://modelcontextprotocol.io/docs/2026-07-28/sdk), [versioning](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning), [tools](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/server/tools.mdx), [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) — SDK-lijnen, versiegedrag, tool- en transportregels.
- [MCP Inspector CLI](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/cli) en [registry versioning](https://modelcontextprotocol.io/registry/versioning) — protocolchecks en metadataregels.
- [Carrier toolcatalogus](https://carrier.llc/docs/mcp-tools.json) en [OpenAPI](https://api.carrier.llc/openapi.json) — publieke toolbaseline en REST-contractbron; geen bewijs van runtime-uitvoering.
- `.planning/PROJECT.md`, `.planning/config.json`, `README.md`, `server.json`, `smithery.yaml`, `.github/workflows/ci.yml` — projectintentie en geobserveerde seed-bestanden.

### Secondary (MEDIUM confidence)

- [Carrier agentgids](https://www.carrier.llc/docs/agents/), [developer onboarding](https://carrier.llc/developers/), [MCP product](https://carrier.llc/products/carrier-mcp/) en [CLI-gids](https://carrier.llc/docs/cli.md) — workflow-, credential-, test-eSIM- en downstreamcontractclaims; broncodebevestiging vereist.
- [Carrier API-gids](https://carrier.llc/docs/api.md), [MCP serverpagina](https://carrier.llc/mcp-server/) en [npm package metadata](https://registry.npmjs.org/@carrierllc/mcp) — gedocumenteerde interfaces en gepubliceerde package-eigenschappen.
- [MCP v2-migratiegids](https://ts.sdk.modelcontextprotocol.io/v2/migration/upgrade-to-v2) — alleen relevant als concrete migratienoodzaak ontstaat.
- [1GLOBAL Connect idempotency](https://docs.conect-api.staging.1global.com/getting-started/quickstart/), [Telgea partnergids](https://developer.telgea.com/docs/partner/guides) — sectorpatronen voor idempotency en asynchrone flows, geen Carrier-specifiek bewijs.
- [Pitfall- en architectuurbronnen](https://aws.amazon.com/blogs/machine-learning/mcp-tool-design-practical-approaches-and-tradeoffs/), [Microsoft Research](https://www.microsoft.com/en-us/research/blog/tool-space-interference-in-the-mcp-era-designing-for-agent-compatibility-at-scale/) en [OWASP MCP Tool Poisoning](https://community.owasp.org/attacks/MCP_Tool_Poisoning) — toolkeuze- en veiligheidscontext.

### Detailed research

- [STACK.md](STACK.md)
- [FEATURES.md](FEATURES.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [PITFALLS.md](PITFALLS.md)

---
*Research completed: 2026-12-04*  
*Ready for roadmap: yes, after Phase 1 codebase mapping is treated as blocking.*
