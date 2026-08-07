<!--
KFM_WIKI_SOURCE
page_id: Domains
title: Domains
status: PROPOSED wiki source; review required
updated: 2026-08-07
authority: orientation-only; canonical repository evidence and adopted KFM authority outrank this page
source_path: docs/wiki/Domains.md
publication_effect: none until separately synchronized to the native GitHub Wiki
-->

<a id="top"></a>

# Domains

> **Kansas Frontier Matrix organizes subject knowledge as bounded domain lanes that share one evidence, policy, validation, publication, correction, and rollback spine.**

[Home](Home.md) · [Architecture](Architecture.md) · [Governance and Evidence](Governance-and-Evidence.md) · [Data Lifecycle](Data-Lifecycle.md) · [Map, UI, and AI](Map-UI-and-AI.md) · [Security and Sensitivity](Security-and-Sensitivity.md) · [Project Status](Project-Status.md)

> [!IMPORTANT]
> **This page is an orientation surface, not domain authority.** Domain documentation explains scope and boundaries. Semantic meaning belongs in `contracts/`, machine shape in `schemas/`, admissibility in `policy/`, enforceability in fixtures, tests, validators, and workflows, lifecycle state in governed `data/` lanes, and release, correction, withdrawal, and rollback decisions in `release/`.

## What is a domain lane?

A **domain lane** is a bounded knowledge and implementation context inside the larger KFM system. Each lane has its own vocabulary, source roles, identities, time semantics, evidence burdens, sensitivity rules, validation needs, and public products, while using the same KFM trust model.

A domain is **not** a new repository root. Hydrology, soil, archaeology, agriculture, and the other lanes appear as scoped segments beneath the responsibility roots that own their artifacts.

```mermaid
flowchart LR
    S["Sources and source roles"] --> E["Evidence and provenance"]
    E --> D["Bounded domain lane"]
    D --> V["Contracts, schemas, policy, and validation"]
    V --> R["Reviewed release and public-safe products"]
    R --> U["Governed API, MapLibre, Evidence Drawer, and bounded AI"]
    U --> C["Correction, withdrawal, rollback, and recompile"]
    C -.-> D
```

Every arrow is a governed boundary. A connector, domain record, workflow, map layer, dashboard, or AI explanation cannot promote itself to a stronger authority class.

## Core domain lane index

The current human domain register organizes KFM into the following 13 core lanes.

| Domain lane | What it covers | Visible trust boundary |
|---|---|---|
| [Hydrology](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/hydrology) | Watersheds, hydrography, surface water, groundwater, streamflow, observations, flood context, and water relationships. | Observation, model, forecast, advisory, and regulatory roles remain distinct. KFM is not an emergency-alert authority. |
| [Soil](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/soil) | Soil map units, components, horizons, physical and chemical properties, interpretations, soil moisture, and soil-climate support. | Static survey, station observation, gridded derivative, and satellite support must not collapse into one authoritative surface. |
| [Habitat](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/habitat) | Habitat patches, ecological systems, land cover, condition, suitability, connectivity, restoration, and stewardship context. | Suitability and connectivity products remain derived, scale-bound, method-visible, and uncertainty-bearing. |
| [Fauna](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/fauna) | Animal taxonomy, occurrence evidence, ranges, movement, status, habitat use, and stewardship context. | Rare or vulnerable occurrence precision defaults to generalization, staged access, or denial. |
| [Flora](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/flora) | Plant taxonomy, specimens, occurrences, phenology, invasive species, vegetation, restoration, and ethnobotanical context. | Rare-plant locations and culturally sensitive plant knowledge require rights, sensitivity, and steward review. |
| [Agriculture](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/agriculture) | Crops, fields, irrigation, livestock, yields, land use, farm-system context, remote-sensing derivatives, and aggregate statistics. | Private farm or field detail, producer-adjacent data, modeled products, and statistical aggregates require explicit role, scale, and privacy treatment. |
| [Geology and Natural Resources](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/geology) | Bedrock and surficial geology, stratigraphy, lithology, structures, subsurface references, mineral occurrences, resource context, and reclamation. | Observation, interpretation, model, occurrence, deposit, estimate, extraction, production, and regulation remain separate object and source roles. |
| [Atmosphere and Air](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/atmosphere) | Weather observations, climate normals, air quality, smoke, forecasts, modeled conditions, advisories, and long-term change. | Source role, issue time, valid time, observation time, freshness, and supersession must remain visible. |
| [Hazards](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/hazards) | Hazard events, exposure, vulnerability, resilience, warning context, declarations, recovery, and historical impacts. | Official warnings may be cited as context, but KFM never becomes the warning, dispatch, or emergency-action authority. |
| [Roads, Rail, and Trade](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/roads-rail-trade) | Modern and historical roads, rail lines, crossings, depots, corridors, routes, network identity, and trade connections. | Historic uncertainty, private access, network identity, current condition, and infrastructure sensitivity require bounded exposure. |
| [Settlements and Infrastructure](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/settlements-infrastructure) | Settlements, municipalities, townsites, services, facilities, utility and transportation dependencies, and change over time. | Critical-infrastructure and private-facility details default to restriction or public-safe generalization. |
| [Archaeology and Cultural Heritage](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/archaeology) | Sites, surveys, collections, cultural periods, interpretations, documentation, preservation, and heritage relationships. | Exact locations, sacred or culturally restricted knowledge, human remains, sovereignty, and site vulnerability default to deny or steward-controlled access. |
| [People, Genealogy, DNA, and Land](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/people-dna-land) | Person assertions, life events, relationships, genealogy, DNA or genomic references, parcels, title, ownership, and land-use context. | Living-person, genomic, private-land, disputed-title, and person-to-place joins require consent, policy, evidence, and staged access; harmful precision fails closed. |

