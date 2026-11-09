# Plan: wiki for the 2.x beta, and the fncli bootstrap docs

Status: DRAFT plan, 2026-11-09. Lives on the `beta` branch of the wiki repo only. Do not merge it into `master`: a file on master becomes a public wiki page.

Update, 2026-11-09: the pages are written on `beta`, with two changes to the plan below. The 2.x pages take the plain names (no `Beta-` prefix) and the old pages are renamed `1.x-<name>`, under "1.x (older)" in the sidebar. The 2.x pages are full pages in the style of the old ones, not 10 to 30 line pointers. Delete this file before `beta` is merged into `master`.

## 1. Where the earlier wiki work stands

- **Nothing was drafted.** The earlier session (2026-10-29) read all 17 pages and wrote a plan, then was put on hold. No `Beta-` pages, no edits, no branch, nothing pushed. The wiki's `master` is unchanged since 2026-10-26.
- **No wiki drafts exist** in any code branch (checked every local and remote branch for wiki files), in the stashes, or in the other worktrees. The temporary clone from that session is gone.
- **The only 2.x text ever on the wiki** was `Beta-Dagster-Rewrite.md` (added 2026-08-05, deleted 2026-10-26 in the DuckDB commit). It is still in git history (`b710f3f^`) and is 1011 lines about the pre-nexus Dagster beta: Flask backend, hand-made secrets. Use it only for tone; the facts are old.
- **The branches named `split/06-docs` and `split/12-architecture-docs`** are the ADR and diagram work, now in the repo as `project/decisions` and `docs/architecture`. They are not wiki work.
- **The earlier plan's steps** (2026-10-29):
  1. Build an "all open PRs merged" base branch.
  2. Quick wins (default mismatch, missing env template vars, dead scripts), then a single dev guide `docs/DEVELOPING.md` and a prod-like local deploy.
  3. Write the beta wiki source under `docs/wiki/` in the repo, with a script that publishes it to the wiki. `Beta-` pages beside the 1.x pages, sidebar split "Beta (2.x)" and "Legacy (1.x)".
  4. fncli named contexts and profiles (its own PR).
  5. Prod gaps (CI nexus images, issuer, chart lock, schema; backups and monitoring as docs). Needs a talk first.
- **What has happened since:** steps 1 and 4 are overtaken. The base is now the dagster line, Flask is gone (nexus-api), fncli config became bootstrap files (ADRs 0025-0030), and `FRESH_SETUP.md`, `SETUP_GIT_APPS.md` and `docs/schemas/` exist. Step 3 as written (copy the docs into `docs/wiki/`) is replaced by section 4 below: short wiki pages that point to the repo docs.

## 2. The wiki today (master, 18 files)

The whole wiki describes chart 1.x (Flask, Keycloak, Task Controller). No page mentions Dagster, nexus-api, Gitea, git-driven tasks, or fncli. The repo's `main` is still chart 1.21.0, the 2.0.0 chart is on the dagster branches.

| Page | Last change | State against 2.x |
|---|---|---|
| Home | 2026-08-25 | Wrong: lists a Flask backend and the Task Controller. Rewrite |
| Architecture | 2026-08-25 | Wrong: Flask, Task Controller, `fn-controller` namespace. Rewrite |
| Prerequisites | 2026-06-08 | Mostly right (cluster, Postgres, storage, CRDs). Light edit |
| Deploy-Core | 2026-06-08 | Wrong: 1.x values (`backend`, "v1.5.0+"). No `nodeId`, `db.*`, Dagster |
| Deploy-Azure / AWS / On-Premises | 2026-06-08 | Storage and TLS steps still useful (DEPLOYMENT.md says so). Mention the Task Controller. Light edit |
| Deploy-GCP | 2026-09-30 | Same |
| Post-Deploy-Testing | 2026-10-26 | Wrong: creates a dataset by hand, registers a container registry, submits a task by API. Replace with the git-driven first task |
| Helm-Values-Reference | 2026-10-26 | Wrong: 1.x keys (`backend`, `task-controller`, `token`) |
| Using-The-API | 2026-10-26 | Wrong: registries, users, `token_transfer`, 1.x routes. 2.x has `/global/*` and `/projects/*` |
| Datasets | 2026-10-26 | DuckDB and SQLite, 1.21.0. Neither exists in 2.x code (no references in `dagster/app` or `nexus/api`) |
| Analytics-Container-Development | 2026-10-26 | Wrong: `db_query`, DuckDB, `resources`. The 2.x contract is `ARTIFACT_PATH`, dataset env, `spec` and `run.json` |
| User-Roles, Task-Review | 2026-06-08 | Not in 2.x. Roles: only admin versus a normal login, with authorization detached from DAR and Keycloak (ADR 0017). Task review: no references in the 2.x code |
| Outbound-connection-only-mode | 2026-06-08 | Not in 2.x. Replaced by trigger and results repositories |
| Installing-ArgoCD | 2026-06-09 | Probably fine. Check the 2.x values (`db.createPasswordSecrets`) |
| _Sidebar | 2026-10-26 | 1.x only |

