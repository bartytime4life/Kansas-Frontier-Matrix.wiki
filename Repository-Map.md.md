<html>
<body>
<!--StartFragment--><p data-pm-slice="1 1 []"><span>&lt;!--
KFM_WIKI_SOURCE
page_id: Repository-Map
title: Repository Map
status: PROPOSED wiki source; review required
updated: 2026-08-07
authority: orientation-only; canonical repository evidence and adopted KFM authority outrank this page
source_path: docs/wiki/Repository-Map.md
evidence_checkpoint: main@00cef47ab0ffd1725d69efc7c01554703567fb3e
publication_effect: none until separately synchronized to the native GitHub Wiki
--&gt;</span></p><h1><span>Repository Map</span></h1><blockquote><p><span>Kansas Frontier Matrix is a </span><strong><span>responsibility-root monorepo</span></strong><span>. A path is an authority claim: the top-level root identifies which responsibility may own and mutate an artifact. Domains, sources, places, object families, and lifecycle stages refine that responsibility inside the root; they do not create new top-level authorities.</span></p></blockquote><blockquote><p><span>[!IMPORTANT]</span><br><span>This page is an orientation map, not an implementation, policy, release, or publication record. Canonical repository bytes, accepted ADRs, Directory Rules, contracts, schemas, policy, tests, lifecycle records, and release decisions outrank wiki prose.</span></p></blockquote><h2><span>Verified snapshot</span></h2>
Field | Value
-- | --
Repository | bartytime4life/Kansas-Frontier-Matrix
Branch inspected | main
Evidence checkpoint | 00cef47ab0ffd1725d69efc7c01554703567fb3e
Checked | 2026-08-07
Wiki source | docs/wiki/Repository-Map.md
Placement authority | Directory Rules, adopted by ADR-0029

<h2><span>What a path does not prove</span></h2><ul data-spread="false"><li><p><span>A file's existence does not prove completeness, deployment, operational use, or public availability.</span></p></li><li><p><span>A schema-valid object is not automatically evidence-supported, rights-cleared, policy-allowed, reviewed, released, or public-safe.</span></p></li><li><p><span>A passing test or workflow proves only its declared scope.</span></p></li><li><p><span>A file under </span><code dir="ltr"><span>data/published/</span></code><span> is not a governed release unless the required evidence, policy, review, manifest, correction, and rollback closure exists.</span></p></li><li><p><span>A map layer, tile, graph projection, index, dashboard, screenshot, story, 3D scene, or AI response is a downstream carrier—not sovereign truth.</span></p></li><li><p><span>A wiki page, README, badge, commit, pull request, merge, or GitHub release is not itself KFM publication authority.</span></p></li></ul><h2><span>Wiki placement and maintenance</span></h2><p><code dir="ltr"><span>docs/wiki/</span></code><span> belongs under </span><code dir="ltr"><span>docs/</span></code><span> because it explains the project to humans. The native GitHub Wiki is a separate repository and a derived public projection, not a new KFM authority root.</span></p><p><span>The safe flow is:</span></p><pre dir="ltr"><code dir="ltr"><span>docs/wiki/ reviewed source
  -&gt; feature branch and pull request
  -&gt; review and merge
  -&gt; explicit native-wiki synchronization
  -&gt; readback, correction, and rollback if required</span></code></pre><p><span>See </span><a href="Wiki-Maintenance.md"><span>Wiki Maintenance</span></a><span> for synchronization, drift detection, and rollback.</span></p><h2><span>Authority references</span></h2><ul data-spread="false"><li><p><a href="https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/README.md"><span>Repository README</span></a></p></li><li><p><a href="https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/adr/ADR-0029-adopt-directory-governance-standard-v2.md"><span>Accepted ADR-0029</span></a></p></li><li><p><a href="https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/directory-rules.md"><span>Directory Rules</span></a></p></li><li><p><a href="https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/CONTRIBUTING.md"><span>Contributing guide</span></a></p></li><li><p><code dir="ltr"><a href="https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/data/README.md"><span>data/README.md</span></a></code></p></li><li><p><code dir="ltr"><a href="https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/README.md"><span>apps/README.md</span></a></code></p></li><li><p><code dir="ltr"><a href="https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/wiki/README.md"><span>docs/wiki/README.md</span></a></code></p></li></ul><div><hr></div><p><strong><span>Last verified:</span></strong><span> 2026-08-07 against </span><code dir="ltr"><span>main@00cef47ab0ffd1725d69efc7c01554703567fb3e</span></code><span>. Later repository state requires re-verification.</span></p><!--EndFragment-->