## Cross-cutting areas that are not core domain lanes

Some KFM areas are lane-shaped and highly important but do not own subject-matter truth in the same way as the 13 core domains.

| Cross-cutting area | Owns | Must not own |
|---|---|---|
| **Spatial Foundation** | Coordinate reference profiles, geography versions, geometry validity, generalization rules, base spatial primitives, and map representation standards. | Hydrology, geology, people, hazards, ecology, transport, or other domain truth. |
| **Frontier Matrix** | Versioned frontier definitions, geography versions, county-year or other matrix cells, normalized indicators, and cross-domain analytical release rules. | The underlying observations or source authority contributed by each domain. |
| [**Planetary / 3D / Digital Twin / Synthetic Spatial**](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains/planetary-3d) | Scene manifests, terrain and 3D carriers, view state, representation receipts, admission decisions, and reality-boundary notes. | The domain facts rendered in a scene. Reconstruction, interpolation, and synthetic surfaces are never observations. |

These areas compose or represent released evidence. They do not create a second truth path.

## The shared domain packet

A mature domain lane is more than a folder or README. It closes a linked packet across responsibility roots.

| Responsibility | Required domain contribution | Owning family |
|---|---|---|
| Human understanding | Scope, non-scope, vocabulary, source interpretation, sensitivity posture, architecture, and open questions | `docs/` |
| Semantic meaning | Domain entities, value objects, events, assertions, observations, relations, and invariants | `contracts/` |
| Machine shape | Required fields, types, enumerations, identity rules, temporal constraints, and compatibility | `schemas/` |
| Admissibility | Rights, consent, sensitivity, access, obligations, generalization, denial, hold, and release rules | `policy/` |
| Enforceability | Valid, invalid, denied, stale, conflict, correction, and rollback fixtures plus deterministic validators and tests | `fixtures/`, `tests/`, `tools/`, workflows |
| Processing | Source adapters, normalization, identity, crosswalks, transforms, receipts, and deterministic outputs | `connectors/`, `pipelines/`, `pipeline_specs/`, `packages/` |
| Lifecycle state | RAW, WORK, QUARANTINE, PROCESSED, CATALOG / TRIPLET, PUBLISHED, receipts, proofs, and registries | governed `data/` lanes |
| Publication | Review records, promotion decisions, release manifests, correction notices, withdrawal records, and rollback targets | `release/` |
| Public delivery | Governed API payloads, public-safe map artifacts, Evidence Drawer views, exports, and bounded AI responses | governed applications and released artifacts |

The packet is shared; the burden is domain-specific. A public hydrology fixture cannot automatically establish the release posture for archaeology, rare species, living-person records, DNA, or critical infrastructure.

## Domain boundary and anti-collapse rules

### 1. Source roles remain explicit

An observation, model, forecast, regulatory record, aggregate statistic, community report, historical interpretation, and synthetic reconstruction are not interchangeable. The source role travels with the claim, feature, relation, export, and UI explanation.

### 2. Observed, interpreted, and modeled facts remain separate

A geologic interpretation is not a borehole observation. A habitat suitability model is not a species occurrence. A remote-sensing crop classification is not a producer report. A 3D reconstruction is not a measured structure.

### 3. Time and scale are part of meaning

Where material, preserve observation time, valid time, source time, retrieval time, release time, correction time, map scale, geography version, and generalization level. A statewide aggregate cannot silently answer a parcel-level question.

### 4. Cross-domain relations reference; they do not duplicate

A seam uses stable identity, evidence-bearing relation objects, source-role labels, and temporal or spatial scope. It does not copy one lane's canonical record into another lane and create competing authority.

### 5. Derived stays derived

Tiles, graphs, indicators, search indexes, summaries, dashboards, matrix cells, scenes, and AI answers are rebuildable carriers. They do not replace source evidence or reviewed domain records.

### 6. Sensitive precision is transformed upstream

Public-safe generalization, redaction, aggregation, or denial occurs before data reaches ordinary clients. Hiding a sensitive feature with a style filter is not a policy control.