Removed things named in the wiki: the **Flask** backend (Home, Architecture), the **Task Controller** (Architecture, Deploy-Azure/GCP/On-Premises, Helm-Values-Reference, Post-Deploy-Testing, Outbound mode, Task-Review), **DuckDB/SQLite** (Datasets, Analytics container, Helm values, API). The wiki never mentioned pypipes, the old fncli setup commands or env-var setup.

## 3. The repo docs today (branch `fncli-declarative-config`, 2026-11-09)

Current and usable as the source:
- `DEPLOYMENT.md` (2.x chart, local and production, versions). Overlaps `FRESH_SETUP.md` on "run it locally".
- `MANAGEMENT.md`, "Set up with the API" and "Run the first task". Its "Using fncli" section is stale (below).
- `SETUP_GIT_APPS.md` (GitHub App, Gitea OAuth). Its commands use paths that are moving (below).
- `docs/architecture/*`, `docs/schemas/spec.schema.json` and `run.schema.json`, ADRs 0001-0030, `project/QA/*`.

Out of date, in this order of importance:
1. **Everything that names a bootstrap file, `open-pr`, `bootstrap/node.yaml`, `requests/` or `experiments/projects/NAME/`.** The layout change in progress renames these: `bootstrap/context.yaml` (node and defaults), `globals-*.yaml` plus `projects/*.yaml`, `triggers/` and `fncli trigger` (replacing `open-pr`), and `experiments/NAME/`. Affected: `FRESH_SETUP.md` (steps 6-9, and its `TODO(verify)` lines), `MANAGEMENT.md` ("Using fncli", the UC1 line), `SETUP_GIT_APPS.md` (step 4), `dagster/fncli/README.md` (quick start, Demo, Real experiments, Layout lists `actions.py`), `dagster/fncli/EXAMPLES.md`, `DESIGN-node-file.md`, `PLAN-experiment-bootstrap.md`, `project/QA/*` and `project/TESTING.md` (`open-pr`, `TEST_*`), and two ADRs: 0027 (Decision and Consequences still say `node.yaml` and `requests/`, while the row in `docs/README.md` already says "context file") and 0028 (Decision and Consequences still name `bootstrap.yaml` and `project.env`; the file is now `experiments/NAME/dataset.yaml`).
2. **Root `README.md`.** Draws the 1.x picture (container registry check, Common API, Keycloak) and sends readers to the wiki pages `Run-Locally` and `How-to-deploy`, which were deleted on 2026-06-08. It lists `SETUP_GIT_APPS.md` but not `FRESH_SETUP.md`, `DEPLOYMENT.md` or `MANAGEMENT.md`.
3. **ADR 0024** says "Status: proposed, not built", but the token minting is built and has e2e tests.
4. **`docs/README.md`** points at `dagster/README.md`, which is an empty file, and does not list `MANAGEMENT.md`, `FRESH_SETUP.md` or `SETUP_GIT_APPS.md`.
5. **`.env` setup:** `FRESH_SETUP.md` step 4 still has you set `TEST_PR_IMAGE` in `.dev.env` (and says to leave the other `TEST_*` lines), while ADR 0025 says bootstrap files replace the `TEST_*` setup. Settle it with the layout change.
6. **No researcher-facing doc exists in the repo** for the task spec file, the results pull request or the task container contract. Only the schemas and ADRs 0002 and 0013.

`PYPIPES_EXIT_CODE` in the QA docs is fine: the demo image still reads it. Only the old `pypipes/` directory is gone.

## 4. The plan

**Rule:** a wiki page is 10 to 30 lines: what it is, who it is for, and a pointer to the repo doc. No copied commands, so nothing drifts. Where a doc does not exist yet, write it in the repo first (versioned with the code and its schema tests), then point to it.

**Keep the 1.x pages as they are** (clients still run 1.x; DuckDB/SQLite went in on 2026-10-26). Add `Beta-` pages beside them. Nothing is deleted now.

### New pages (all `Beta-`, 2.x)

