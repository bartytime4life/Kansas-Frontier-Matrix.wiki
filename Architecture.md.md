<!--
KFM_WIKI_SOURCE
page_id: Architecture
title: Architecture
status: public orientation source; source-managed
updated: 2026-08-07
authority: explanatory only; canonical repository evidence, adopted doctrine, accepted ADRs, contracts, schemas, policy, tests, lifecycle records, and release decisions outrank this page
source_path: docs/wiki/Architecture.md
publication_effect: documentation only; no source activation, policy approval, promotion, release, deployment, or KFM data-publication effect
-->

# Architecture

> **Kansas Frontier Matrix turns sources into inspectable public claims through evidence, policy, validation, release, correction, and rollback. Maps and AI make those claims usable, but they do not create truth.**

Kansas Frontier Matrix—KFM—is best understood as a **governed spatial evidence and publication system**. It is Kansas-first, map-first, time-aware, evidence-first, policy-aware, auditable, and reversible.

The map is the primary operating surface, but the center of the system is the controlled path by which sources become claims that can be inspected, challenged, corrected, withdrawn, superseded, and safely released.

> [!IMPORTANT]
> This wiki is an orientation surface. Current repository evidence, adopted doctrine and ADRs, contracts, schemas, policy, fixtures, tests, workflow results, lifecycle records, proofs, release decisions, and runtime evidence outrank this page.

## Quick navigation

