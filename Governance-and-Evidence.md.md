<!--
KFM_WIKI_SOURCE
page_id: Governance-and-Evidence
title: Governance and Evidence
status: PROPOSED wiki source; review required
updated: 2026-08-07
authority: orientation-only; canonical repository evidence and adopted KFM authority outrank this page
source_path: docs/wiki/Governance-and-Evidence.md
publication_effect: none until separately synchronized to the native GitHub Wiki
-->
# Governance and Evidence

> **A KFM claim is public-grade only when its source role, evidence, spatial and temporal scope, policy posture, review state, release state, correction lineage, and rollback path can be inspected.**

Kansas Frontier Matrix is an evidence-first spatial knowledge and publication system. Governance does not make a source true, and evidence does not automatically make a claim public. Governance records the decisions and controls that determine what the evidence supports, how it may be used, what must be withheld or transformed, who reviewed it, which release carries it, and how the result can be corrected or withdrawn.

> [!IMPORTANT]
> This wiki is an **orientation surface**. Canonical repository evidence, adopted doctrine and ADRs, semantic contracts, schemas, policy, tests, lifecycle records, proof objects, review records, and release decisions outrank wiki prose. A wiki page, commit, pull request, merge, badge, passing workflow, map layer, or polished explanation is not by itself evidence of truth, approval, release, or publication.

## At a glance

| KFM rule | Practical meaning | Fail-safe behavior |
|---|---|---|
| **Evidence first** | Consequential claims resolve from `EvidenceRef` to `EvidenceBundle`. | `ABSTAIN` when support cannot be resolved. |
| **Cite or abstain** | A claim that needs evidence carries inspectable citations or is not asserted. | No confident filler, guessed citation, or silent fallback. |
| **Source roles stay distinct** | Observation, authority, model, aggregate, administration, context, and candidate material are not interchangeable. | Hold or narrow the claim when the source role is unclear. |
| **Derived stays derived** | Maps, tiles, graphs, indexes, dashboards, summaries, scenes, and AI responses remain downstream carriers. | Do not elevate a successful rendering or computation into source truth. |
| **Public access crosses a trust membrane** | Ordinary clients use governed APIs and released public-safe artifacts, not canonical or internal stores. | Deny direct public access to Pre-RAW, RAW, WORK, QUARANTINE, unreleased candidate, or model-runtime state. |
| **Promotion is a governed transition** | Publication requires evidence, validation, policy, review, release records, correction, and rollback. | A file copy, merge, or path name cannot create `PUBLISHED` state. |
| **Corrections are first-class** | Errors, disputes, supersessions, withdrawals, and rollbacks remain visible and traceable. | Silent replacement is a trust defect. |

## Four different kinds of status

KFM uses several status vocabularies for different questions. They must not be collapsed.

| Status axis | Typical values | Question answered |
|---|---|---|
| **Truth label** | `CONFIRMED`, `PROPOSED`, `UNKNOWN`, `NEEDS VERIFICATION`, `CONFLICTED`, `LINEAGE` | What is supported strongly enough to say? |
| **Runtime outcome** | `ANSWER`, `ABSTAIN`, `DENY`, `ERROR` | What may the governed public or AI surface return? |
| **Placement outcome** | `PLACE`, `SPLIT`, `MIGRATE`, `MIRROR`, `HOLD`, `DENY` | Where may an artifact live under Directory Rules? |
| **Review or release state** | draft, held, reviewed, approved, superseded, withdrawn, released | What decision has been made about this object? |

A claim may be `CONFIRMED` as repository evidence but still be `DENY` for public exposure. A schema may be valid while its source rights remain `UNKNOWN`. A file may be correctly placed while its contents are still `PROPOSED`.

## Truth labels

| Label | Meaning |
|---|---|
| `CONFIRMED` | Verified from current-session evidence, a current repository artifact, a test or generated output, or an accepted decision within its scope. |
| `PROPOSED` | A design, recommendation, request, path, interpretation, or future state not verified as current implementation. |
| `UNKNOWN` | Evidence is insufficient to determine the answer. |
| `NEEDS VERIFICATION` | A concrete inspection, test, source check, review, or decision can resolve the question. |
| `CONFLICTED` | Relevant sources, implementations, or authorities disagree. |
| `LINEAGE` | Historical or design context retained without current authority by itself. |

Truth labels describe the strength and status of a statement. They are not rhetorical emphasis, policy decisions, runtime outcomes, or substitutes for evidence.

## Authority, source role, and implementation are different questions

Three questions often look similar but require different evidence:

| Question | What settles it |
|---|---|
| **What is KFM supposed to mean or require?** | Adopted doctrine, accepted ADRs, semantic contracts, schemas within their scope, and policy within its scope. |
| **What does an external source support?** | Its `SourceDescriptor`, issuing authority, native records, source role, rights, scope, currentness, limitations, and evidence review. |
| **What does the repository or runtime do now?** | Current code, configuration, schemas, tests, workflows, manifests, emitted artifacts, logs, and observed behavior tied to a known revision. |

A planning document cannot prove that a route exists. A code path cannot silently redefine KFM doctrine. An official administrative record does not automatically prove a physical or scientific condition outside its native role.

## The evidence chain

A typical KFM claim depends on a chain like this:

```text
SourceDescriptor
    -> immutable source record, capture, or governed locator
    -> EvidenceRef
    -> EvidenceBundle
    -> PolicyDecision
    -> ReviewRecord
    -> ReleaseManifest and rollback support
    -> governed public claim
```

```mermaid
flowchart LR
    SD["SourceDescriptor<br/>identity · role · rights · cadence"]
    SR["Source record or capture<br/>content · time · place · digest"]
    ER["EvidenceRef<br/>governed pointer"]
    EB["EvidenceBundle<br/>claim-scope closure"]
    PD["PolicyDecision<br/>allow · restrict · deny · hold"]
    RV["ReviewRecord<br/>review state and authority"]
    RM["ReleaseManifest<br/>release · correction · rollback"]
    PC["Governed public claim<br/>API · map · export · AI"]

    SD --> SR --> ER --> EB --> PD --> RV --> RM --> PC
```

The arrows show dependency and traceability. They do not mean that every object is stored in one file or that one successful step authorizes the next.

## Core governance and evidence objects

| Object | What it means | What it does **not** mean |
|---|---|---|
| `SourceDescriptor` | Governs source identity, source role, authority limits, rights, sensitivity, cadence, terms, and activation posture. | It does not prove that every record is correct or public-safe. |
| `EvidenceRef` | A stable, governed pointer to supporting material. | It is not evidence closure and does not authorize `ANSWER`. |
| `EvidenceBundle` | The claim-scope closure artifact that binds evidence refs, source records, citations, rights, sensitivity, transforms, checksums, and specification identity. | It is not a `PolicyDecision`, review approval, or release manifest. |
| `PolicyDecision` | Records whether use or exposure is allowed, denied, restricted, held, redacted, generalized, delayed, or conditioned. | Policy does not make evidence factually true. |
| `ReviewRecord` | Records the reviewer, authority, scope, decision, and time of review. | Review does not replace evidence or release state. |
| Receipt | Records process memory: what ran, with which inputs, configuration, outputs, hashes, and failures. | A receipt is not proof of factual truth or publication approval. |
| Proof object | Supports a bounded, verifiable condition such as integrity, validation, or closure. | A proof object is not a catalog or release decision. |
| Catalog record | Makes governed objects discoverable and relates them to provenance and distributions. | Catalog presence does not prove release or public safety. |
| `ReleaseManifest` | Identifies the released object set, release scope, supporting decisions, correction path, and rollback target. | It does not create evidence that was missing upstream. |
| `CorrectionNotice` / rollback record | Preserves why a release changed, what was affected, and how public state was corrected or restored. | It must not erase the original audit history. |

## `EvidenceRef` versus `EvidenceBundle`

This distinction is central:

| Concern | `EvidenceRef` | `EvidenceBundle` |
|---|---|---|
| Primary role | Pointer | Claim-scope closure package |
| May exist before closure? | Yes | No; closure is its purpose |
| Sufficient for a public `ANSWER`? | No | Only when complete and accompanied by required policy, review, and release state |
| Carries source records and citations? | Points toward them | Packages the governed support set |
| Carries rights, sensitivity, transforms, and checksums? | May reference related state | Must make the effective posture inspectable where required |
| Equivalent to release approval? | No | No |

A broken, missing, stale, superseded, revoked, denied, or scope-incompatible reference must not become a best guess. The safe result is a bounded negative state.

## What counts as evidence closure

An `EvidenceBundle` is useful only when a reviewer or runtime can answer all of these questions:

