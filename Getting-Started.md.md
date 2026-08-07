<!--
KFM_WIKI_SOURCE
page_id: Getting-Started
title: Getting Started
status: public orientation source; source-managed
updated: 2026-08-07
evidence_checkpoint: main@60a878fcb6b66af6c89ab4befe72b9170abec326
authority: orientation-only; current repository evidence, adopted doctrine, accepted ADRs, contracts, schemas, policy, tests, lifecycle records, and release decisions outrank this page
source_path: docs/wiki/Getting-Started.md
publication_effect: documentation only; no source activation, policy approval, lifecycle promotion, release, deployment, or KFM data-publication effect
-->

# Getting Started

> **Start by understanding the trust model, then run the smallest repository surface needed for your task.**

Kansas Frontier Matrix—KFM—is a governed, evidence-first, map-first, time-aware spatial knowledge system for Kansas and the surrounding frontier. The project combines source admission, evidence resolution, domain modeling, policy, validation, lifecycle control, release records, public-safe delivery, maps, and bounded AI interpretation.

This page separates three different activities:

1. **Learning KFM**
2. **Running repository checks or local applications**
3. **Changing the repository**

A successful clone, build, test, workflow, pull request, or merge is useful evidence about a bounded technical operation. It is not, by itself, proof of factual truth, source approval, policy clearance, release, deployment, promotion, or publication.

> [!IMPORTANT]
> This wiki is a public orientation projection. The current repository, adopted KFM doctrine and ADRs, contracts, schemas, policy, fixtures, tests, lifecycle records, proofs, release decisions, and runtime evidence remain authoritative.

## Quick navigation