[Architecture at a glance](#architecture-at-a-glance) ·
[Inspectable claim](#the-inspectable-claim) ·
[Authority](#authority-and-dependency-direction) ·
[Responsibility planes](#responsibility-planes) ·
[Bounded contexts](#bounded-contexts-and-domain-lanes) ·
[Lifecycle](#lifecycle-and-promotion) ·
[Trust membrane](#trust-membrane) ·
[Object families](#shared-object-families) ·
[Time](#time-architecture) ·
[Delivery](#delivery-map-ui-and-ai) ·
[Correction](#correction-withdrawal-and-rollback) ·
[Security](#security-rights-and-sensitivity) ·
[Validation](#architecture-acceptance) ·
[Anti-patterns](#architecture-anti-patterns)

---

## Reading rule and truth posture

Architecture language can sound more mature than implementation evidence supports. Use these labels precisely:

| Label | Meaning |
|---|---|
| `CONFIRMED` | Verified from current-session repository evidence, tests, workflows, artifacts, runtime evidence, or an adopted decision |
| `PROPOSED` | Designed, requested, or recommended, but not verified as current implementation |
| `UNKNOWN` | Available evidence is insufficient |
| `NEEDS VERIFICATION` | A specific repository, workflow, runtime, source, policy, or review check can resolve the question |
| `CONFLICTED` | Relevant authority or implementation surfaces disagree |
| `LINEAGE` | Historical or design context retained without current authority by itself |

A documentation page may explain architecture. It cannot, by itself:

- accept an ADR;
- establish a semantic contract;
- define machine shape;
- approve policy;
- activate a source;
- clear rights or sensitivity;
- prove a runtime behavior;
- promote data;
- authorize release;
- publish a KFM claim.

---

## Architecture at a glance

```mermaid
flowchart TD
    A["Source edge / pre-RAW event"] --> B["RAW"]

    B --> C["WORK"]
    B --> Q["QUARANTINE"]

    C --> D["PROCESSED"]
    Q -->|"resolved and approved"| D

    D --> E["CATALOG / TRIPLET"]
    E --> F["PUBLISHED"]

    F --> G["Governed API / released public-safe artifacts"]
    G --> H["MapLibre shell / Evidence Drawer / Focus Mode / exports"]

    H --> I["Correction / withdrawal / rollback / recompile"]

    I -.-> D
    I -.-> E
    I -.-> F
```

Every arrow is a responsibility boundary.

No downstream artifact, process, or interface may silently promote itself to a stronger authority class. A successful fetch does not create evidence authority. A validated record is not automatically released. A catalog entry is not publication. A rendered map is not proof. A generated explanation is not truth.

The architecture can be summarized as:

```text
source admission
  -> evidence resolution
  -> domain modeling
  -> policy and sensitivity review
  -> validation
  -> catalog / proof / receipt closure
  -> governed promotion and release
  -> governed API and public-safe artifacts
  -> map / UI / AI interpretation
  -> correction, withdrawal, rollback, and recompile
```

---

## What KFM is—and is not

| KFM is | KFM is not |
|---|---|
| A governed spatial evidence and publication system | A map gallery |
| A time-aware system of inspectable claims | A flat collection of latest values |
| A responsibility-root monorepo with domain lanes | A collection of root-level domain projects |
| A public trust membrane over released artifacts | A browser pointed at canonical stores |
| An evidence-first domain and relationship system | A graph whose edges automatically become truth |
| A correction-aware release system | A file-copy publication workflow |
| A bounded AI interpretation environment | A chatbot with unrestricted access to internal data |
| A map-first exploration and evidence interface | A renderer that decides truth or policy |
| A reversible, auditable knowledge system | A one-way transformation pipeline with silent replacement |

KFM’s public value is not the largest possible quantity of data. Its public value is evidence that remains intelligible, bounded, reviewable, and correctable.

---

## The inspectable claim

The durable public unit of KFM is the **inspectable claim**.

A KFM-grade claim should let a reader or reviewer determine:

- what is being asserted;
- the stable identity of the claim or governed subject;
- which source role supports it;
- which `EvidenceRef` records resolve to the supporting `EvidenceBundle`;
- the spatial scope and scale;
- the temporal scope and applicable time semantics;
- what uncertainty, interpretation, transformation, aggregation, or generalization applies;
- which rights, sensitivity, access, and policy conditions apply;
- which validation and review occurred;
- which release made the claim available;
- whether it is current, stale, corrected, superseded, withdrawn, or revoked;
- how the claim can be corrected or rolled back.

Conceptually:

```text
Inspectable claim
  = stable identity
  + evidence support
  + source role
  + spatial scope
  + temporal scope
  + uncertainty and transformations
  + policy and sensitivity state
  + review and validation
  + release state
  + correction and rollback lineage
```

A tile, popup, graph edge, search result, model score, dashboard, screenshot, 3D scene, or generated explanation may **carry** a claim. It does not establish the claim by itself.

### Carrier versus authority

| Carrier | Useful for | Authority limit |
|---|---|---|
| Vector or raster layer | Spatial exploration | Must resolve to released evidence and manifest state |
| PMTiles, MVT, COG, or GeoParquet artifact | Efficient delivery and interchange | Derived carrier; not canonical truth |
| Graph or triplet edge | Relationship discovery | Requires evidence-bearing relation support |
| Search or vector index | Retrieval and ranking | Retrieval result is not evidence closure |
| Dashboard or indicator | Analysis and comparison | Must retain method, uncertainty, source role, and release state |
| Story, screenshot, or export | Communication | Must preserve citation, release, time, and correction context |
| AI answer | Plain-language interpretation | Must remain bounded by released evidence and policy |
| 3D or synthetic view | Representation and explanation | Must disclose its reality boundary and derivation |

---

## Authority and dependency direction

Architecture is governed by a dependency direction rather than by whichever file is easiest to change.

```mermaid
flowchart TD
    D["Doctrine and core invariants"] --> A["Accepted ADRs"]

    A --> C["Semantic contracts"]
    A --> S["Machine schemas"]
    A --> P["Policy"]

    C --> T["Fixtures and tests"]
    S --> T
    P --> T

    T --> I["Apps, packages, connectors, pipelines, runtime, tools"]

    I --> R["Receipts, proofs, catalogs, promotion and release records"]
    R --> G["Governed delivery"]
    G --> U["Map, UI, AI, search, exports"]

    U --> X["Correction / withdrawal / rollback"]
```

### Authority by question

| Question | Primary authority |
|---|---|
| What is KFM required to preserve? | Doctrine and accepted ADRs |
| Where does an artifact belong? | Directory Rules, accepted placement ADRs, and current repository evidence |
| What does an object mean? | Semantic contract |
| What fields and constraints does it have? | Machine schema |
| May it be used or exposed? | Policy, rights, sensitivity, source terms, review, and release evidence |
| Is the rule enforceable? | Fixtures, validators, and tests |
| Does the current system behave this way? | Current code, configuration, tests, workflows, artifacts, logs, and runtime evidence |
| Is it publicly released? | Promotion and release records, not file placement |
| How should it be explained? | Documentation that remains subordinate to the authorities above |

### Documentation boundary

Documentation is part of the operating system, but documentation does not substitute for implementation or verification.

When documentation and implementation disagree:

1. preserve the evidence;
2. classify the conflict;
3. determine which authority controls;
4. record drift;
5. correct the appropriate surface through a reviewable change;
6. do not silently rewrite one side to make the conflict disappear.

---

## Responsibility planes

KFM separates concerns so no one component becomes an invisible super-authority.

| Plane | Owns | Must not own |
|---|---|---|
| Source | Source identity, authority role, steward, terms, retrieval metadata, cadence, source-native identifiers | Publication or public-exposure decisions |
| Evidence | `EvidenceRef`, `EvidenceBundle`, citations, support scope, provenance, evidence limitations | UI copy, map styling, or generated interpretation |
| Domain | Observations, entities, assertions, domain vocabulary, spatial and temporal semantics | Public release without policy and release closure |
| Policy | Rights, sensitivity, access, obligations, generalization, delay, allow, deny, restrict, or hold decisions | Canonical factual truth |
| Validation | Contract, schema, geometry, topology, citation, policy, boundary, and integrity checks | Human approval or release authority |
| Catalog and relation | Discovery records, STAC/DCAT/PROV projections, graph or triplet relationships | Sovereign truth or release approval |
| Publication | Promotion decisions, proof closure, release manifests, correction, withdrawal, rollback | Source acquisition or domain interpretation |
| Delivery | Governed APIs, public-safe tiles, catalogs, immutable artifacts, caches | Canonical/internal stores |
| Experience | Map shell, Evidence Drawer, time controls, comparison, review, export, accessible finite outcomes | Evidence, policy, or release authorship |
| AI interpretation | Evidence-bounded summaries, explanations, citation validation, safe action proposals | Source authority, policy approval, release approval, or hidden reasoning as proof |
| Observability | Health, latency, failure, freshness, resource, and audit-safe operational signals | Sensitive payloads or publication decisions |

The producer does not determine the authority home. A pipeline may emit a receipt, proof, catalog record, public artifact, and release candidate; each belongs to its own responsibility family.

---

## Bounded contexts and domain lanes

KFM uses domain lanes as **bounded contexts**: each domain has a vocabulary, object model, source-role model, policy posture, validation burden, and release risk appropriate to its subject.

Examples include:

- hydrology;
- soil;
- fauna;
- flora;
- habitat;
- geology and natural resources;
- atmosphere;
- hazards;
- roads, rail, and trade;
- settlements and infrastructure;
- archaeology;
- agriculture;
- people, DNA, and land.

A domain is not a repository root. It appears as a lane under the roots that own each responsibility.

Conceptually:

```text
docs/domains/<domain>/
contracts/domains/<domain>/
schemas/.../domains/<domain>/
policy/domains/<domain>/
fixtures/.../<domain>/
tests/domains/<domain>/
connectors/<source-family-or-domain>/
pipelines/.../<domain>/
data/<lifecycle>/<domain>/
release/.../<domain>/
```

Exact current paths must be verified before creating or moving files.

### Shared trust kernel

Domains share a governed vocabulary for trust-bearing concerns:

- source identity and source role;
- evidence references and bundles;
- deterministic identity where practical;
- time and geography;
- policy decisions;
- validation reports;
- receipts and proofs;
- runtime outcome envelopes;
- catalog and layer manifests;
- promotion and release records;
- correction and rollback lineage.

The shared kernel should remain small and stable. Domain-specific semantics belong in the domain lane rather than being forced into one generic object.

### Context-map relationships

| Relationship | KFM architectural use |
|---|---|
| Shared kernel | Common trust objects and finite outcomes used across domains |
| Published language | Versioned contracts, schemas, API envelopes, manifests, and reason codes |
| Anticorruption layer | Connectors and adapters that prevent external source models from becoming KFM’s internal model by accident |
| Open-host service | Governed APIs exposing reviewed, finite, public-safe projections |
| Separate ways | Domains remain independent when forced integration would collapse meaning or risk |
| Explicit context map | Cross-domain relation contracts state direction, evidence, scale, time, and owning domain |

### Cross-domain seams

Cross-domain relationships must be explicit and evidence-bearing.

Examples:

- soil parent material may relate to surficial geology without making soil a geology record;
- hydrostratigraphy may inform hydrology without replacing water observations;
- habitat may relate flora and fauna without becoming occurrence authority;
- hazards may consume atmospheric or hydrologic conditions without becoming an official warning authority;
- roads and settlements may relate access, trade, services, and historical change;
- people and land assertions may relate places and records without collapsing identity, title, ownership, privacy, or evidence roles.

A relation should state:

- owning context;
- source and target identity;
- relation type;
- spatial and temporal scope;
- source role;
- evidence reference;
- confidence or uncertainty where material;
- sensitivity and release posture.

---

## Source-role anti-collapse

Sources that describe related subjects may play fundamentally different roles.

| Source role | Architectural meaning |
|---|---|
| Observation | Direct measurement, occurrence, inspection, or source-native record |
| Authoritative interpretation | Reviewed interpretation issued by a qualified authority |
| Regulatory or administrative record | Permit, notice, filing, designation, or administrative status |
| Forecast or advisory | Time-bounded projection or official communication |
| Model or derived surface | Computed interpretation with method and uncertainty |
| Aggregate or index | Summary over underlying records |
| Community report | Potentially useful report requiring provenance and verification |
| Historical source | Time-specific documentary evidence with its own limitations |
| Contextual or corroborative source | Supporting context that does not independently prove the claim |
| Synthetic fixture | Test input that must never be represented as real-world evidence |

Anti-collapse examples:

- a forecast is not an observation;
- a permit does not prove a physical deposit;
- a suitability model is not an occurrence;
- a rendered feature is not an evidence record;
- an AI summary is not a source;
- repeated generated text is not corroboration;
- a catalog entry is not a release;
- a receipt is not proof that the subject is true.

---

## Time architecture

Time is coequal with geography and evidence.

Where material, KFM distinguishes:

| Time dimension | Meaning |
|---|---|
| Observation time | When a measurement or observed event occurred |
| Valid time | When an assertion or condition applies |
| Source time | Time represented or issued by the source |
| Retrieval time | When KFM obtained or checked the source |
| Transaction time | When KFM stored or changed the record |
| Release time | When a governed KFM product became available |
| Correction time | When a correction, withdrawal, or supersession became effective |
| Display time | Time currently selected by the user interface |

Architecture rules:

- current display time must not imply that all sources are current;
- historical records must retain historical geography and definition context;
- forecasts, observations, models, and advisories must remain distinct;
- corrections must preserve prior-state lineage;
- temporal scope must flow through evidence, catalogs, APIs, maps, exports, and AI responses;
- stale support must produce a visible stale, abstain, hold, or error state rather than silent reuse.

---

## Lifecycle and promotion

The lifecycle is a governance sequence:

```text
SOURCE EDGE
  -> RAW
  -> WORK or QUARANTINE
  -> PROCESSED
  -> CATALOG / TRIPLET
  -> PUBLISHED
```

### Lifecycle stages

| Stage | Purpose | Public posture |
|---|---|---|
| Source edge / pre-RAW | Evaluate a source event before admission | Internal |
| RAW | Preserve source bytes or immutable references with source identity and retrieval evidence | Never an ordinary public path |
| WORK | Normalize, map, analyze, compare, and validate candidates | Internal |
| QUARANTINE | Hold malformed, unresolved, conflicting, restricted, or unsafe material | Denied |
| PROCESSED | Store validated domain products | Not public by default |
| CATALOG / TRIPLET | Emit governed discovery and relationship projections | Downstream and release-aware |
| PUBLISHED | Serve reviewed, public-safe released products | Governed public or semi-public delivery |

QUARANTINE is a valid fail-closed outcome, not an embarrassment to hide.

### Promotion

Promotion is a decision against evidence, not a move between folders.

```text
candidate identity
  + pinned source and inputs
  + contracts and schemas
  + validation results
  + policy and sensitivity decision
  + provenance and integrity
  + review state
  + proof and catalog closure
  + release manifest
  + correction path
  + rollback target
  -> governed promotion outcome
```

A promotion attempt may produce:

- pass or approval;
- hold;
- deny;
- abstain;
- error.

A file placed under a published-looking path without promotion closure does not become a governed release.

---

## Trust membrane

Ordinary public and semi-public clients should cross one governed boundary:

```text
released public-safe artifacts
  + EvidenceBundle resolution
  + policy and sensitivity evaluation
  + review and release state
    -> governed API
    -> finite response envelope
    -> Explorer Web, map, Evidence Drawer, Focus Mode, export, or approved client
```

Direct public access is denied to:

- RAW;
- WORK;
- QUARANTINE;
- unpublished candidates;
- canonical/internal stores;
- steward-only evidence;
- proof internals;
- unrestricted graph or vector stores;
- runtime model adapters;
- private source payloads;
- internal filesystem or database paths.

### Finite public outcomes

| Outcome | Meaning |
|---|---|
| `ANSWER` | Released, evidence-supported, policy-safe response |
| `ABSTAIN` | Evidence is missing, stale, conflicting, or outside supported scope |
| `DENY` | Rights, sensitivity, role, release state, or exposure risk blocks the response |
| `ERROR` | A validator, resolver, policy service, adapter, or runtime failed safely |

Internal validators and review workflows may also use outcomes such as `PASS`, `FAIL`, `HOLD`, or `REVIEW_REQUIRED`. Those internal states must not be silently converted into public `ANSWER`.

---

## Shared object families

The following families recur across KFM architecture. Exact canonical names, fields, versions, and homes must be read from the current contracts, schemas, ADRs, and repository evidence.

| Family | Architectural role | Authority boundary |
|---|---|---|
| `SourceDescriptor` | Source identity, role, steward, rights, cadence, access, citation, sensitivity | Does not authorize release by itself |
| Source activation decision | Admit, restrict, quarantine, or deny a source | Does not establish source claims as true |
| `EvidenceRef` | Stable pointer from a claim or artifact to support | Must resolve or produce a finite negative state |
| `EvidenceBundle` | Resolved source roles, citations, provenance, scope, and limitations | Outranks generated language |
| Domain observation or assertion | Domain-specific fact, observation, interpretation, or relationship | Must preserve source role, time, and domain meaning |
| `PolicyDecision` | Allow, deny, restrict, redact, generalize, delay, or impose obligations | Does not create factual truth |
| Validation report | Machine-checkable conformance result | Does not replace human review or release |
| Run, transform, or AI receipt | Process memory: what ran, inputs, tools, outputs, failures | A receipt is not proof or release |
| Proof object or proof pack | Independently checkable support for a declared condition | Remains distinct from receipts and catalogs |
| Runtime or decision envelope | Exactly one finite outward outcome with safe reason and support references | Does not expose internal stores |
| Layer, tile, style, or artifact manifest | Identity, dependencies, digests, release linkage, rendering information | Renderer metadata is not evidence authority |
| Catalog record | Discovery and interoperability projection | Catalog presence is not publication |
| Promotion decision or receipt | Auditable lifecycle transition result | Cannot be self-approved by its producer |
| `ReleaseManifest` | Released artifact set, versions, digests, dependencies, scope, rollback | Does not replace evidence or policy |
| Correction or withdrawal notice | Effective correction, withdrawal, supersession, or revocation | Preserves prior lineage |
| Rollback record | Prior-state target and recovery instructions | Must be realistic and testable |

Similar names do not justify collapsing responsibilities:

```text
receipt != proof
proof != catalog
catalog != release
release != evidence
rendering != publication
generation != approval
```

---

## Data and storage architecture

KFM distinguishes the **logical authority home** from the physical storage mechanism.

A governed object may be physically stored in:

- Git;
- a relational or spatial database;
- object storage;
- a catalog service;
- a package or container registry;
- a CI artifact store;
- an external archival system.

Physical storage does not change its KFM responsibility.

### Canonical and derived state

| State | Examples | Rule |
|---|---|---|
| Canonical evidence | Source captures, source-native records, evidence bundles | Preserve identity, provenance, and correction lineage |
| Canonical domain state | Reviewed observations, assertions, relationships | Domain contract controls meaning |
| Derived analytical state | Models, scores, summaries, crosswalks, generalizations | Must remain visibly derived |
| Delivery state | Tiles, PMTiles, COGs, GeoParquet, API payloads, caches | Rebuildable from released upstream state |
| Experience state | Browser selection, camera, filters, display preferences | Never promoted into truth |
| Generated interpretation | AI answers, narratives, labels, suggested actions | Evidence-subordinate and receipt-aware |

### Deterministic identity

Where practical, identity should be derived from stable source-native IDs, governed namespace rules, canonical serialization, content hashes, specification hashes, geometry hashes, release IDs, or other reviewable methods.

A URL alone is not sufficient identity.

Identity should support:

- repeatable ingestion;
- duplicate suppression;
- version comparison;
- source replacement detection;
- replay;
- correction;
- supersession;
- rollback;
- cache invalidation.

Hashing proves byte or canonical-form identity. It does not prove factual correctness, rights clearance, policy approval, or release status.

---

## Repository architecture

KFM uses responsibility roots rather than topic roots.

| Responsibility | Owning root |
|---|---|
| Human-facing doctrine, architecture, ADRs, domain guidance, runbooks | `docs/` |
| Machine governance projections and registers | `control_plane/` |
| Semantic meaning | `contracts/` |
| Machine-checkable shape | `schemas/` |
| Allow, deny, restrict, redact, delay, or hold rules | `policy/` |
| Deterministic examples and conformance proof | `fixtures/` and `tests/` |
| Source acquisition and admission edges | `connectors/` |
| Repeatable transformations and orchestration | `pipelines/` and `pipeline_specs/` |
| Reusable implementation | `packages/` |
| Deployable applications | `apps/` |
| Bounded runtime adapters | `runtime/` |
| Lifecycle, evidence, receipts, proofs, catalogs, registries, and published instances | `data/` |
| Release, correction, withdrawal, and rollback decisions | `release/` |
| Validation, generation, build, release-support, and operator tooling | `tools/` |
| Small bounded operational wrappers | `scripts/` |
| Deployment and exposure infrastructure | `infra/` |
| Non-secret configuration | `configs/` |
| Versioned migrations and reversal definitions | `migrations/` |

See [Repository Map](Repository-Map.md) and the current [Directory Rules](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/directory-rules.md) before creating, moving, renaming, or deleting repository paths.

---

## Delivery, map, UI, and AI

The delivery plane translates released KFM state into public-safe, inspectable experiences.

### Delivery surfaces

- governed API envelopes;
- released vector and raster layers;
- immutable public-safe artifacts;
- catalog projections;
- Evidence Drawer payloads;
- accessible map and time controls;
- citation-preserving exports;
- bounded Focus Mode answers;
- safe diagnostics.

### MapLibre boundary

MapLibre may render released artifacts and expose interaction context. It must not become:

- a canonical store;
- a source registry;
- a policy engine;
- a citation authority;
- a review authority;
- a release authority;
- an AI authority.

A selected map feature is a candidate for governed resolution, not a self-proving claim.

### Evidence Drawer

The Evidence Drawer should expose:

- claim, feature, layer, and release identity;
- finite outcome and reason code;
- source role and evidence summary;
- spatial and temporal scope;
- citations and limitations;
- uncertainty and transformations;
- rights, sensitivity, and policy state;
- review and release state;
- stale, corrected, superseded, withdrawn, or revoked state;
- correction and rollback lineage.

Denied and error states must not leak blocked content through payloads, the DOM, logs, or diagnostics.

### Governed AI

AI may:

- retrieve released evidence;
- explain bounded map context;
- compare approved evidence;
- summarize limitations;
- identify missing support;
- propose safe UI actions;
- return citations and finite outcomes.

AI must not:

- decide source authority;
- grant rights or consent;
- approve sensitivity changes;
- invent evidence;
- approve policy or release;
- expose private reasoning as proof;
- call internal model runtimes directly from public clients;
- answer when evidence or policy requires abstention or denial.

Read [Map, UI, and AI](Map-UI-and-AI.md) for the detailed interaction architecture.

---

## Correction, withdrawal, and rollback

Correction is part of the architecture, not an afterthought.

```mermaid
flowchart LR
    A["Released claim or artifact"] --> B["Defect, new evidence, source revision, policy change, or incident"]
    B --> C["Impact analysis"]
    C --> D["Correction / withdrawal / supersession decision"]
    D --> E["Rebuild governed derivatives"]
    E --> F["New release or rollback"]
    F --> G["API, map, search, catalog, export, AI, and cache propagation"]
```

A correction should preserve:

- prior identity;
- prior content digest;
- reason for correction;
- affected evidence and claims;
- effective time;
- supersession or withdrawal links;
- reviewer and decision state;
- affected releases and public carriers;
- cache and index invalidation;
- rollback target;
- replay evidence.

Silent replacement hides the knowledge history and makes correction unverifiable.

### Recompile discipline

Derived artifacts may be recompiled only from governed inputs and decisions.

A recompile should record:

- exact input identities;
- compiler or pipeline version;
- contract and schema versions;
- policy version;
- output identities and hashes;
- differences from the prior state;
- validation result;
- release target;
- rollback target.

The query-save-recompile loop may propose improvements. It cannot approve or publish itself.

---

## Security, rights, and sensitivity

KFM defaults to fail-closed behavior when the consequence of exposure is unclear.

Higher-risk areas include:

- rare species and rare plants;
- archaeology and sacred or cultural locations;
- living-person information;
- genealogy and private family records;
- DNA and genomic information;
- critical infrastructure;
- private wells and facilities;
- private land, title, and access information;
- source material with unclear redistribution rights;
- precision that could enable harm.

Permitted controls may include:

- quarantine;
- redaction;
- coordinate generalization;
- aggregation;
- field removal;
- delayed release;
- staged access;
- role-gated projections;
- minimum-count thresholds;
- steward review;
- denial.

Sensitive transformations should happen before ordinary client delivery. Hiding a field or feature only through browser styling is not a sufficient security boundary if the sensitive value has already been delivered.

Public and semi-public errors should not expose:

- internal paths;
- credentials;
- signed URLs;
- stack traces;
- restricted values;
- hidden prompts;
- model internals;
- detailed rules that help locate protected material.

Read [Security and Sensitivity](Security-and-Sensitivity.md).

---

## Observability and system health

Observability should reveal system health without exposing protected information.

Useful architecture-level health signals include:

| Area | Example signal |
|---|---|
| Source | Freshness, retrieval failure, source drift, terms revalidation due |
| Evidence | Resolution success, missing references, citation failure, evidence conflict |
| Policy | Deny/hold counts, rule version, unresolved obligations |
| Validation | Schema, geometry, topology, integrity, boundary, and negative-test results |
| Pipeline | Run identity, duration, retry, partial outcome, quarantine rate |
| Catalog | Missing distribution, broken provenance link, stale release reference |
| Release | Gate outcomes, proof closure, rollback readiness, correction propagation |
| API | Outcome counts, latency, safe error rate, envelope validation |
| UI | Evidence Drawer resolution, no-leak checks, accessibility regressions |
| AI | `ANSWER`/`ABSTAIN`/`DENY`/`ERROR` ratios, citation validation, policy postcheck |
| Security | Unauthorized access attempts, sensitive-data detection, dependency findings |
| Correction | Time to identify, decide, rebuild, purge, and republish |

Telemetry remains process evidence. It does not become domain truth or publication authority.

---

## Architecture decisions and change discipline

A material architecture change should identify:

- the current problem;
- governing doctrine and accepted decisions;
- exact affected responsibility roots;
- object families affected;
- lifecycle impact;
- trust-membrane impact;
- compatibility impact;
- source, rights, sensitivity, and public consequences;
- migration path;
- validation;
- correction and rollback;
- documentation impact.

### ADR triggers

An ADR or equivalent accepted decision is normally required when a change:

- creates or retires a responsibility root;
- changes canonical ownership;
- changes lifecycle meaning;
- creates a parallel schema, contract, policy, source, registry, proof, release, or publication home;
- changes the public trust membrane;
- changes the finite-outcome vocabulary;
- changes release authority;
- changes a sensitive-data default;
- introduces a second competing renderer or public API authority;
- changes a stable object-family meaning or compatibility guarantee.

A proposed ADR cannot authorize dependent structural changes until it is accepted.

---

## Architecture acceptance

A feature is not architecturally complete merely because code compiles or the UI renders.

### Core acceptance questions

- [ ] Is the artifact in the correct responsibility root?
- [ ] Is its bounded context and owning domain explicit?
- [ ] Are semantic meaning, machine shape, policy, fixtures, and tests separated?
- [ ] Is source role explicit?
- [ ] Does every consequential claim resolve to evidence or return a finite negative outcome?
- [ ] Are spatial and temporal scopes explicit?
- [ ] Are rights, sensitivity, access, and release state evaluated?
- [ ] Are RAW, WORK, QUARANTINE, candidate, canonical, and restricted stores outside the ordinary public path?
- [ ] Are derived layers visibly derived?
- [ ] Is promotion represented as a governed decision rather than a file operation?
- [ ] Are receipts, proofs, catalogs, and release records kept distinct?
- [ ] Are denied and error states safe from leakage?
- [ ] Does the map remain downstream of trust?
- [ ] Does AI remain evidence-subordinate and server-governed?
- [ ] Are corrections and prior-state lineage preserved?
- [ ] Is rollback realistic?
- [ ] Do tests exercise positive, malformed, missing, stale, denied, conflicted, and error cases?
- [ ] Does documentation accurately describe both implemented behavior and remaining uncertainty?

### Validation evidence

Record:

| Field | Required record |
|---|---|
| Revision | Exact branch and commit |
| Scope | Exact changed paths and object families |
| Authority | Doctrine, ADRs, Directory Rules, and local root contracts consulted |
| Commands | Exact validation commands |
| Positive cases | Expected successful behavior |
| Negative cases | Expected abstain, deny, hold, or error behavior |
| Hosted checks | Exact-current-head conclusions |
| Artifacts | Receipts, reports, proofs, or generated outputs |
| Limitations | What was not tested or proven |
| Rollback | Revert, migration reversal, prior release, or correction path |

---

## Architecture anti-patterns

Avoid:

1. **Renderer as truth**  
   Treating feature properties, pixels, popups, layers, or 3D scenes as evidence authority.

2. **Direct public store access**  
   Letting clients read RAW, WORK, QUARANTINE, canonical, restricted, or model-runtime stores.

3. **Generation as approval**  
   Allowing AI, a watcher, a pipeline, a test, or a merged pull request to approve its own output.

4. **File-move promotion**  
   Treating placement under a published-looking path as release.

5. **Parallel authority**  
   Creating competing homes for contracts, schemas, policy, source identity, registries, receipts, proofs, catalogs, or releases.

6. **Source-role collapse**  
   Treating observations, models, forecasts, regulatory records, community reports, and interpretations as interchangeable.

7. **Time collapse**  
   Replacing observation, valid, source, retrieval, release, and correction time with one ambiguous date.

8. **Client-side geoprivacy**  
   Delivering sensitive geometry and merely hiding it through style or UI logic.

9. **Receipt/proof/release collapse**  
   Treating process memory, validation evidence, catalog discovery, and release authority as one object.

10. **Silent correction**  
    Replacing records without correction, supersession, withdrawal, or prior-state lineage.

11. **Graph or index sovereignty**  
    Treating relationship projections, search results, embeddings, or vector similarity as root truth.

12. **Architecture-by-documentation**  
    Describing routes, services, contracts, tests, or deployments as current without repository and runtime evidence.

13. **Unbounded shared model**  
    Forcing all domains into one generic schema and erasing domain vocabulary, source roles, and risk differences.

14. **Polish before trust**  
    Prioritizing UI, dashboards, 3D, or generated explanations ahead of evidence, policy, validation, correction, and rollback.

---

## Current implementation posture

This page describes KFM’s governing architecture and target operating model. It does not assert that every named object, route, schema, workflow, service, layer, UI surface, or deployment is currently implemented.

Before relying on a current-behavior claim, inspect:

- the exact current `main` revision;
- accepted and unsuperseded ADRs;
- contracts and schemas;
- policy bundles;
- fixtures and tests;
- application and package READMEs;
- workflow definitions and exact-head results;
- generated receipts and artifacts;
- release and correction records;
- runtime logs, dashboards, and deployed behavior where applicable.

Use [Project Status](Project-Status.md) for the evidence-bounded implementation snapshot.

---

## Related wiki pages

- [Home](Home.md)
- [Project Status](Project-Status.md)
- [Repository Map](Repository-Map.md)
- [Governance and Evidence](Governance-and-Evidence.md)
- [Data Lifecycle](Data-Lifecycle.md)
- [Domains](Domains.md)
- [Map, UI, and AI](Map-UI-and-AI.md)
- [Security and Sensitivity](Security-and-Sensitivity.md)
- [Development and Validation](Development-and-Validation.md)
- [Contributing](Contributing.md)
- [Glossary](Glossary.md)

## Canonical repository references

- [Repository entry point](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/README.md)
- [Architecture index](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/architecture/README.md)
- [Doctrine index](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/README.md)
- [Lifecycle Law](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/lifecycle-law.md)
- [Trust Membrane](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/trust-membrane.md)
- [Evidence First](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/evidence-first.md)
- [Derived Stays Derived](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/derived-stays-derived.md)
- [Corrections First Class](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/corrections-first-class.md)
- [Directory Rules](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/directory-rules.md)
- [ADRs](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/adr)
- [Governed API architecture](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/architecture/governed-api.md)
- [MapLibre architecture](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/architecture/maplibre.md)
- [Explorer Web](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/explorer-web/README.md)
- [Governed API](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/governed-api/README.md)
- [Contracts](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/contracts)
- [Schemas](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/schemas)
- [Policy](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/policy)
- [Tests](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/tests)
- [Release records](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/release)