</body>
</html><!--
KFM_WIKI_SOURCE
page_id: Repository-Map
title: Repository Map
status: PROPOSED wiki source; review required
updated: 2026-08-07
authority: orientation-only; canonical repository evidence and adopted KFM authority outrank this page
source_path: docs/wiki/Repository-Map.md
evidence_checkpoint: main@00cef47ab0ffd1725d69efc7c01554703567fb3e
publication_effect: none until separately synchronized to the native GitHub Wiki
-->

Repository Map

Kansas Frontier Matrix is a responsibility-root monorepo. A path is an authority claim: the top-level root identifies which responsibility may own and mutate an artifact. Domains, sources, places, object families, and lifecycle stages refine that responsibility inside the root; they do not create new top-level authorities.

[!IMPORTANT]This page is an orientation map, not an implementation, policy, release, or publication record. Canonical repository bytes, accepted ADRs, Directory Rules, contracts, schemas, policy, tests, lifecycle records, and release decisions outrank wiki prose.

Verified snapshot

Field

Value

Repository

[bartytime4life/Kansas-Frontier-Matrix](https://github.com/bartytime4life/Kansas-Frontier-Matrix)

Branch inspected

main

Evidence checkpoint

[00cef47ab0ffd1725d69efc7c01554703567fb3e](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/00cef47ab0ffd1725d69efc7c01554703567fb3e)

Checked

2026-08-07

Wiki source

[docs/wiki/Repository-Map.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/wiki/Repository-Map.md)

Placement authority

[Directory Rules](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/directory-rules.md), adopted by [ADR-0029](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/adr/ADR-0029-adopt-directory-governance-standard-v2.md)

The repository changes frequently. Re-check the current tree, path-level README, tests, workflows, and emitted artifacts before relying on a current-behavior claim.

Current top-level map

Kansas-Frontier-Matrix/
├── .github/        GitHub platform automation, templates, and review routing
├── apps/           deployable applications
├── artifacts/      compatibility-only generated output; no trust authority
├── catalog/        deprecated containment root; frozen to new trust writes
├── configs/        non-secret configuration profiles and templates
├── connectors/     source acquisition and admission edges
├── contracts/      semantic meaning, invariants, and interface obligations
├── control_plane/  machine governance projections and indexes
├── data/           lifecycle and accountability instances
├── docs/           human doctrine, decisions, architecture, and guidance
├── examples/       runnable public-safe demonstrations
├── fixtures/       deterministic valid, invalid, denied, and golden inputs
├── infra/          deployment and exposure infrastructure
├── migrations/     versioned migrations and rollback definitions
├── packages/       reusable non-deployable implementation
├── pipeline_specs/ declarative pipeline definitions
├── pipelines/      executable lifecycle transformations
├── policy/         allow, deny, restrict, hold, and abstain rules
├── release/        release, correction, withdrawal, and rollback decisions
├── runtime/        bounded runtime composition and local adapters
├── schemas/        machine-checkable shapes
├── scripts/        thin operational helpers
├── src/            conditional Python distribution facade; decision held
├── tests/          executable conformance evidence
└── tools/          validators, generators, builders, and operators

The canonical or platform roots are .github/, apps/, configs/, connectors/, contracts/, control_plane/, data/, docs/, examples/, fixtures/, infra/, migrations/, packages/, pipeline_specs/, pipelines/, policy/, release/, runtime/, schemas/, scripts/, tests/, and tools/.

artifacts/, catalog/, and src/ are visible because the repository must preserve compatibility, evidence, and migration history. Their presence does not grant them canonical authority.

How the roots fit together

Governance and meaning

Root

Owns

Does not own

[.github/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/.github)

GitHub Actions, templates, CODEOWNERS, platform integration

KFM truth, policy, evidence, or release authority

[docs/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs)

Human doctrine, ADRs, architecture, domain guidance, runbooks, registers, sources, standards, and wiki source

Executable code, schemas, policy code, lifecycle payloads, receipts, proofs, or releases

[control_plane/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/control_plane)

Machine-readable governance projections, indexes, and registers

Human doctrine or runtime truth

[contracts/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/contracts)

What an object means; semantic invariants and interface obligations

Machine validation shape or admissibility decisions

[schemas/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/schemas)

Machine-checkable object shapes and constraints

Semantic authority or policy approval

[policy/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/policy)

Allow, deny, restrict, hold, redact, generalize, and abstain rules

Canonical data or implementation logic outside policy

Implementation and operation

Root

Owns

Typical examples

[apps/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/apps)

Deployable services, user interfaces, CLIs, consoles, and workers

Explorer Web, Governed API, review console, CLI, workers

[packages/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/packages)

Reusable, non-deployable implementation

Shared libraries and domain-neutral components

[connectors/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/connectors)

External-source acquisition and admission-edge behavior

Source-specific adapters and bounded fetch logic

[pipelines/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/pipelines)

Executable lifecycle transformations

Normalize, validate, compile, and emit candidate outputs

[pipeline_specs/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/pipeline_specs)

Declarative pipeline definitions

Watcher and transformation specifications

[runtime/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/runtime)

Bounded runtime composition and local adapters

Provider/runtime integration that remains behind governed interfaces

[tools/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/tools)

Repository validators, generators, builders, inspectors, and operators

Schema validators, catalog emitters, governance checks

[scripts/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/scripts)

Thin operational wrappers

Small entry-point helpers that do not own business meaning

[configs/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/configs)

Reviewed non-secret configuration

Development, local, test, and MapLibre configuration

[infra/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/infra)

Deployment and exposure infrastructure

Service, network, storage, and environment definitions

[migrations/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/migrations)

Versioned structural or data migrations and rollback definitions

Forward and reverse migration steps

Evidence, testing, and release

Root

Owns

Boundary

[data/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data)

Lifecycle instances, registries, receipts, proofs, catalog/triplet projections, published carriers, and accountability records

A filename or folder does not itself prove promotion or release

[fixtures/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/fixtures)

Reusable deterministic inputs

Fixtures are test evidence, not source authority

[tests/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/tests)

Executable conformance evidence

A passing test proves only its declared scope

[release/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/release)

Release, correction, withdrawal, and rollback decisions

Release decisions remain separate from lifecycle bytes and build output

[examples/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/examples)

Runnable public-safe demonstrations

Examples must not become hidden production or canonical paths

The trust path

The repository's central operating model is:

external source
  -> connectors/
  -> data/raw/
  -> data/work/ or data/quarantine/
  -> pipelines/ + tools/ + policy/
  -> data/processed/
  -> data/catalog/ and data/triplets/
  -> release/ decisions, correction, and rollback support
  -> data/published/ public-safe carriers
  -> apps/governed-api/
  -> apps/explorer-web/ and other governed clients

This is a responsibility flow, not proof that every edge is fully implemented or deployed. Public clients must not use RAW, WORK, QUARANTINE, restricted, canonical-internal, or direct model-runtime stores as their normal path.

Data lifecycle map

The canonical lifecycle shorthand is:

RAW -> WORK / QUARANTINE -> PROCESSED -> CATALOG / TRIPLETS -> PUBLISHED

Lane

Purpose

[data/raw/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/raw)

Preserved source capture or immutable source reference before normalization

[data/work/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/work)

Candidate normalization and analysis under review

[data/quarantine/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/quarantine)

Material held for unresolved rights, sensitivity, identity, quality, or policy

[data/processed/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/processed)

Validated domain products not yet made public merely by placement

[data/catalog/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/catalog)

Governed catalog and discovery projections

[data/triplets/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/triplets)

Relationship and graph projections

[data/published/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/published)

Released public-safe carriers after governed closure

[data/registry/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/registry)

Source, dataset, layer, rights, sensitivity, and related registry instances

[data/receipts/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/receipts)

Auditable process memory

[data/proofs/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/proofs)

Evidence and proof support

[data/rollback/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/data/rollback)

Rollback-supporting data records; release decisions remain under release/

[!CAUTION]The current data/ tree also contains legacy, support, and drift-prone siblings, including multiple triplet spellings. Do not treat path presence as canonicality. Read [data/README.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/data/README.md) and the adopted Directory Rules before adding or moving data.

Main application entry points

These directories were present at the evidence checkpoint. Presence does not prove deployment, production readiness, release, or public availability.

Application

Repository entry point

Explorer Web map-first shell

[apps/explorer-web/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/apps/explorer-web)

Governed API

[apps/governed-api/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/apps/governed-api)

Review console

[apps/review-console/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/apps/review-console)

Command-line application

[apps/cli/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/apps/cli)

Administrative application

[apps/admin/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/apps/admin)

Background workers

[apps/workers/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/apps/workers)

Start with [apps/README.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/README.md) and the README inside the target application.

Documentation entry points

Need

Start here

Governing doctrine

[docs/doctrine/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/doctrine)

Accepted and proposed decisions

[docs/adr/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/adr)

Cross-system architecture

[docs/architecture/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/architecture)

Domain guidance

[docs/domains/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/domains)

Operational procedures

[docs/runbooks/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/runbooks)

Drift and verification records

[docs/registers/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/registers)

Source documentation

[docs/sources/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/sources)

Standards profiles

[docs/standards/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/standards)

Reviewable GitHub Wiki source

[docs/wiki/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs/wiki)

Domain-as-lane pattern

A domain is a bounded knowledge lane, not a new repository root. Hydrology, for example, may appear under several responsibility owners:

docs/domains/hydrology/                    human guidance
contracts/domains/hydrology/               semantic meaning
schemas/contracts/v1/domains/hydrology/    machine shape
policy/domains/hydrology/                  admissibility and exposure rules
fixtures/.../hydrology/                    deterministic examples
tests/domains/hydrology/                   executable conformance
pipelines/.../hydrology/                   lifecycle transformations
data/raw/hydrology/                        source captures
data/work/hydrology/                       candidates under review
data/processed/hydrology/                  validated products
data/catalog/hydrology/                    catalog projections
data/published/hydrology/                  released public-safe carriers

These paths illustrate the responsibility pattern. Verify exact current conventions and adjacent README contracts before creating a path.

Placement decision protocol

Before creating, moving, renaming, or deleting a repository path:

Classify the artifact. Is it human documentation, a machine register, contract, schema, policy, executable, data instance, release decision, test, fixture, configuration, migration, example, or generated output?

Identify exactly one authority owner. If two responsibilities would need to edit it independently, return SPLIT.

Choose the candidate root. Use responsibility, not topic name or producer convenience.

Apply exclusions. Check lifecycle, execution role, exposure, mutability, retention, and public-boundary rules.

Add scope only after choosing the root. Domain, source, geography, Focus Mode, seam, and object-family segments come later.

Search existing homes. Check canonical, compatibility, generated, legacy, and deprecated paths.

Check dependency direction. A correct-looking location with a forbidden dependency is still nonconforming.

Emit one finite result. PLACE, SPLIT, MIGRATE, MIRROR, HOLD, or DENY.

“Probably here” is not a governed placement result.

Compatibility, deprecated, and conditional roots

Root

Current posture

Rule for contributors

[artifacts/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/artifacts)

Compatibility/generated-output transition; non-authoritative

Use only for declared regenerable output lanes; never place receipts, proofs, release decisions, canonical data, or published truth here

[catalog/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/catalog)

Deprecated containment and redirect root; no new trust writes

Route catalog projections to data/catalog/, triplets to data/triplets/, and release decisions to release/

[src/](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/src)

Conditional active Python packaging facade; long-term decision held

Do not grow it into a second shared-library or application root; substantial reusable code belongs in packages/

Do not create another compatibility root, promote one of these roots, or retire one without the required accepted decision, dependency inventory, migration plan, correction path, and rollback evidence.

Find the right starting point

Task

Begin with

Understand the project

[README.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/README.md) and [Architecture](https://github.com/bartytime4life/Kansas-Frontier-Matrix/wiki/Architecture.md)

Prepare a contribution

[CONTRIBUTING.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/CONTRIBUTING.md)

Decide where a file belongs

[Directory Rules](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/directory-rules.md) and the target root README

Add a user-facing app or service

apps/

Add reusable implementation

packages/

Add a source adapter

connectors/

Define object meaning

contracts/

Define machine shape

schemas/

Add an allow/deny/restrict rule

policy/

Add deterministic examples

fixtures/

Add executable conformance

tests/

Add a validator, generator, or builder

tools/

Add a transformation

pipelines/ and, when declarative, pipeline_specs/

Add lifecycle or accountability instances

the correct data/ lane

Add release, correction, withdrawal, or rollback decisions

release/

Report a vulnerability or unsafe exposure

[SECURITY.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/SECURITY.md)

What a path does not prove

A file's existence does not prove completeness, deployment, operational use, or public availability.

A schema-valid object is not automatically evidence-supported, rights-cleared, policy-allowed, reviewed, released, or public-safe.

A passing test or workflow proves only its declared scope.

A file under data/published/ is not a governed release unless the required evidence, policy, review, manifest, correction, and rollback closure exists.

A map layer, tile, graph projection, index, dashboard, screenshot, story, 3D scene, or AI response is a downstream carrier—not sovereign truth.

A wiki page, README, badge, commit, pull request, merge, or GitHub release is not itself KFM publication authority.

Wiki placement and maintenance

docs/wiki/ belongs under docs/ because it explains the project to humans. The native GitHub Wiki is a separate repository and a derived public projection, not a new KFM authority root.

The safe flow is:

docs/wiki/ reviewed source
  -> feature branch and pull request
  -> review and merge
  -> explicit native-wiki synchronization
  -> readback, correction, and rollback if required

See [Wiki Maintenance](https://github.com/bartytime4life/Kansas-Frontier-Matrix/wiki/Wiki-Maintenance.md) for synchronization, drift detection, and rollback.

Authority references

[Repository README](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/README.md)

[Accepted ADR-0029](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/adr/ADR-0029-adopt-directory-governance-standard-v2.md)

[Directory Rules](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/directory-rules.md)

[Contributing guide](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/CONTRIBUTING.md)

[data/README.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/data/README.md)

[apps/README.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/README.md)

[docs/wiki/README.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/wiki/README.md)

Last verified: 2026-08-07 against main@00cef47ab0ffd1725d69efc7c01554703567fb3e. Later repository state requires re-verification.