| Page | Says | Points to |
|---|---|---|
| Beta-Overview | What 2.x is, "beta, not supported", the one-paragraph flow, what is not in beta (task review, DAR, registries, audit, DuckDB/SQLite, Task Controller), component table | `docs/architecture/flows.md`, `docs/README.md` (ADR index) |
| Beta-Deploy | Prerequisites in four lines, external Postgres, required `nodeId`, Dagster switched on, sensors start stopped, no in-place upgrade from 1.x, platform storage and TLS pages | `DEPLOYMENT.md` (production, upgrade, versions) |
| Beta-Set-Up-A-Project | Admin order: secrets, provider, repositories, dataset, project, enable | `MANAGEMENT.md` (API steps), `SETUP_GIT_APPS.md` |
| Beta-Try-It-Locally | The kind cluster and the `fncli apply` then `fncli demo` walk | `FRESH_SETUP.md`, `dagster/fncli/README.md` |
| Beta-Researcher-Guide | Write a spec file, merge a pull request, get a results pull request | new repo doc (below), `docs/schemas/*.json` |
| Beta-Task-Containers | The container contract for image authors | new repo doc (below) |
| Beta-Operations | Dagster UI by port-forward only, sensors, health checks, troubleshooting, known issues | `MANAGEMENT.md` ("Checking on it"), `project/QA/known-issues.md` |
| Beta-API | Where the API reference lives and how to log in | nexus-api `/docs`, `nexus/api/openapi.json` |

Beta-Helm-Values is not a page yet: the chart README is 89 lines and has no value reference. Point Beta-Deploy at the example values in `DEPLOYMENT.md` step 5 and `values.yaml`; a generated reference (helm-docs) is a later option.

### Repo docs to add first (small PR on the code repo)

- `docs/TASK_SPEC.md`: which file counts, fields, rejections, with the schema and an example.
- `docs/RESULTS.md`: branch and folder layout, `results.zip`, `spec.json`, `run.json`, failure and retry.
- `docs/TASK_CONTAINERS.md`: `ARTIFACT_PATH`, dataset env, string values, non-root, network, exit code.
- Check each against the code at the time; the old (pre-interface) facts in the earlier notes are out of date.

### Edits to existing wiki pages (small)

- **Home:** a short 2.x block at the top pointing to Beta-Overview; the 1.x text stays below, labelled "1.x (current release)".
- **Every 1.x page that is wrong for 2.x** (Deploy-Core, Post-Deploy-Testing, Helm-Values-Reference, Using-The-API, Datasets, Analytics-Container-Development, Architecture, User-Roles, Task-Review, Outbound mode): one banner line, "This page is for chart 1.x. For 2.x see Beta-...".
- **Platform pages** (Azure, AWS, GCP, On-Premises, ArgoCD, Prerequisites): keep as shared. Remove the Task Controller lines for 2.x, check the storage and TLS values exist in the 2.0.0 chart, and add the 2.x extras only where they differ.

### Sidebar

Three groups: **Beta (2.x)** (the eight new pages), **Shared** (Prerequisites, platform deploy pages, ArgoCD), **Legacy (1.x)** (the rest, unchanged). Home stays at the top.

### Retire later, not now

When the last client is on 2.x: delete the 1.x-only pages and the banners, drop the `Beta-` prefix, and make Beta-Overview the Home. Rename needs a redirect line on the old names, because the repo's `README.md` and external pages point at wiki page names.

### Order

1. **Wait for the layout change to land** (context file, `triggers/`, `fncli trigger`, `experiments/NAME/`), then bring the repo docs up to it (list in section 3, item 1). The wiki pages must not name any path or command that is still moving.
2. Fix the small repo doc faults: root `README.md` (dead wiki names, 1.x picture, missing docs), ADR 0024 status, `docs/README.md`, the empty `dagster/README.md`.
3. Write the three new repo docs (spec, results, containers). Check against the code and the schemas.
4. Write the eight `Beta-` pages as short pointers. Check every URL.
5. Edit Home, add the banners, replace the sidebar.
6. Publish to a throwaway fork's wiki first, click the sidebar, check no page points at a missing URL. Then push to `master`.

## 5. Decisions needed from the user

1. **Beside or instead?** Keep 1.x pages and add `Beta-` pages (recommended, since `main` is still 1.21.0 and 1.x clients exist), or replace the wiki at the 2.0.0 release.
2. **Which branch do the wiki pages point to?** `main` has the 1.x docs; the 2.x docs are on the dagster branches. Options: the dagster branch for now, then `main` after the merge. Wiki URLs on a moving branch break on rename.
3. **Where do the spec, results and container docs live?** In the repo (recommended, tested with the schemas, wiki points) or only in the wiki.
4. **Is there a 1.x to 2.x upgrade path?** The old beta page said none was guaranteed. The wiki must say something.
5. **Who else edits the wiki?** `master` gets edits from others (last 2026-10-26). Agree who may restructure it, and tell them before the sidebar changes.
