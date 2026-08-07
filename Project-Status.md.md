<!--
KFM_WIKI_SOURCE
page_id: Project-Status
title: Project Status
status: public orientation snapshot; periodic refresh required
updated: 2026-08-07
evidence_checkpoint: main@15adb62c6ba3fa1ede68729cd054697a26142ac0
checkpoint_event: merged PR #2116 at 2026-08-07T16:21:57Z
authority: orientation-only; current repository evidence, adopted KFM doctrine, accepted ADRs, contracts, schemas, policy, tests, lifecycle records, and release decisions outrank this page
source_path: docs/wiki/Project-Status.md
publication_effect: documentation only; no source activation, policy approval, promotion, release, deployment, or KFM data-publication effect
-->

# Project Status

> **Overall assessment:** KFM has substantial repository, governance, validation, domain, application, and lifecycle surfaces. The project is actively buildable, but the current default branch is **not repository-wide green**, end-to-end public release is not established, and implementation maturity remains uneven.

This page is a dated evidence snapshot, not a permanent claim about the repository.

> [!IMPORTANT]
> **Evidence checkpoint:** `main@15adb62c6ba3fa1ede68729cd054697a26142ac0`  
> **Checkpoint date:** 2026-08-07  
> **Latest merged change:** [PR #2116 — scope OPA readiness guard to evaluator evidence](https://github.com/bartytime4life/Kansas-Frontier-Matrix/pull/2116)  
> **Current-head workflow result:** 35 succeeded, 4 failed  
> **Open pull requests at the checkpoint:** 0  
>
> Re-check current `main`, open pull requests, rulesets, workflow runs, emitted artifacts, release records, and deployed behavior before relying on this page as current truth.

## Quick navigation

[Checkpoint](#current-repository-checkpoint) ·
[Overall maturity](#overall-maturity) ·
[Workflow status](#exact-head-workflow-status) ·
[Governance](#repository-governance-and-control) ·
[Applications](#application-and-runtime-status) ·
[Domains](#domain-lane-status) ·
[Lifecycle](#lifecycle-evidence-and-release-status) ·
[Wiki](#github-wiki-status) ·
[Gaps](#current-gaps-and-holds) ·
[Next checks](#highest-value-next-verification) ·
[Refresh](#how-to-refresh-this-page)

---

## How to read this page

KFM separates **truth status** from **implementation maturity**.

### Truth labels

| Label | Meaning |
|---|---|
| `CONFIRMED` | Verified from current repository bytes, accepted decisions, current workflow results, emitted artifacts, or other direct evidence |
| `PROPOSED` | Designed, requested, or recommended, but not verified as current implementation |
| `UNKNOWN` | Available evidence is insufficient |
| `NEEDS VERIFICATION` | A concrete repository, workflow, runtime, source, policy, or release check can resolve the question |
| `CONFLICTED` | Relevant authority or implementation surfaces disagree |
| `LINEAGE` | Historical or design context retained without current authority by itself |

### Maturity labels used on this page

| Label | Meaning |
|---|---|
| `IMPLEMENTED` | Current bytes plus bounded validation evidence exist |
| `PARTIAL` | A meaningful subset exists, but required behavior or integration remains incomplete |
| `DRAFT` | Documentation, contracts, schemas, fixtures, scaffolding, or plans exist without enough implementation evidence |
| `HOLD` | A prerequisite or governed decision intentionally remains unresolved |
| `FAILED` | A declared exact-head check failed |
| `UNKNOWN` | Runtime, deployment, release, or implementation evidence was not established |

A file may be present while the feature remains `PARTIAL`, `DRAFT`, `HOLD`, or `UNKNOWN`.

---

## Current repository checkpoint

| Field | Checkpoint value |
|---|---|
| Repository | [`bartytime4life/Kansas-Frontier-Matrix`](https://github.com/bartytime4life/Kansas-Frontier-Matrix) |
| Visibility | Public |
| Default branch | `main` |
| Exact head | [`15adb62c6ba3fa1ede68729cd054697a26142ac0`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/commit/15adb62c6ba3fa1ede68729cd054697a26142ac0) |
| Head timestamp | `2026-08-07T16:21:57Z` |
| Head change | Merge of PR #2116, correcting the OPA readiness boundary |
| Open pull requests | `0` at the checkpoint |
| Exact-head push workflows | `39` completed |
| Successful workflows | `35` |
| Failed workflows | `4` |
| Repository-wide green | **No — not established** |
| Native GitHub Wiki feature | Enabled |
| Source-managed wiki packet | Present under `docs/wiki/` |
| Deployment state | `UNKNOWN` |
| KFM public-data release state | `UNKNOWN`; not established by this checkpoint |

> [!CAUTION]
> A commit, merge, workflow, GitHub release, rendered page, tile, receipt, or deployed process does not by itself establish KFM promotion, public release, or publication.

---

## Overall maturity

| Surface | Current status | Evidence-bounded conclusion |
|---|---|---|
| Repository identity and orientation | `IMPLEMENTED` | Root README, contribution, security, doctrine, architecture, application, schema, policy, test, lifecycle, and release-supporting roots exist |
| Directory governance | `CONFIRMED / ACTIVE` | ADR-0029 is accepted and adopts the pinned Directory Rules v2 bytes |
| Directory migration | `PARTIAL` | Adoption is effective, but compatibility migration, drift closure, and retirement work remain separate |
| Python scaffold | `IMPLEMENTED / BOUNDED` | Python 3.11+ package scaffold, tests, validators, and Make targets exist; this is not a stable public SDK claim |
| JavaScript workspace | `IMPLEMENTED / BOUNDED` | Private pnpm workspace and Explorer-specific scripts exist; root build/test/lint commands include intentional readiness holds |
| Explorer Web | `PARTIAL` | Executable fail-closed fixture slice exists; live governed API, live map data, renderer integration, and deployment are not established |
| Governed API | `DRAFT / NEEDS VERIFICATION` | App lane, source, tests, contracts, and architecture documentation exist; complete route/runtime/deployment behavior is not established |
| Evidence and policy boundaries | `PARTIAL` | Contracts, schemas, policy, fixtures, validators, receipts, and negative-path tests exist across the repository; end-to-end closure is claim-specific |
| Domain documentation | `PARTIAL / CONFLICTED` | Thirteen lane README paths are documented; maturity is uneven and the machine domain register is empty |
| Domain workflows | `PARTIAL` | Thirteen workflow lanes exist, but workflow presence is not domain completion or release proof |
| Release and rollback system | `PARTIAL / NEEDS VERIFICATION` | Release, correction, rollback, proof, receipt, and promotion surfaces exist; one complete public release chain was not verified here |
| MapLibre delivery | `PROPOSED / PARTIAL` | Architecture and validation surfaces exist; a live released map experience is not established by the current Explorer baseline |
| Governed AI | `PROPOSED / PARTIAL` | Finite-outcome, evidence, policy, citation, and receipt architecture exists; public model-backed operation was not verified |
| Native GitHub Wiki | `PARTIAL` | Source packet and guarded synchronization tool exist; current native-wiki byte parity is not verified |
| Production deployment | `UNKNOWN` | No deployment, public endpoint, runtime log, dashboard, SLO, or incident evidence was inspected |
| Public KFM publication | `UNKNOWN / NOT CLAIMED` | Repository activity does not establish a promoted KFM public-data release |

---

## Exact-head workflow status

At `main@15adb62c6ba3fa1ede68729cd054697a26142ac0`, GitHub recorded:

```text
39 total push workflows
35 success
 4 failure
```

### Failed workflows

| Workflow | Exact-head run | Status | Causal classification |
|---|---|---|---|
| `docs-control-plane` | [Run 31197213345](https://github.com/bartytime4life/Kansas-Frontier-Matrix/actions/runs/31197213345) | `FAILED` | `NEEDS VERIFICATION` |
| `domain-atmosphere` | [Run 31197213331](https://github.com/bartytime4life/Kansas-Frontier-Matrix/actions/runs/31197213331) | `FAILED` | `NEEDS VERIFICATION` |
| `connector-gate` | [Run 31197213265](https://github.com/bartytime4life/Kansas-Frontier-Matrix/actions/runs/31197213265) | `FAILED` | `NEEDS VERIFICATION` |
| `domain-agriculture` | [Run 31197213447](https://github.com/bartytime4life/Kansas-Frontier-Matrix/actions/runs/31197213447) | `FAILED` | `NEEDS VERIFICATION` |

This page does not classify those failures as:

- introduced by PR #2116;
- unrelated baseline failures;
- expected readiness holds;
- workflow integration defects;
- domain implementation defects.

That classification requires the exact job steps, logs, changed paths, base/head comparison, and focused reproduction.

### Safe workflow conclusion

**CONFIRMED:** substantial automated coverage executed successfully at this exact head.

**CONFIRMED:** the exact head is not repository-wide green.

**UNKNOWN:** whether every successful workflow is required by the active repository ruleset.

**NEEDS VERIFICATION:** whether each failed workflow represents a blocking implementation defect, a stale assertion, a readiness hold, or unrelated baseline drift.

> [!WARNING]
> Do not describe `main` as green, release-ready, deployable, or publication-ready while exact-head failures remain unresolved.

Current workflow view:

- [GitHub Actions](https://github.com/bartytime4life/Kansas-Frontier-Matrix/actions)
- [Current commit](https://github.com/bartytime4life/Kansas-Frontier-Matrix/commit/15adb62c6ba3fa1ede68729cd054697a26142ac0)

---

## Repository governance and control

### Directory authority

[ADR-0029](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/adr/ADR-0029-adopt-directory-governance-standard-v2.md) is accepted. It adopts the exact verified Directory Rules v2 bytes at:

```text
docs/doctrine/directory-rules.md
```

The accepted decision establishes:

- one writable human Directory Rules authority;
- responsibility-root placement;
- controlled compatibility migration;
- explicit correction and rollback requirements.

It does **not** prove that every existing repository path already conforms.

### Default-branch ruleset

The active repository ruleset is:

| Field | Current value |
|---|---|
| Ruleset | `Protect` |
| Ruleset ID | [`15484585`](https://github.com/bartytime4life/Kansas-Frontier-Matrix/rules/15484585) |
| Enforcement | Active |
| Target | Default branch |
| Branch deletion | Blocked |
| Non-fast-forward update | Blocked |
| Pull request required | Yes |
| Review conversations resolved | Required |
| Required approving reviews | `0` |
| Code-owner review required | No |
| Last-push approval required | No |
| Required status checks in this ruleset | None listed |
| Bypass actors | None |
| Current user bypass | Never |

### Governance consequence

The current ruleset provides useful history and pull-request controls, but it does not enforce:

- an approving human review;
- CODEOWNER approval;
- independent last-push approval;
- current-head required status checks.

Strengthening those controls would be a repository-governance change, not a documentation edit.

### Open review state

At the checkpoint, GitHub returned zero open pull requests.

That does not prove:

- no active feature branches exist;
- no unpushed work exists;
- no issue or campaign work remains;
- all recently merged work is correct;
- all review obligations were independently satisfied.

---

## Application and runtime status

## Explorer Web

The current Explorer Web evidence establishes a deliberately bounded fail-closed implementation:

- Vite builds a browser entry point;
- the default shell returns `ABSTAIN / NO_GOVERNED_RESPONSE`;
- unsupported supplied input returns a fixed safe `ERROR`;
- the Evidence Drawer consumes a closed fixture-only projection profile;
- finite `ANSWER`, `ABSTAIN`, `DENY`, and `ERROR` views exist;
- malformed projections fail safely;
- denied and upstream-error text is not reflected into the DOM;
- keyboard focus enters the drawer, Escape closes it, and focus returns to the opener;
- Vitest and Playwright exercise synthetic positive, negative, boundary, accessibility, and no-leak behavior.

The current Explorer baseline does **not** establish:

- a functional live map;
- live governed-API transport;
- live evidence resolution;
- source activation;
- canonical payload adoption;
- live policy execution;
- direct MapLibre data rendering;
- model execution;
- production deployment;
- KFM release or publication.

Read:

- [Explorer Web README](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/explorer-web/README.md)
- [Map, UI, and AI](Map-UI-and-AI.md)

## Governed API

The Governed API lane defines the intended executable trust membrane for:

- finite runtime outcomes;
- evidence resolution;
- policy decisions;
- release, correction, and rollback references;
- citation-aware public-safe payloads.

The following remain `NEEDS VERIFICATION` unless current implementation and runtime evidence establish them:

- complete route inventory;
- accepted DTO and envelope versions;
- authorization and role enforcement;
- middleware behavior;
- complete evidence-resolver integration;
- policy-runtime integration;
- deployed endpoints;
- logs and dashboards;
- production security posture;
- public availability.

Read:

- [Governed API README](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/governed-api/README.md)
- [Governed API architecture](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/architecture/governed-api.md)

## Runtime and deployment

This checkpoint did not establish:

- a deployed Explorer URL;
- a deployed Governed API URL;
- a production PostGIS, object-store, graph, tile, or model service;
- an authenticated public or steward environment;
- current uptime, latency, SLO, dashboard, or incident evidence.

Therefore the deployment state remains `UNKNOWN`, not `FAILED` and not `CONFIRMED`.

---

## Domain lane status

KFM currently documents thirteen domain lanes:

```text
hydrology
soil
fauna
flora
habitat
geology
atmosphere
roads-rail-trade
settlements-infrastructure
archaeology
hazards
agriculture
people-dna-land
```

### Documentation status

The current domain index records:

| Surface | Documented state |
|---|---|
| Lane README paths | 13 of 13 present |
| Substantive lane drafts | 12 |
| Placeholder lane | `soil` |
| Human domain register | Present; lists thirteen lanes |
| Machine domain register | Present but contains `entries: []` |
| Human/machine synchronization | `CONFLICTED` |
| Domain workflow definitions | Thirteen bounded readiness lanes |
| End-to-end domain publication | Not established |

The empty machine register is currently:

```yaml
meta:
  status: PROPOSED
  owner: docs steward
  description: Lists every domain lane, its readiness, gates, owners.
  last_reviewed: 2026-05-14
  related_doctrine:
    - docs/doctrine/directory-rules.md

entries: []
```

### Current workflow signal

At the exact checkpoint:

- `domain-atmosphere` failed;
- `domain-agriculture` failed;
- other successful domain workflows demonstrate only their declared check scope.

A domain workflow success does not establish:

- source rights;
- evidence closure;
- public-safety transformation;
- domain completeness;
- release;
- publication.

Read:

- [Domain index](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/domains/README.md)
- [Human domain register](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/registers/DOMAIN_LANE.md)
- [Machine domain register](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/control_plane/domain_lane_register.yaml)
- [Domains](Domains.md)

---

## Lifecycle, evidence, and release status

The repository contains responsibility surfaces for:

```text
RAW
WORK
QUARANTINE
PROCESSED
CATALOG
TRIPLETS
PUBLISHED
REGISTRY
RECEIPTS
PROOFS
ROLLBACK
RELEASE
```

Their presence confirms architectural and implementation surface area. It does not prove that every domain has traversed the entire lifecycle.

### End-to-end proof standard

A credible released KFM slice should be reconstructable as:

```text
SourceDescriptor
  -> source admission or activation decision
  -> immutable source input
  -> RAW receipt
  -> WORK or QUARANTINE decision
  -> validated PROCESSED product
  -> EvidenceRef
  -> EvidenceBundle
  -> policy and sensitivity decision
  -> catalog and proof closure
  -> promotion decision
  -> ReleaseManifest
  -> public-safe artifact
  -> governed API or released delivery
  -> Evidence Drawer or public client
  -> correction and rollback target
```

### Current conclusion

**CONFIRMED:** the repository contains many of the object, schema, policy, validation, receipt, proof, release, correction, and rollback families needed for this chain.

**UNKNOWN:** whether one public claim currently has complete, current, independently reviewable closure across every step.

**DENY as inference:** file placement, workflow success, generated receipt, map rendering, or merge history cannot substitute for missing closure.

Read:

- [Data Lifecycle](Data-Lifecycle.md)
- [Governance and Evidence](Governance-and-Evidence.md)
- [Release root](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/release)
- [Receipts](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/receipts)
- [Proofs](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/proofs)

---

## GitHub Wiki status

### Confirmed source state

The main repository contains a source-managed wiki packet under:

```text
docs/wiki/
```

It includes:

- Home;
- Getting Started;
- Project Status;
- Architecture;
- Repository Map;
- Governance and Evidence;
- Data Lifecycle;
- Domains;
- Map, UI, and AI;
- Security and Sensitivity;
- Development and Validation;
- Contributing;
- Glossary;
- Wiki Maintenance;
- sidebar and footer navigation.

The repository also contains a guarded synchronization tool:

```text
tools/docs/wiki/sync_kfm_github_wiki.ps1
```

The tool:

- defaults to a no-push dry run;
- uses an explicit page allowlist;
- requires `-Publish` for remote mutation;
- rejects unexpected changed paths;
- runs staged-diff checks;
- avoids force push;
- reads the remote wiki commit back after publication.

### Native wiki state

The GitHub Wiki feature is enabled.

This checkpoint does not prove that the separate:

```text
Kansas-Frontier-Matrix.wiki.git
```

repository exactly matches the reviewed `docs/wiki/` source set.

Current status:

| Wiki concern | Status |
|---|---|
| Source packet in `main` | `CONFIRMED` |
| Guarded sync tool in `main` | `CONFIRMED` |
| Native wiki feature enabled | `CONFIRMED` |
| Native page-by-page byte parity | `NEEDS VERIFICATION` |
| Source commit ↔ wiki commit record | `NEEDS VERIFICATION` |
| Current native sidebar/footer coverage | `NEEDS VERIFICATION` |
| Current native link/render readback | `NEEDS VERIFICATION` |

Read [Wiki Maintenance](Wiki-Maintenance.md) before synchronizing or correcting the native wiki.

---

## Security, rights, and sensitive material

The project’s fail-closed posture remains required for:

- living-person private data;
- DNA and genomic information;
- rare-species and rare-plant locations;
- archaeology and sacred or cultural locations;
- critical infrastructure;
- private wells, facilities, parcels, access routes, and land/title information;
- harmful spatial precision;
- sources with unknown redistribution rights;
- credentials, signed URLs, private endpoints, or restricted payloads.

This checkpoint does not establish that every source, fixture, artifact, layer, or public carrier has completed its required rights and sensitivity review.

A valid technical build does not override a `DENY`, `HOLD`, `QUARANTINE`, redaction, generalization, delayed-release, or steward-review requirement.

Read:

- [Security and Sensitivity](Security-and-Sensitivity.md)
- [SECURITY.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/SECURITY.md)
- [Sensitivity doctrine](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/sensitivity.md)

---

## Current gaps and holds

### Confirmed current gaps

1. **Exact-head workflow failures**  
   Four current `main` workflows are failed and need causal classification.

2. **Human/machine domain-register drift**  
   The human register lists thirteen lanes while the machine register is empty.

3. **No repository-wide green claim**  
   Thirty-five successful workflows do not erase four failed workflows.

4. **Ruleset review gap**  
   The active ruleset requires a PR but no approving review, CODEOWNER review, or last-push approval.

5. **Ruleset check-gating gap**  
   No required-status-check rule appears in the fetched active ruleset.

6. **Explorer integration gap**  
   The current fail-closed UI slice is not a live governed map/API system.

7. **Governed API maturity gap**  
   Complete routes, authorization, policy integration, runtime operation, and deployment remain unverified.

8. **Release-closure gap**  
   One complete public claim from source through evidence, policy, release, delivery, correction, and rollback was not verified here.

9. **Wiki parity gap**  
   Native wiki parity with `docs/wiki/` is not established.

10. **Stewardship gap**  
    Several current documents still carry `OWNER_TBD` or single-owner bootstrap review posture.

### What is not claimed

This page does not claim:

- all current workflows are required;
- the failed workflows were caused by PR #2116;
- every domain is implemented;
- every connector is activated;
- source rights are complete;
- a production database or model is running;
- a public API is deployed;
- a public map is deployed;
- a KFM data release exists;
- the native wiki is synchronized;
- current `main` is release-ready;
- current `main` is repository-wide green.

---

## Highest-value next verification

The smallest safe next actions are:

1. **Classify the four exact-head failures.**  
   Inspect each failing job and step, compare against the merged diff and prior main, reproduce focused behavior, and label each result as introduced defect, baseline defect, workflow integration gap, stale assertion, or intentional hold.

2. **Restore or explicitly govern exact-head workflow health.**  
   Repair causally related defects. Preserve intentional holds as visible holds rather than green success.

3. **Synchronize the domain registers.**  
   Populate or deliberately retire the machine domain register through a reviewed, fixture-backed change. Do not silently copy stale prose.

4. **Decide repository-control maturity.**  
   Review whether required status checks, approving review, CODEOWNER review, and last-push approval should be enforced. Treat this as a governance change with rollback, not a documentation correction.

5. **Prove one complete public-safe slice.**  
   Select one bounded synthetic or rights-cleared claim and demonstrate evidence resolution, policy, validation, release, governed delivery, visible finite outcomes, correction, and rollback.

6. **Record wiki parity.**  
   Synchronize only reviewed source pages, then record both the source commit and native-wiki commit and perform a page/link readback.

7. **Replace stale status prose with generated evidence where safe.**  
   Consider a read-only status generator that emits a candidate report from pinned repository facts without making release or publication decisions.

---

## Project health summary

| Dimension | Status | Current conclusion |
|---|---|---|
| Governance doctrine | `CONFIRMED` | Strong and increasingly executable |
| Directory authority | `CONFIRMED` | ADR-0029 accepted |
| Repository structure | `IMPLEMENTED / MIXED` | Broad responsibility-root monorepo exists |
| Automated validation | `SUBSTANTIAL / FAILED AT HEAD` | 35 success, 4 failure |
| Default-branch protection | `PARTIAL` | PR and history controls exist; approval/check requirements are limited |
| UI baseline | `PARTIAL` | Safe fixture-only slice exists |
| API baseline | `DRAFT / PARTIAL` | Trust-membrane lane exists; operational maturity unverified |
| Domain documentation | `PARTIAL` | Thirteen lanes documented; maturity uneven |
| Domain machine control | `CONFLICTED` | Empty machine register |
| Evidence/release architecture | `SUBSTANTIAL / NEEDS VERIFICATION` | Many families exist; full public closure not verified |
| Security/sensitivity posture | `CONFIRMED DOCTRINE / MIXED ENFORCEMENT` | Fail-closed law exists; per-source/per-release proof remains necessary |
| Native wiki | `PARTIAL` | Source and tool exist; parity unverified |
| Deployment | `UNKNOWN` | No deployed-system evidence inspected |
| KFM publication | `UNKNOWN / NOT CLAIMED` | No conclusion from repository activity alone |

---

## How to refresh this page

Update this page whenever a material checkpoint changes:

1. Read current `main` and record the exact SHA.
2. Record the latest merge or direct repository event.
3. Query all exact-head workflow runs.
4. Separate success, failure, cancelled, skipped, action-required, and queued states.
5. Inspect and classify every failure before changing the summary.
6. Query current open pull requests and active governance issues.
7. Read current repository rulesets and branch protections.
8. Re-read ADR-0029 and any newly accepted or superseded ADRs.
9. Verify Explorer, Governed API, domain register, release, and wiki source paths.
10. Read back the native wiki and record source/wiki commit parity.
11. Update the evidence checkpoint before changing any maturity claim.
12. Preserve the prior page version through Git history; do not silently overwrite historical status.

A refreshed status page should always answer:

```text
What exact revision was checked?
What succeeded?
What failed?
What remains proposed?
What remains unknown?
Which controls are active?
Which release or deployment claims are not supported?
What is the smallest safe next verification?
```

---

## Where to verify

- [Main repository](https://github.com/bartytime4life/Kansas-Frontier-Matrix)
- [Current commit history](https://github.com/bartytime4life/Kansas-Frontier-Matrix/commits/main)
- [Pull requests](https://github.com/bartytime4life/Kansas-Frontier-Matrix/pulls)
- [GitHub Actions](https://github.com/bartytime4life/Kansas-Frontier-Matrix/actions)
- [Repository ruleset](https://github.com/bartytime4life/Kansas-Frontier-Matrix/rules/15484585)
- [ADRs](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/adr)
- [ADR-0029](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/adr/ADR-0029-adopt-directory-governance-standard-v2.md)
- [Directory Rules](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/directory-rules.md)
- [Verification backlog](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/registers/VERIFICATION_BACKLOG.md)
- [Drift register](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/registers/DRIFT_REGISTER.md)
- [Domain index](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/domains/README.md)
- [Human domain register](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/registers/DOMAIN_LANE.md)
- [Machine domain register](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/control_plane/domain_lane_register.yaml)
- [Explorer Web](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/explorer-web/README.md)
- [Governed API](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/governed-api/README.md)
- [Generated work receipts](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/receipts/generated)
- [Release records](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/release)
- [Wiki source](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/wiki)
- [Wiki synchronization tool](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/tools/docs/wiki/sync_kfm_github_wiki.ps1)