### 7. Public clients remain downstream of release

The map, Evidence Drawer, exports, and AI surfaces use governed APIs and released public-safe artifacts. They do not read RAW, WORK, QUARANTINE, restricted, unreleased candidate, or canonical-internal stores as their normal path.

## Important cross-domain seams

| Seam | Governed relationship |
|---|---|
| Geology -> Soil | Parent material and surficial geology may inform soil context without replacing soil survey authority. |
| Soil -> Agriculture and Hydrology | Soil properties may support suitability, infiltration, moisture, and management interpretation while preserving method and scale. |
| Hydrology -> Habitat, Hazards, and Settlements | Water features and observations may support ecology, exposure, and service context without becoming alert or policy authority. |
| Habitat <-> Flora and Fauna | Habitat can relate species and vegetation evidence without becoming occurrence authority. |
| Atmosphere -> Hazards, Agriculture, and Hydrology | Conditions and forecasts may support drought, smoke, heat, crop stress, and water interpretation while retaining source role and freshness. |
| Roads, Rail, and Trade -> Settlements and Agriculture | Networks relate access, services, markets, historical growth, and movement without proving ownership or current operational status. |
| People and Land -> Settlements, Archaeology, and Agriculture | Evidence-bearing joins may connect people, records, parcels, places, and events while preserving privacy, consent, uncertainty, and disputed claims. |
| Core domains -> Frontier Matrix | The matrix composes released, versioned domain contributions; it does not become the source authority for those contributions. |
| Core domains -> 3D scenes | Scenes render released domain evidence under admission and reality-boundary rules; they do not create domain facts. |

## Sensitive-domain defaults

| Content | Default public posture |
|---|---|
| Rare species and rare plants | Generalize, delay, stage, or deny exact locations until policy and steward review permit exposure. |
| Archaeological, sacred, and culturally restricted material | Restrict exact locations and protected context; require sovereignty and cultural review. |
| Living people, family records, DNA, and genomics | Deny or tightly stage access unless consent, rights, purpose, evidence, and policy support a bounded use. |
| Critical infrastructure and private facilities | Publish only public-safe, consequence-aware abstractions; withhold harmful operational precision. |
| Private land, disputed title, person-parcel joins, and private wells | Require rights, identity, evidence, precision, and privacy review; do not infer ownership or lawful access. |
| Hazard, atmosphere, and hydrology advisories | Present official-source context and timestamps; direct users to the issuing authority for action. |

Read [Security and Sensitivity](Security-and-Sensitivity.md) for the shared fail-closed posture.

## Domain readiness checklist

Documentation presence is not domain completion. Before describing a lane as implemented, public-safe, or released, verify the evidence appropriate to that claim.

- [ ] Scope, non-scope, vocabulary, and cross-domain seams are documented.
- [ ] Source descriptors identify authority role, rights, cadence, geography, time, and sensitivity.
- [ ] Stable identities and temporal rules are deterministic and testable.
- [ ] Contracts, schemas, and policy agree on meaning, shape, and admissibility.
- [ ] Positive, negative, denied, stale, conflict, correction, and rollback fixtures exist where applicable.
- [ ] Validators and workflows fail closed and emit bounded reason codes.
- [ ] Processing outputs carry hashes, provenance, receipts, and evidence references.
- [ ] Evidence resolves through `EvidenceRef` to an admissible `EvidenceBundle` for consequential claims.
- [ ] Catalog and relation projections preserve source role, scale, time, and correction lineage.
- [ ] Public-safe transforms are recorded and verified before delivery.
- [ ] Release, correction, withdrawal, cache invalidation, and rollback paths are proven.
- [ ] Governed API, map, Evidence Drawer, export, and AI behavior use released artifacts and finite outcomes.

## How to investigate a domain

1. Open the lane's `docs/domains/<lane>/README.md` and confirm scope, status, and exclusions.
2. Follow links to contracts, schemas, policy, fixtures, tests, validators, pipelines, source records, and release objects.
3. Confirm the evidence chain and source role for the exact claim, place, time, and scale you are investigating.
4. Check sensitivity, rights, review, release, stale, correction, and rollback state.
5. Use the map or AI explanation as a governed interpretation surface, not as the evidence authority.

## Canonical references

- [Domain documentation and verification index](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/domains/README.md)
- [Human domain lane register](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/registers/DOMAIN_LANE.md)
- [KFM Domains Atlas](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/atlases/domains-v1.1.md)
- [Directory Governance Standard](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/directory-rules.md)
- [KFM Encyclopedia](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/KFM-encyclopedia.md)
- [Object-family register](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/registers/OBJECT_FAMILY.md)
- [Project Status](Project-Status.md)
- [Development and Validation](Development-and-Validation.md)
- [Repository Map](Repository-Map.md)
- [Glossary](Glossary.md)

---

[Back to top](#top)