1. **Claim scope:** What exact claim, place, time, feature, event, or dataset scope does the bundle support?
2. **Source identity:** Which source records and `SourceDescriptor`s are involved?
3. **Source role:** Are the sources observations, authoritative interpretations, administrative records, models, aggregates, context, or candidates?
4. **Citations:** Can the support be reconstructed through stable, public-safe citation information?
5. **Rights:** May the evidence and its derivatives be used in the intended way?
6. **Sensitivity:** What must be withheld, generalized, redacted, delayed, or restricted?
7. **Transforms:** What happened between source material and the published carrier?
8. **Integrity:** Do checksums, specification identity, and version information match?
9. **Limitations:** What uncertainty, stale state, conflict, missing coverage, or fitness-for-use limit applies?
10. **Release linkage:** Is the supporting bundle tied to the review and release state required by the public surface?

Evidence closure is claim-scoped. Evidence adequate for a statewide historical summary may be inadequate for a current parcel-level or public-safety assertion.

## What does not count as evidence

The following may be useful, but none becomes evidence authority merely by existing:

| Surface or artifact | Why it is insufficient by itself |
|---|---|
| AI response or model memory | Generated language is interpretive and may be wrong, stale, or unsupported. |
| Map feature, popup, tile, PMTiles archive, COG, scene, or screenshot | Rendering proves that bytes were displayed, not that the underlying claim is true or released. |
| Graph edge, vector index, search result, score, or summary | These are derived projections and retrieval aids. |
| Schema-valid object | Shape validity does not prove factual support, rights, sensitivity clearance, review, or release. |
| Passing test or workflow | A check proves only its declared scope at the tested revision. |
| Receipt | Process memory does not substitute for evidence closure or proof. |
| Catalog entry | Discoverability does not equal admissibility or release. |
| File under `data/published/` | A path cannot replace a governed promotion decision and release record. |
| Commit, pull request, merge, GitHub release, or badge | Repository and platform events do not create KFM publication truth. |
| Wiki prose or documentation claim | Documentation can explain authority but cannot manufacture it. |

## Source-role anti-collapse

Source roles describe what a source may support. They are not a ranking of prestige.

| Common role | Appropriate use | Dangerous collapse |
|---|---|---|
| `authority` | Official definitions, authoritative interpretations, or issuing-authority records within their scope. | Treating authority in one scope as authority in every adjacent domain. |
| `observation` | Direct measurements, records, samples, or documented observations. | Treating one observation as a general law or statewide condition. |
| `context` | Historical, explanatory, corroborative, or interpretive background. | Presenting context as the primary proof of a consequential claim. |
| `model` | Forecasts, estimates, inferred surfaces, simulations, or classifications. | Presenting modeled output as direct observation. |
| `aggregate` | Indexes, summaries, cross-source compilations, and statistics. | Hiding source-level limitations behind one score. |
| `admin` | Permits, filings, regulatory status, program administration, or ownership/management records. | Treating an administrative record as proof of a physical condition. |
| `candidate` | Watcher signal, discovery result, unverified report, or proposed source. | Letting discovery material bypass admission, evidence review, or release. |

Synthetic fixtures are test inputs. They may prove validator behavior, but they must never be mistaken for Kansas source evidence.

## Lifecycle and the trust membrane

KFM's governing lifecycle is:

```text
Pre-RAW -> RAW -> WORK / QUARANTINE -> PROCESSED -> CATALOG / TRIPLET -> PUBLISHED
```

| Stage | Purpose | Normal public exposure |
|---|---|---|
| **Pre-RAW** | Source-change events, watcher signals, and admission decisions before source material enters the lifecycle. | None |
| **RAW** | Source-native capture or immutable reference. | None |
| **WORK** | Candidate normalization, comparison, transformation, and quality review. | None |
| **QUARANTINE** | Fail-closed hold for unresolved rights, sensitivity, identity, quality, conflict, or policy. | None |
| **PROCESSED** | Validated and normalized candidate products. | No direct ordinary-client access |
| **CATALOG / TRIPLET** | Governed discovery, provenance, and relationship projections. | Only released, policy-safe projections through governed interfaces |
| **PUBLISHED** | Reviewed public or staged-access materialization with release and correction support. | Governed API and released public-safe artifacts |

> [!CAUTION]
> Lifecycle stages are typed governance states, not magic directory names. Writing a file into a folder named `published` does not perform promotion.

## Policy, rights, sensitivity, and review

Policy evaluates whether a supported object may be used or exposed. It may require one or more of these outcomes:

- allow;
- deny;
- restrict by role or audience;
- hold for more evidence or review;
- redact content;
- generalize geometry or time;
- delay publication;
- require a public-safe derivative;
- require legal, cultural, domain, security, privacy, or release review;
- require correction or withdrawal of an existing release.

Policy must remain distinct from schema validation, evidence, generated prose, UI styling, test success, or repository placement.

