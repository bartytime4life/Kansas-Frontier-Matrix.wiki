<!--
KFM_WIKI_SOURCE
page_id: Map-UI-and-AI
title: Map, UI, and AI
status: public orientation source; source-managed
updated: 2026-08-07
authority: orientation-only; canonical repository evidence, adopted KFM doctrine, accepted ADRs, contracts, schemas, policy, tests, release records, and runtime evidence outrank this page
source_path: docs/wiki/Map-UI-and-AI.md
publication_effect: documentation only; no KFM data, policy, release, deployment, or source-activation effect
-->

# Map, UI, and AI

> **One-line rule:** MapLibre, the KFM user interface, and governed AI make released evidence usable; they do not create truth, grant policy approval, or publish data.

Kansas Frontier Matrix is **map-first**, but the renderer is downstream of the evidence, policy, validation, review, and release system. A feature appearing on a map does not make it authoritative. A fluent AI answer does not make it supported. Every consequential public interaction must remain traceable to released, policy-safe evidence.

> [!IMPORTANT]
> This wiki page is an orientation surface. Current repository files, accepted doctrine and ADRs, contracts, schemas, policy, fixtures, tests, workflow results, emitted artifacts, release records, and runtime evidence outrank this page.

## Quick navigation

[Operating model](#operating-model) ·
[Finite outcomes](#finite-public-outcomes) ·
[MapLibre boundary](#maplibre-renderer-boundary) ·
[Explorer shell](#map-first-explorer-shell) ·
[Time](#time-aware-interaction) ·
[Evidence Drawer](#evidence-drawer) ·
[Focus Mode](#focus-mode-and-governed-ai) ·
[3D](#3d-terrain-and-synthetic-views) ·
[Security](#security-rights-and-sensitivity) ·
[Accessibility](#accessibility) ·
[Validation](#acceptance-and-validation)

---

## Operating model

The public experience should make evidence, time, policy, release state, uncertainty, stale state, correction, and rollback visible at the point where a user sees or asks about a claim.

```mermaid
flowchart LR
    A["Released public-safe layer or artifact"]
        --> B["MapLibre renderer"]

    B --> C["User selects a feature, place, layer, or time"]
    C --> D["Governed API"]

    D --> E["Resolve EvidenceRef to EvidenceBundle"]
    E --> F["Apply policy, sensitivity, review, and release checks"]

    F --> G{"ANSWER / ABSTAIN / DENY / ERROR"}

    G --> H["Evidence Drawer"]
    G --> I["Bounded Focus Mode"]
    G --> J["Safe negative state"]

    H --> K["Citation, scope, release, and correction details"]
    I --> K
```

The expected interaction path is:

```text
released artifact
  -> rendered candidate
  -> selected stable identity
  -> governed API request
  -> EvidenceRef resolution
  -> EvidenceBundle
  -> policy and sensitivity evaluation
  -> review and release-state evaluation
  -> finite response
  -> Evidence Drawer, Focus Mode, review, or export
```

If a popup, drawer, export, or AI answer treats raw feature properties, rendered pixels, an index hit, or direct model output as evidence authority, the trust membrane has been bypassed.

---

## Responsibility layers

| Layer | Owns | Must not own |
|---|---|---|
| Canonical evidence | Source identity, source role, `EvidenceRef`, `EvidenceBundle`, spatial and temporal scope, rights, sensitivity, correction lineage | Map rendering, UI styling, browser state, AI prose |
| Processing and publication | Validation, transformations, redaction/generalization, catalog closure, promotion decisions, proofs, release manifests, rollback targets | Browser-local policy decisions |
| Delivery | Governed APIs, released layers, styles, tiles, PMTiles, COGs, catalogs, public-safe payloads | RAW, WORK, QUARANTINE, unpublished candidates, canonical internal stores |
| Map runtime | Camera, viewport, selected feature, visible layer, time position, feature emphasis, renderer diagnostics | Truth, rights, sensitivity, review, release, citation validity |
| UI trust layer | Persistent shell, Evidence Drawer, timeline, layer catalog, review/export surfaces, visible negative states | Hidden publication shortcuts or direct internal-store access |
| AI interpretation | Evidence-bounded explanation, citation validation, finite outcomes, safe proposed map actions | Source authority, policy approval, release approval, hidden reasoning as proof |

These boundaries should remain visible in code, contracts, tests, documentation, and runtime behavior.

---

## Finite public outcomes

Trust-bearing UI and AI surfaces should converge on four outward states:

| Outcome | Meaning | Expected UI behavior |
|---|---|---|
| `ANSWER` | Released, policy-safe, evidence-supported response is available | Display the bounded answer with citations, scope, release state, and limitations |
| `ABSTAIN` | Evidence is missing, stale, conflicting, unresolved, or outside supported scope | Explain what support is absent and offer a narrower safe scope where appropriate |
| `DENY` | Rights, sensitivity, access role, release state, or harmful-exposure risk blocks the response | Show a safe reason category without leaking blocked content |
| `ERROR` | A resolver, validator, policy service, adapter, catalog, or runtime failed safely | Show a recoverable error state and an audit/reference identifier where appropriate |

Negative states are first-class product behavior. The interface must not convert an abstention, denial, timeout, missing citation, or policy failure into a guessed answer.

> [!CAUTION]
> Internal workflows may also use outcomes such as `HOLD`, `REVIEW_REQUIRED`, or `QUARANTINE`. Those internal states must not be silently presented to the public as `ANSWER`.

---

## MapLibre renderer boundary

MapLibre is the primary disciplined map renderer and interaction runtime for the KFM browser experience. It is a downstream carrier of released evidence.

### MapLibre may

- render released public-safe vector, raster, terrain, and derived map artifacts;
- load styles, sources, layers, sprites, glyphs, TileJSON, PMTiles, and other reviewed delivery products;
- expose camera, viewport, zoom, pitch, bearing, projection, time, layer, and selected-feature context;
- support feature emphasis, hover, selection, comparison, filtering, and non-authoritative presentation state;
- route stable feature, layer, release, and evidence identifiers to governed services;
- support public-safe terrain, extrusions, point clouds, and conditional 3D views;
- emit bounded runtime, resource, and performance diagnostics;
- provide map context for Evidence Drawer, review, export, and Focus Mode requests.

### MapLibre must not

- read RAW, WORK, QUARANTINE, unpublished candidate, proof-internal, steward-only, or direct model stores;
- decide whether a source or claim is true;
- decide rights, sensitivity, consent, review, promotion, release, correction, or citation validity;
- treat feature properties, layer visibility, rendered pixels, styles, popups, screenshots, or browser caches as evidence authority;
- hide sensitive values only through styling when those values remain present in the delivered payload;
- publish a layer merely because it renders successfully;
- call a language model directly from the public browser;
- turn a renderer error into permissive fallback behavior.

### Carrier rule

The following remain downstream carriers:

- MVT and other vector tiles;
- PMTiles archives;
- COG and other raster products;
- GeoParquet exports;
- style JSON;
- terrain models;
- 3D tiles and point clouds;
- graph projections;
- search indexes;
- dashboards;
- screenshots and stories;
- AI-generated summaries.

Each carrier should resolve to the evidence, manifest, policy, release, and correction state that governs it.

---

## Map-first Explorer shell

The KFM map-first shell should organize the experience around one persistent spatial context rather than a collection of disconnected dashboards.

### Core surfaces

| Surface | Purpose |
|---|---|
| Map canvas | Display released, public-safe spatial carriers |
| Layer catalog | Discover layers together with source role, time, release, and sensitivity posture |
| Time controls | Move through observation, valid, release, and correction time where supported |
| Selection state | Identify the selected feature, place, claim, layer, release, and time context |
| Evidence Drawer | Inspect sources, citations, limitations, policy, release, and correction state |
| Focus Mode | Ask bounded questions over the current released map context |
| Compare view | Compare approved layers, times, definitions, releases, or interpretations |
| Review surface | Support authorized review without exposing internal material to ordinary clients |
| Export surface | Produce citation-preserving, release-bound public-safe outputs |
| Status center | Show stale, degraded, denied, abstained, corrected, or withdrawn conditions |

The current implementation must always be checked from the repository and runtime evidence before these surfaces are described as complete or deployed.

Canonical repository entry points:

- [Explorer Web README](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/explorer-web/README.md)
- [Governed API README](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/governed-api/README.md)
- [MapLibre architecture](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/architecture/maplibre.md)

---

## Interaction contract

A selected map feature is a **candidate for governed resolution**, not a self-proving record.

A selection request should carry only the context needed to resolve the claim safely:

```text
selection identity
layer identity
release identity
map viewport
requested time
selected geography
requested operation
client capability
access role or public profile
```

The client should receive a finite governed response rather than an unrestricted source record.

Conceptual response shape:

```json
{
  "outcome": "ANSWER",
  "reason_code": "RELEASED_EVIDENCE_AVAILABLE",
  "claim_id": "stable-claim-id",
  "feature_id": "stable-feature-id",
  "release_id": "stable-release-id",
  "evidence_bundle_id": "stable-evidence-bundle-id",
  "policy_decision_id": "stable-policy-decision-id",
  "citations": [],
  "limitations": [],
  "correction_state": "current"
}
```

Field names remain subject to the current accepted contracts and schemas. This example explains the boundary; it does not establish a canonical DTO.

---

## Time-aware interaction

Time is coequal with place and evidence.

Where material, the interface should distinguish:

| Time field | Meaning |
|---|---|
| Observation time | When a measurement or observation occurred |
| Valid time | When a condition or assertion applies |
| Source time | Time represented by the source |
| Retrieval time | When KFM obtained or checked the source |
| Release time | When the governed KFM product was released |
| Correction time | When a correction, withdrawal, or supersession took effect |
| Display time | Time currently selected in the user interface |

The UI should not collapse these into a single date.

### Time rules

- A layer must disclose the time semantics it supports.
- Layers compared together should expose incompatible time meanings.
- Stale state must remain visible.
- Corrected or superseded states must not silently disappear.
- A current map view must not imply that every source is current.
- Forecasts, observations, models, and historical reconstructions must remain visibly distinct.
- Time filtering must not bypass release, sensitivity, or evidence checks.

---

## Evidence Drawer

The Evidence Drawer is the primary trust-inspection surface for a selected feature, claim, layer, or answer.

### Minimum content

At a level appropriate to the claim, the drawer should expose:

- stable claim or selected-feature identity;
- layer and release identity;
- current finite outcome and reason code;
- source role and source authority class;
- evidence summary and `EvidenceBundle` reference;
- citations and source locators suitable for the user’s access level;
- spatial scope and geometry limitations;
- temporal scope and freshness;
- processing, aggregation, redaction, or generalization notices;
- uncertainty and confidence limitations;
- rights and sensitivity posture;
- policy decision summary;
- review and release state;
- stale, corrected, superseded, withdrawn, or revoked state;
- correction and rollback lineage;
- safe links to related public documentation or catalog records.

### Negative-state behavior

For `ABSTAIN`, `DENY`, or `ERROR`, the drawer should show:

- the finite outcome;
- a stable public-safe reason code;
- a bounded explanation;
- whether retry, narrower scope, later review, or official-source consultation is appropriate;
- an audit or support reference when safe.

It must not expose:

- blocked field values;
- hidden exact coordinates;
- private source excerpts;
- internal storage paths;
- stack traces;
- credentials or signed URLs;
- steward-only policy logic;
- hidden prompts;
- private reasoning;
- content that was denied elsewhere in the response.

### Accessibility behavior

The drawer should:

- open from keyboard as well as pointer interaction;
- move focus to a labeled region;
- provide a reliable close action;
- close with `Escape` where appropriate;
- restore focus to the initiating control;
- expose headings, landmarks, lists, tables, and status messages semantically;
- announce outcome changes without excessive interruption.

---

## Focus Mode and governed AI

Focus Mode is a bounded interpretation surface over the current released map context. It is not a general-purpose unrestricted chatbot and not a public model endpoint.

### Focus Mode may

- answer questions over the current released place, layer, time, and selection context;
- compare released evidence across approved domains;
- explain a map feature in plain language;
- identify evidence gaps and return `ABSTAIN`;
- summarize uncertainty, source roles, and limitations;
- propose safe map actions such as zoom, highlight, compare, or open Evidence Drawer;
- return citations and evidence references;
- create an auditable AI-operation receipt where the governing contract requires one.

### Focus Mode must not

- call a model directly from browser code;
- treat retrieval hits, vector similarity, graph proximity, or search ranking as evidence closure;
- invent citations or imply access to hidden evidence;
- decide rights, sensitivity, policy, review, release, or correction;
- reveal private reasoning or hidden prompts;
- answer beyond the released evidence scope;
- expose denied or restricted content through summaries;
- convert model confidence into factual authority;
- make map mutations that imply release, approval, or publication.

### Governed AI path

```mermaid
flowchart TD
    A["Map or question context"]
        --> B["Governed API"]

    B --> C["Resolve released EvidenceBundle"]
    C --> D["Policy and sensitivity precheck"]

    D --> E{"Allowed?"}

    E -- "No" --> F["DENY or ABSTAIN"]
    E -- "Yes" --> G["Provider-neutral AI adapter"]

    G --> H["Citation validation"]
    H --> I["Policy and leakage postcheck"]

    I --> J{"Valid?"}
    J -- "No" --> K["ABSTAIN / DENY / ERROR"]
    J -- "Yes" --> L["ANSWER + citations + receipt reference"]
```

Conceptual sequence:

```text
bounded question
  -> map context
  -> governed API
  -> released evidence retrieval
  -> EvidenceRef resolution
  -> policy precheck
  -> provider-neutral model adapter
  -> citation validation
  -> policy and leakage postcheck
  -> ANSWER / ABSTAIN / DENY / ERROR
  -> AIReceipt reference where applicable
```

Contract names such as `MapContextEnvelope`, `DecisionEnvelope`, `RuntimeResponseEnvelope`, and `AIReceipt` remain subject to the current accepted repository contracts and schemas.

---

## Trust-visible UI states

The UI should communicate trust state through words, structure, and accessible status—not color alone.

Useful visible states include:

| State | Meaning |
|---|---|
| Released | Governed public or semi-public release is active |
| Candidate | Internal or review candidate; not an ordinary public surface |
| Stale | Source or product freshness threshold has been exceeded |
| Corrected | A correction changed the effective state |
| Superseded | A later record or release replaces this one |
| Withdrawn | The product or claim is no longer active |
| Generalized | Spatial or attribute precision was intentionally reduced |
| Restricted | Access is limited by policy or role |
| Evidence incomplete | Claim cannot currently support an answer |
| Degraded | A dependency failed but the system remained fail-closed |

Badges, icons, and colors may reinforce these states, but the textual meaning and evidence link must remain available.

---

## Layer catalog

A layer catalog entry should help a user decide whether a layer is fit for the intended use.

Recommended public fields include:

- layer title and stable ID;
- domain and thematic category;
- source role;
- geographic extent and supported scale;
- temporal extent and freshness;
- release ID and release date;
- evidence availability;
- uncertainty or model-derived status;
- sensitivity/generalization notice;
- update cadence;
- usage limitations;
- correction state;
- public-safe attribution;
- related catalog or Evidence Drawer link.

The layer catalog is a discovery surface. It is not a substitute for evidence, proof, policy, or release authority.

---

## Sensitive geometry and client delivery

Sensitive information must be transformed before it reaches ordinary clients.

Examples include:

- rare-species and rare-plant occurrences;
- archaeology and sacred or cultural locations;
- living-person and family information;
- DNA and genomic information;
- critical infrastructure;
- private wells, facilities, parcels, or access routes;
- private-land and disputed-title information;
- locations where precision would increase harm.

Permitted transformations may include:

- coordinate generalization;
- aggregation;
- field removal;
- categorical replacement;
- delayed release;
- minimum-count thresholds;
- role-gated projections;
- redacted evidence summaries;
- public-safe derived geometry.

> [!WARNING]
> A style filter, hidden layer, disabled popup, or client-side field deletion is not a sufficient security boundary when sensitive data has already been delivered to the browser.

Read [Security and Sensitivity](Security-and-Sensitivity.md) for the broader public-safety posture.

---

## 3D, terrain, and synthetic views

Terrain, hillshade, extrusions, point clouds, 3D tiles, glTF assets, reconstructions, digital-twin views, and synthetic scenes remain conditional downstream carriers.

A 3D or synthetic view should have:

- the same evidence and release basis as its 2D counterpart;
- an explicit representation type;
- a layer, terrain, scene, or asset manifest;
- source and processing provenance;
- scale and time semantics;
- sensitivity transformations;
- uncertainty and completeness notes;
- a reality-boundary statement;
- correction and rollback support;
- governed dependency records for renderer plugins or external libraries.

### Reality-boundary rule

The interface must distinguish:

- observation;
- interpreted surface;
- modeled surface;
- reconstruction;
- simulation;
- generalized public view;
- illustrative or synthetic scene.

A reconstruction is not an observation. A terrain mesh is not source elevation evidence by itself. A 3D scene does not become more authoritative because it appears realistic.

### Evidence-parity rule

Switching from 2D to 3D must not silently change:

- the selected release;
- the time slice;
- the feature set;
- the evidence set;
- policy filters;
- sensitivity transformations;
- correction state.

---

## Review and export surfaces

### Review

Authorized review surfaces may expose additional information, but they must remain role-gated, audited, and separate from the normal public path.

Review actions should record:

- reviewer identity or role;
- scope;
- evidence inspected;
- policy and sensitivity considerations;
- decision;
- timestamp;
- effective release or correction target;
- conflicts and unresolved questions.

### Export

Exports should preserve enough context to remain inspectable outside the application:

- title and description;
- stable claim, feature, layer, and release IDs;
- selected geography and time;
- citations;
- attribution;
- policy or generalization notice;
- correction state;
- generation time;
- artifact digest where appropriate;
- link back to the current governed record.

A screenshot without release and citation context is a presentation artifact, not a durable KFM claim.

---

## Security, rights, and sensitivity

The map/UI/AI boundary should follow these defaults:

- no direct browser access to canonical or internal stores;
- no public access to RAW, WORK, QUARANTINE, or unpublished candidates;
- no direct browser-to-model path;
- no credentials or sensitive signed URLs in client code;
- least-privilege service access;
- explicit CORS and content-security policy;
- safe error envelopes without stack traces or blocked data;
- policy checks before and after AI interpretation;
- server-side redaction and generalization;
- audit references for consequential denials and errors;
- correction and cache-purge paths for public artifacts;
- fail-closed behavior when rights, source terms, sensitivity, or release state are unclear.

A successful render, API call, build, test, workflow, or AI completion does not establish rights clearance, policy approval, release, or publication.

---

## Accessibility

Trust is not visible when a user cannot access the interface.

The KFM shell should support:

- complete keyboard operation;
- visible focus;
- semantic landmarks and headings;
- accessible layer and time controls;
- descriptive control labels;
- screen-reader status announcements;
- non-color-only trust indicators;
- sufficient contrast;
- reduced-motion behavior;
- text or table alternatives for important map content;
- clear error, denial, and abstention messages;
- focus restoration after dialogs and drawers close;
- touch targets suitable for mobile and assistive use.

Map interactions that cannot be reproduced through an accessible list, search, table, or detail view should be treated as an accessibility gap.

---

## Performance and observability

Performance matters because slow or unstable trust surfaces encourage unsafe shortcuts.

Useful measurements include:

- initial shell load;
- map-interactive time;
- layer activation time;
- tile and raster request failures;
- Evidence Drawer response time;
- Focus Mode outcome time;
- citation-resolution time;
- policy-decision time;
- memory growth;
- long tasks and frame degradation;
- retry and timeout counts;
- cache hit behavior;
- stale-source and correction propagation.

Observability must not leak restricted data, exact protected coordinates, private prompts, source credentials, or denied response content.

A performance budget may constrain rendering and delivery. It must not justify dropping evidence, policy, correction, or accessibility information.

---

## Acceptance and validation

A map, UI, or AI feature is not complete merely because it looks correct.

### Core acceptance checklist

- [ ] Every consequential selection resolves through a governed interface.
- [ ] Public clients do not read RAW, WORK, QUARANTINE, candidate, proof-internal, or direct model stores.
- [ ] The selected feature, layer, release, and time have stable identities.
- [ ] `EvidenceRef` resolution succeeds or produces a finite negative state.
- [ ] Policy, sensitivity, review, and release state are evaluated.
- [ ] `ANSWER`, `ABSTAIN`, `DENY`, and `ERROR` render distinctly and accessibly.
- [ ] Denied and error payloads do not leak blocked data.
- [ ] Citations are present and validated for consequential answers.
- [ ] Observation, forecast, model, interpretation, and reconstruction roles remain distinct.
- [ ] Time semantics are explicit.
- [ ] Sensitive geometry is transformed before delivery.
- [ ] Evidence Drawer focus entry, close, and restoration work by keyboard.
- [ ] AI requests use a governed server-side adapter.
- [ ] AI answers remain bounded to released evidence.
- [ ] 2D and conditional 3D views preserve evidence and policy parity.
- [ ] Runtime diagnostics exclude sensitive content.
- [ ] Correction, withdrawal, supersession, and stale state are visible.
- [ ] Exported products preserve release and citation context.
- [ ] The feature has a practical rollback path.
- [ ] Tests cover positive, abstain, deny, error, stale, corrected, and no-leak behavior.

### Validation evidence

Record:

| Field | Required evidence |
|---|---|
| Revision | Exact branch and commit |
| Scope | Exact files, routes, schemas, policies, fixtures, and UI surfaces checked |
| Commands | Exact validation commands |
| Positive cases | Released evidence resolves and renders correctly |
| Negative cases | Missing, denied, stale, malformed, and failed states remain safe |
| Accessibility | Keyboard, focus, semantics, contrast, and announcements |
| Security | No direct-store, direct-model, or blocked-data leakage |
| Performance | Bounded measurement against declared budgets |
| Limitations | What the checks did not prove |
| Rollback | Revert, disable, or prior-release target |

---

## Implementation posture

Use the truth labels precisely:

| Label | Safe use on this page |
|---|---|
| `CONFIRMED` | Verified doctrine or current repository/runtime evidence |
| `PROPOSED` | Recommended contract, component, behavior, path, or implementation |
| `UNKNOWN` | Evidence is insufficient |
| `NEEDS VERIFICATION` | A specific repository, test, workflow, release, or runtime check remains |

Do not infer implementation from:

- documentation presence;
- a proposed route name;
- an empty component shell;
- a passing placeholder test;
- a skipped or held workflow;
- a rendered map;
- a generated receipt;
- a pull request or merge;
- an AI-generated explanation.

See [Project Status](Project-Status.md) for the evidence-bounded repository posture.

---

## Related wiki pages

- [Architecture](Architecture.md)
- [Governance and Evidence](Governance-and-Evidence.md)
- [Data Lifecycle](Data-Lifecycle.md)
- [Domains](Domains.md)
- [Security and Sensitivity](Security-and-Sensitivity.md)
- [Development and Validation](Development-and-Validation.md)
- [Project Status](Project-Status.md)

## Canonical repository references

- [Repository README](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/README.md)
- [MapLibre architecture](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/architecture/maplibre.md)
- [Architecture index](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/architecture/README.md)
- [Explorer Web](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/explorer-web/README.md)
- [Governed API](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/governed-api/README.md)
- [MapLibre package](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/packages/maplibre)
- [UI packages](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/packages/ui)
- [Policy](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/policy)
- [Tests](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/tests)
- [Wiki source and maintenance contract](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/wiki/README.md)