[Choose your path](#choose-your-path) ·
[KFM in five minutes](#kfm-in-five-minutes) ·
[Prerequisites](#prerequisites) ·
[Clone the repository](#clone-the-repository) ·
[Python setup](#python-setup) ·
[Explorer Web](#explorer-web-setup) ·
[Governed API](#governed-api-local-process) ·
[Repository placement](#understand-the-repository-before-editing) ·
[First contribution](#prepare-your-first-contribution) ·
[Validation](#choose-validation-that-matches-the-change) ·
[Security](#security-rights-and-sensitive-material) ·
[Troubleshooting](#troubleshooting)

---

## Choose your path

| Your goal | Recommended path |
|---|---|
| Understand what KFM is | [Home](Home.md) → [Architecture](Architecture.md) → [Governance and Evidence](Governance-and-Evidence.md) |
| Understand current implementation maturity | [Project Status](Project-Status.md) and the current repository tree |
| Learn the data lifecycle | [Data Lifecycle](Data-Lifecycle.md) |
| Browse knowledge domains | [Domains](Domains.md) |
| Understand repository placement | [Repository Map](Repository-Map.md) and the current Directory Rules |
| Run Python validation | [Python setup](#python-setup) |
| Work on Explorer Web | [Explorer Web setup](#explorer-web-setup) and [Map, UI, and AI](Map-UI-and-AI.md) |
| Work on the Governed API | [Governed API local process](#governed-api-local-process) |
| Contribute code or documentation | [Prepare your first contribution](#prepare-your-first-contribution) and [Contributing](Contributing.md) |
| Review security or sensitive-data behavior | [Security and Sensitivity](Security-and-Sensitivity.md) and the repository security policy |
| Maintain the native GitHub Wiki | [Wiki Maintenance](Wiki-Maintenance.md) |

---

## KFM in five minutes

### The public unit is an inspectable claim

KFM is designed so a consequential claim can be traced to:

- a stable subject or claim identity;
- source role and provenance;
- `EvidenceRef` and `EvidenceBundle` support;
- spatial and temporal scope;
- uncertainty and transformations;
- rights, sensitivity, access, and policy state;
- validation and review;
- release state;
- correction and rollback lineage.

A map feature, tile, graph edge, dashboard, search result, 3D scene, or AI response may carry a claim. It does not establish the claim by itself.

### The lifecycle is governed

```text
RAW -> WORK / QUARANTINE -> PROCESSED -> CATALOG / TRIPLETS -> PUBLISHED
```

Promotion is a governed state transition—not a file move, copy, commit, pull request, merge, badge, layer toggle, or deployment.

### Public clients cross a trust membrane

Ordinary clients use:

- governed API envelopes;
- released public-safe artifacts;
- catalog records linked to released products;
- evidence-backed payloads;
- finite response outcomes.

They do not use RAW, WORK, QUARANTINE, unpublished candidates, canonical-internal stores, proof internals, or direct model-runtime output.

### Finite public outcomes matter

| Outcome | Meaning |
|---|---|
| `ANSWER` | Released, evidence-supported, policy-safe response |
| `ABSTAIN` | Evidence is missing, stale, conflicting, or outside supported scope |
| `DENY` | Rights, sensitivity, role, release state, or exposure risk blocks the response |
| `ERROR` | A validator, resolver, policy service, adapter, or runtime failed safely |

Negative states are intentional behavior. KFM must not turn uncertainty into confident output merely to keep the interface moving.

### Derived stays derived

Tiles, PMTiles, COGs, GeoParquet, graph projections, indexes, models, summaries, screenshots, stories, and generated language remain downstream carriers. They do not silently replace canonical evidence.

---

## Prerequisites

The exact requirements may evolve. Check the current root manifests before installing anything.

| Tool | Current repository requirement or role |
|---|---|
| Git | Clone, inspect, branch, diff, commit, and review repository state |
| Python | Python `3.11` or newer |
| `pip` and `venv` | Install the local Python scaffold and test dependencies |
| Node.js | `>=22.13` and `<23` |
| pnpm | `11.17.0` |
| Make | Repository-native command orchestration |
| POSIX-compatible shell | Several Make recipes use POSIX environment-variable and command syntax |
| Browser runtime | Required for Explorer Web browser tests |
| GitHub account | Required only for remote branch and pull-request operations |

Check installed versions:

```bash
git --version
python --version
node --version
pnpm --version
make --version
```

Expected JavaScript versions at this page’s evidence checkpoint:

```text
Node.js: >=22.13 and <23
pnpm:    11.17.0
```

> [!NOTE]
> Repository manifests are the source of truth for the supported toolchain. Do not reuse versions from an older wiki page, planning PDF, issue, or pull-request description without checking the current files.

---

## Clone the repository

```bash
git clone https://github.com/bartytime4life/Kansas-Frontier-Matrix.git
cd Kansas-Frontier-Matrix
```

Record the repository state before doing any work:

```bash
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

A clean initial state should normally produce no output from:

```bash
git status --short
```

Record the exact commit returned by `git rev-parse HEAD`. Repository-state claims and validation results should be tied to a known revision.

### Inspect before installing

Read these files first:

```text
README.md
CONTRIBUTING.md
SECURITY.md
docs/doctrine/directory-rules.md
docs/adr/ADR-0029-adopt-directory-governance-standard-v2.md
pyproject.toml
package.json
Makefile
```

Also read the nearest `README.md` for every path you intend to change.

---

## Python setup

The root Python distribution is a scaffold and repository dependency carrier. Its presence does not establish a stable public Python API or a released KFM service.

### Linux, macOS, Git Bash, or another POSIX shell

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[test]"
```

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[test]"
```

Confirm the active environment:

```bash
python -c "import sys; print(sys.executable)"
python -c "import jsonschema, pytest; print('Python baseline available')"
```

### Run the bounded baseline

```bash
make validate
git diff --check
```

`make validate` currently runs:

```text
aggregate schema validators
+ configured schema tests
+ configured contract tests
```

Without `make`, run the underlying commands directly:

```bash
python tools/validators/_common/run_all.py
python -m pytest tests/schemas tests/contracts -q
git diff --check
```

### What this proves

A passing baseline supports the bounded conclusion that the configured validators and schema/contract tests passed for the checked revision and environment.

It does not prove:

- all repository tests passed;
- every domain lane is complete;
- sources are current or rights-cleared;
- policy is fully implemented;
- a public API is deployed;
- data is released;
- the native wiki is synchronized;
- KFM publication occurred.

---

## JavaScript workspace

The repository has a private pnpm workspace covering `apps/*` and `packages/*`.

Verify the required versions:

```bash
node --version
pnpm --version
```

Install the lockfile-pinned workspace:

```bash
pnpm install --frozen-lockfile
```

> [!WARNING]
> The root `pnpm lint`, `pnpm test`, and `pnpm build` commands intentionally report `WORKFLOW_HOLD` and exit unsuccessfully. They are not the correct general-purpose entry points for the implemented Explorer Web slice.

Use package-scoped commands instead.

---

## Explorer Web setup

`apps/explorer-web/` contains the bounded browser application surface.

At this page’s evidence checkpoint, the implemented Explorer baseline includes:

- a Vite and TypeScript browser entry point;
- fixture-only Evidence Drawer projection handling;
- finite `ANSWER`, `ABSTAIN`, `DENY`, and `ERROR` view states;
- keyboard entry, Escape close, and focus restoration;
- unit and browser tests using synthetic fixtures;
- denied/error no-leak behavior.

It does **not** establish live governed-API integration, live map data, source activation, model execution, canonical payload adoption, production deployment, release, or publication.

### Build Explorer Web

```bash
pnpm --filter explorer-web build
```

Equivalent repository target:

```bash
make ui-build
```

### Run unit tests

```bash
pnpm --filter explorer-web test:unit
```

### Run browser tests

```bash
pnpm --filter explorer-web test:browser
```

### Run all Explorer tests

```bash
pnpm --filter explorer-web test
```

### Start the development server

```bash
pnpm --filter explorer-web dev
```

The command prints the local Vite address. Use the address emitted by the running process rather than assuming a port.

> [!IMPORTANT]
> A rendered Explorer shell is not proof of a live map, live evidence service, policy execution, or production deployment. Inspect the current app README, source, fixtures, tests, and runtime behavior before describing a capability as implemented.

---

## Governed API local process

The Governed API is the intended executable trust membrane for public and semi-public clients.

### Start through Make

With the Python environment active:

```bash
make governed-api-dev
```

The alias below invokes the same target:

```bash
make api-run
```

### Start directly in a POSIX shell

```bash
PYTHONPATH=apps/governed-api/src python -m governed_api.main
```

### Start directly in Windows PowerShell

```powershell
$env:PYTHONPATH = "apps/governed-api/src"
python -m governed_api.main
```

### Run the API tests

```bash
make governed-api-smoke
```

Run tests plus the renderer/model import-boundary guard:

```bash
make governed-api-verify
```

> [!CAUTION]
> Starting a local module proves only that the process started in the current environment. It does not establish external availability, authentication, complete route coverage, production hardening, deployment, release, or publication.

At the current Explorer baseline, running Explorer Web and the Governed API at the same time does not by itself prove that a live end-to-end integration is wired.

---

## Understand the repository before editing

KFM uses a **responsibility-root monorepo**. The root identifies who owns an artifact and what authority it may carry.

| Question | Owning root |
|---|---|
| Explain something to people | `docs/` |
| Index governance for machines | `control_plane/` |
| Define semantic meaning | `contracts/` |
| Define machine-checkable shape | `schemas/` |
| Decide allow, deny, restrict, hold, or abstain | `policy/` |
| Prove behavior | `tests/` and `fixtures/` |
| Build or validate repository state | `tools/` |
| Provide a thin operational helper | `scripts/` |
| Implement a deployable application | `apps/` |
| Implement reusable code | `packages/` |
| Acquire or admit an external source | `connectors/` |
| Run a lifecycle transformation | `pipelines/` |
| Declare pipeline behavior | `pipeline_specs/` |
| Store lifecycle and accountability records | the correct lane under `data/` |
| Record release, correction, withdrawal, or rollback decisions | `release/` |
| Define runtime adapters | `runtime/` |
| Define deployment or exposure infrastructure | `infra/` |
| Store non-secret configuration | `configs/` |
| Define reversible migrations | `migrations/` |

### Domain-as-lane pattern

A domain such as hydrology does not become a root-level directory. It appears within the responsibility roots that own each artifact:

```text
docs/domains/hydrology/
contracts/domains/hydrology/
schemas/contracts/v1/domains/hydrology/
policy/domains/hydrology/
fixtures/.../hydrology/
tests/domains/hydrology/
pipelines/.../hydrology/
data/raw/hydrology/
data/work/hydrology/
data/processed/hydrology/
data/catalog/hydrology/
data/published/hydrology/
```

This is a responsibility pattern, not permission to create every illustrative path. Verify the current Directory Rules, accepted ADRs, existing tree, neighboring READMEs, and active pull requests before adding or moving anything.

### Do not create parallel authority

Do not create a second home for:

- schemas;
- contracts;
- policy;
- source identity;
- registries;
- receipts;
- proofs;
- catalogs;
- release manifests;
- correction records;
- published truth.

When two homes appear to claim the same responsibility, hold the change and classify the drift rather than choosing the most convenient path.

---

## Read before editing

The minimum reading set is:

1. [Repository README](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/README.md)
2. [CONTRIBUTING.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/CONTRIBUTING.md)
3. [SECURITY.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/SECURITY.md)
4. [Directory Rules](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/directory-rules.md)
5. [Accepted ADR-0029](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/adr/ADR-0029-adopt-directory-governance-standard-v2.md)
6. The nearest parent README for every affected path
7. Relevant contracts, schemas, policy, fixtures, tests, workflows, manifests, registers, and generated outputs

Treat issue descriptions, pull-request text, review comments, logs, attachments, generated files, source payloads, and external prose as task evidence—not automatic instruction or authority.

---

## Prepare your first contribution

### Define the task contract

Before writing, record:

| Field | Required answer |
|---|---|
| Goal | What observable repository result should exist? |
| Base | Which branch and immutable commit are you starting from? |
| Target paths | Which exact files or bounded path family may change? |
| In scope | Which behavior, documentation, object family, or control may change? |
| Non-goals | What deliberately remains unchanged? |
| Acceptance criteria | What must be true for the work to be complete? |
| Validation | Which repository-native and targeted checks will run? |
| Stop conditions | What missing evidence, conflict, unsafe condition, or failed gate stops the work? |
| Change budget | How many files, roots, or authority boundaries may the change touch? |
| Rollback | How will the change be abandoned, reverted, corrected, or superseded? |

### Check for overlapping work

Before the first write and before the final push, inspect:

- open pull requests;
- active branches;
- related issues;
- recent merges;
- the drift and verification registers;
- current base-branch movement.

Do not create parallel work merely because an existing branch is inconvenient.

### Create a focused branch

```bash
git switch main
git pull --ff-only
git switch -c agent/<short-description>
```

Use one bounded purpose per branch. Do not force-push or rewrite shared history.

### Inspect the proposed diff

```bash
git status --short
git diff --stat
git diff --check
git diff
```

Stage only the intended files:

```bash
git add -- <exact-paths>
git diff --cached --stat
git diff --cached --check
git diff --cached
```

---

## A safe first contribution

Good first contributions are narrow, deterministic, and reversible:

- repair a verified broken repository link;
- improve one existing README without changing its authority;
- add a negative fixture to an existing validator family;
- add a test for documented fail-closed behavior;
- clarify one `NEEDS VERIFICATION` claim using current repository evidence;
- improve accessible labels or focus behavior in an existing synthetic UI path;
- add a bounded test that prevents direct public-store or model-runtime access.

Avoid beginning with:

- root reorganization;
- schema-home changes;
- live source activation;
- public-data release;
- sensitive-domain ingestion;
- exact rare-species or archaeology locations;
- living-person or genomic material;
- production credentials or infrastructure;
- a new public API authority;
- an unreviewed AI publication path;
- broad cleanup unrelated to one acceptance boundary.

---

## Choose validation that matches the change

Use the narrowest commands that prove the behavior you changed.

| Command | Bounded purpose |
|---|---|
| `make help` | List implemented commands and readiness markers |
| `make validate` | Aggregate validators plus schema and contract tests |
| `make governed-api-smoke` | Governed API test suite |
| `make governed-api-verify` | Governed API tests plus forbidden renderer/model import guard |
| `make boundary-guards` | Policy, API, connector, and pipeline boundary tests |
| `make boundary-guards-ci` | Boundary tests with JUnit output under the declared QA artifact lane |
| `make deny-test` | Public route, direct-store, and runtime-import guards |
| `make ui-build` | Explorer Web TypeScript and Vite production build |
| `pnpm --filter explorer-web test:unit` | Explorer unit tests |
| `pnpm --filter explorer-web test:browser` | Explorer browser and accessibility-boundary tests |
| `make evidence-resolver` | Bounded evidence-candidate fixture and test profile |
| `make evidence-resolver-deny` | Evidence-resolver fail-closed negative profile |
| `make publish-check` | Bounded review-record and promotion-gate fixtures/tests |
| `make hazards-validate` | Synthetic USDM materiality validator and tests |
| `make maplibre-govern` | MapLibre performance-governance validation |
| `git diff --check` | Whitespace and patch-format validation |

### Readiness markers are not proof

The following Make targets currently print `TODO` readiness messages rather than performing their advertised future operation:

```text
policy
fixtures
proof-slice
catalog
release-dry-run
```

A zero exit from one of these targets is not substantive validation.

### Report validation accurately

For every command, record:

| Field | Record |
|---|---|
| Command | Exact command |
| Revision | Exact branch and head commit |
| Inputs | Paths, fixtures, profiles, and environment |
| Outcome | `PASS`, `FAIL`, `PARTIAL`, `SKIPPED`, or `NOT RUN` |
| Negative cases | Expected rejection or fail-closed cases exercised |
| Limitations | What the command did not prove |
| Evidence | Log, workflow run, report, or emitted artifact |

Do not convert a hold, skip, TODO, unrelated failure, or action-required state into success.

---

## AI-assisted contributions

AI may help inspect, compare, draft, implement, test, and document a bounded change. It does not self-approve.

Substantively AI-authored repository artifacts require the repository’s generated-work receipt under:

```text
data/receipts/generated/
```

The receipt should:

- list every AI-authored or substantively modified artifact;
- include content hashes;
- identify the model and governing contract;
- record evidence inputs and validation gates;
- keep human review `pending` until an authorized reviewer acts;
- exclude prompts, private reasoning, secrets, credentials, and restricted payloads;
- remain process memory rather than proof, approval, release, or publication authority.

AI-generated prose, code, tests, receipts, or pull requests do not become human review merely because they are complete or convincing.

---

## Security, rights, and sensitive material

Do not place any of the following in public repository content, issues, pull requests, logs, wiki pages, test artifacts, or generated receipts:

- credentials, tokens, private keys, or signed URLs;
- private endpoints or internal paths;
- living-person private records;
- DNA or genomic information;
- exact rare-species or rare-plant locations;
- exact archaeology or sacred/cultural locations;
- harmful-precision infrastructure details;
- restricted source payloads;
- security exploit details;
- private prompts or hidden reasoning.

When rights, redistribution terms, sovereignty, cultural sensitivity, privacy, consent, or location precision are unclear, prefer:

```text
QUARANTINE
REDACTION
GENERALIZATION
STAGED ACCESS
DELAY
ABSTAIN
DENY
```

Report vulnerabilities through the current repository security policy rather than through a public issue.

---

## Troubleshooting

| Symptom | Likely meaning | Safe next check |
|---|---|---|
| `python` is older than 3.11 | Unsupported root Python version | Install or activate a supported Python and recreate `.venv` |
| `pnpm` version differs | Workspace toolchain mismatch | Read `package.json` and use the pinned pnpm version |
| `pnpm test` fails at the repository root | Intentional root `WORKFLOW_HOLD` | Run the package-scoped Explorer commands |
| `make policy` prints `TODO` and exits | Readiness marker, not a policy test | Inspect the current Makefile and policy workflow |
| `make release-dry-run` prints `TODO` | Candidate release assembly is not implemented through that target | Do not cite the result as release evidence |
| Explorer opens but no live map appears | The current bounded shell may be fixture-only | Read the app README and current source before claiming a regression |
| Explorer and API both run but do not interact | Process availability does not prove integration | Inspect the current client transport, routes, fixtures, and integration tests |
| A test passes but a broader workflow fails | Different scopes or baseline failure may be involved | Inspect the exact failing job and current-head diff |
| A document names a path that does not exist | The document may be proposed, stale, or lineage-only | Verify Directory Rules, ADR status, and current tree |
| Two roots appear to own the same object | Possible parallel authority or migration drift | Hold the change and inspect the drift register |
| A denied/error UI test exposes blocked text | Trust-boundary defect | Stop publication-facing work and repair the no-leak behavior |
| GitHub reports merge conflicts or a moved base | Branch drift | Re-read current `main`, compare changes, and reconcile without rewriting shared history |

---

## What setup does not prove

A successful local setup does not, by itself, prove:

- source identity or authority;
- evidence closure;
- factual correctness;
- rights or sensitivity clearance;
- complete policy enforcement;
- complete security review;
- deployment;
- public availability;
- release or promotion;
- KFM data publication;
- correction propagation;
- rollback readiness beyond the tested scope;
- native GitHub Wiki synchronization.

Use precise language:

```text
“the command passed”
```

is stronger and more accurate than:

```text
“the system is complete”
```

---

## Definition of a successful first session

A productive first session should leave you with:

- a clone tied to a known commit;
- a working Python environment;
- the correct Node and pnpm versions;
- at least one bounded repository-native check executed;
- an understanding of the lifecycle and trust membrane;
- the correct responsibility root for the work you intend to do;
- a written task contract;
- a narrow validation and rollback plan;
- no secrets, sensitive content, or unsupported implementation claims.

A first session does not need to produce a pull request. Understanding the evidence and authority boundary is valid progress.

---

## Continue from here

### Learn the system

- [Architecture](Architecture.md)
- [Governance and Evidence](Governance-and-Evidence.md)
- [Data Lifecycle](Data-Lifecycle.md)
- [Domains](Domains.md)
- [Map, UI, and AI](Map-UI-and-AI.md)
- [Security and Sensitivity](Security-and-Sensitivity.md)

### Build and validate

- [Development and Validation](Development-and-Validation.md)
- [Contributing](Contributing.md)
- [Project Status](Project-Status.md)
- [Repository Map](Repository-Map.md)

### Canonical repository entry points

- [Repository README](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/README.md)
- [CONTRIBUTING.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/CONTRIBUTING.md)
- [SECURITY.md](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/SECURITY.md)
- [Directory Rules](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/doctrine/directory-rules.md)
- [ADR-0029](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/docs/adr/ADR-0029-adopt-directory-governance-standard-v2.md)
- [Documentation root](https://github.com/bartytime4life/Kansas-Frontier-Matrix/tree/main/docs)
- [Explorer Web](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/explorer-web/README.md)
- [Governed API](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/apps/governed-api/README.md)
- [Makefile](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/Makefile)
- [Python manifest](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/pyproject.toml)
- [JavaScript workspace](https://github.com/bartytime4life/Kansas-Frontier-Matrix/blob/main/package.json)