Unknown rights, sovereignty, cultural sensitivity, living-person data, DNA or genomic information, rare-species locations, archaeology, critical infrastructure, private land or well details, and harmful precision should fail closed until qualified authority supports a less restrictive posture.

## Promotion and release

Promotion is a decision against evidence and controls, not a file operation:

```text
candidate
  + identity and source role
  + EvidenceBundle closure
  + schema and semantic validation
  + rights and sensitivity policy
  + provenance and integrity
  + authorized review
  + catalog and proof closure
  + release manifest
  + correction path
  + rollback target
  -> governed promotion or release decision
```

```mermaid
flowchart TD
    C[Candidate]
    E[Evidence closure]
    V[Validation]
    P[Policy and sensitivity]
    R[Authorized review]
    I[Provenance and integrity]
    X[Catalog and proof closure]
    M[Release manifest]
    B[Correction and rollback]
    D{Promotion decision}
    PUB[PUBLISHED]
    HOLD[HOLD / QUARANTINE]

    C --> E --> V --> P --> R --> I --> X --> M --> B --> D
    D -->|approved| PUB
    D -->|missing, denied, or conflicted| HOLD
```

A release may be technically valid and still be held because rights, sensitivity, source role, review authority, or rollback support is unresolved.

## Finite public outcomes

Trust-bearing public and AI surfaces should converge on four outward outcomes:

| Outcome | Meaning | Typical trigger |
|---|---|---|
| `ANSWER` | Released, policy-safe, evidence-supported response. | Evidence resolves, scope matches, policy allows, and release state is valid. |
| `ABSTAIN` | The system declines to assert the claim. | Evidence is missing, stale, conflicting, unresolved, or outside supported scope. |
| `DENY` | The system refuses disclosure or operation. | Rights, sensitivity, role, release state, or security policy blocks it. |
| `ERROR` | A resolver, validator, policy service, adapter, or runtime failed safely. | Safe evaluation could not be completed. |

Internal workflows may also use `HOLD` to stop promotion pending review or evidence. `HOLD` should not be silently rendered as `ANSWER`.

## Corrections are first-class

KFM does not promise that every release will remain correct forever. It promises that correction will be visible, reconstructable, and reversible.

A material correction should preserve:

- the original release identity and digests;
- the correction or withdrawal reason;
- valid, observed, release, and effective times where material;
- affected claims, evidence bundles, layers, exports, and API payloads;
- the superseding or rollback release;
- public-safe notice of what changed;
- cache, search, map, export, and AI propagation;
- replay evidence showing the corrected state.

```text
published release
  -> error, dispute, source change, rights change, or sensitivity change
  -> CorrectionNotice / SupersessionRecord / withdrawal / rollback
  -> reviewed replacement or restored release
  -> public notice and downstream propagation
```

Deleting or overwriting the old record hides the history needed to verify the correction.

## Map, UI, and AI boundaries

### Map and UI

MapLibre and other rendering surfaces may display released artifacts, manage camera and interaction state, and identify a candidate feature. A click is not evidence. The governed path is:

```text
rendered feature candidate
  -> governed lookup
  -> EvidenceBundle resolution
  -> policy and release checks
  -> Evidence Drawer payload
  -> optional bounded Focus Mode interpretation
```

The Evidence Drawer should make public-safe support visible: citations, source roles, spatial and temporal scope, freshness, limitations, review state, release state, correction state, and relevant transformations.

### Governed AI

AI may retrieve, compare, summarize, classify, and draft. It must not decide source authority, rights, sensitivity, policy, review, release, or truth.

```text
define scope
  -> retrieve released evidence
  -> resolve EvidenceRef to EvidenceBundle
  -> apply policy and sensitivity checks
  -> validate citations
  -> return ANSWER, ABSTAIN, DENY, or ERROR
```

No ordinary public client should talk directly to a model runtime or use raw model output as evidence.

## How to inspect a KFM claim

Use this checklist before relying on a claim, layer, export, or AI response:

| Inspection question | What to look for |
|---|---|
| What exactly is claimed? | A finite claim with explicit spatial, temporal, and domain scope. |
| Which source roles support it? | Observation, authority, model, aggregate, administrative, context, or candidate roles remain visible. |
| Do the citations resolve? | Every material `EvidenceRef` resolves to the expected `EvidenceBundle`. |
| Is the support in scope? | The evidence matches the place, time, object, and level of precision asserted. |
| Are rights and sensitivity addressed? | Effective rights, restrictions, redactions, generalizations, and access class are visible. |
| Are transforms inspectable? | The path from source record to derived carrier is recorded. |
| Is integrity checkable? | Version, spec identity, checksums, and content digests are available where required. |
| Was it reviewed? | Reviewer authority, scope, decision, and review time are recorded. |
| Is it released? | A current release record identifies the public object set and release state. |
| Can it be corrected? | Correction, supersession, withdrawal, and rollback paths are present. |
| What is the finite outcome? | `ANSWER`, `ABSTAIN`, `DENY`, or `ERROR` is explicit rather than implied. |

## Responsibility map

Governance and evidence are distributed across responsibility roots so that no one artifact silently owns everything.

| Responsibility | Canonical repository area |
|---|---|
| Explain doctrine and architecture | [`docs/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs) |
| Define semantic meaning | [`contracts/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/contracts) |
| Define machine-checkable shape | [`schemas/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/schemas) |
| Decide admissibility and exposure | [`policy/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/policy) |
| Prove enforcement | [`tests/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/tests), [`fixtures/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/fixtures), and [`tools/validators/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/tools/validators) |
| Store materialized proof records | [`data/proofs/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/proofs) |
| Store process receipts | [`data/receipts/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/receipts) |
| Store catalog and provenance projections | [`data/catalog/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/catalog) |
| Store released public-safe artifacts | [`data/published/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/published) |
| Decide release, correction, withdrawal, and rollback | [`release/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/release) |
| Index machine governance | [`control_plane/`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/control_plane) |

The [Contract Object Map](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/contracts/OBJECT_MAP.md) crosswalks semantic contracts to schemas, fixtures, validators, policy, and emitted-instance homes. It is an orientation map, not proof that every companion surface is complete or enforced.

## Common governance failures

| Anti-pattern | Why it fails |
|---|---|
| “The map shows it, therefore it is true.” | The renderer is downstream of evidence and release. |
| “The schema validates, therefore it is publishable.” | Shape validation does not establish evidence, rights, policy, review, or release. |
| “The test passed, therefore the whole system is correct.” | A test proves only its declared scope. |
| “The source is official, therefore every use is allowed.” | Source authority, rights, scope, and sensitivity are separate questions. |
| “The AI cited something, therefore the citation is valid.” | Citation text must resolve to the governed evidence chain. |
| “The PR merged, therefore the data is released.” | Merge is repository state, not KFM promotion or publication. |
| “We fixed the file in place.” | Silent replacement breaks correction lineage and rollback. |
| “The user cannot see the hidden feature.” | Client-side hiding is not a safe substitute for backend redaction or generalization. |
| “The watcher detected a change, so it can publish.” | Watchers propose work and emit receipts; they are not publishers. |

## Wiki boundary

This page explains governance and points readers to the owning surfaces. It cannot itself:

- adopt doctrine or an ADR;
- define or amend a semantic contract, schema, or policy;
- authorize a source or clear its rights;
- approve sensitive-data exposure;
- review or release an object;
- promote lifecycle state;
- turn generated language into evidence;
- publish a claim as KFM truth.

The native GitHub Wiki is a derived public documentation projection. The reviewed source remains under `docs/wiki/`, and canonical repository evidence continues to outrank the projection.

## Canonical reading

- [Doctrine index](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/README.md)
- [Evidence First](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/evidence-first.md)
- [Authority Ladder](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/authority-ladder.md)
- [Lifecycle Law](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/lifecycle-law.md)
- [Corrections Are First-Class](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/corrections-first-class.md)
- [Derived Stays Derived](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/derived-stays-derived.md)
- [AI as Assistant](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/ai-as-assistant.md)
- [AI Build Operating Contract](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/ai-build-operating-contract.md)
- [Evidence Contracts](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/contracts/evidence/README.md)
- [EvidenceBundle Contract](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/contracts/evidence/evidence_bundle.md)
- [Contract Object Map](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/contracts/OBJECT_MAP.md)
- [Repository Map](Repository-Map.md)
- [Data Lifecycle](Data-Lifecycle.md)
- [Security and Sensitivity](Security-and-Sensitivity.md)
- [Map, UI, and AI](Map-UI-and-AI.md)
- [Wiki Maintenance](Wiki-Maintenance.md)

## Evidence checkpoint

This draft was prepared against repository evidence at `main@00cef47ab0ffd1725d69efc7c01554703567fb3e` on 2026-08-07. The page is orientation-only. Re-check the current branch, files, contracts, schemas, policy, tests, workflow results, emitted artifacts, review records, and release state before relying on any current-behavior claim.