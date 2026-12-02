---
title: PLX-Delivery – from a tested commit to a running or published artifact
short_title: PLX-Delivery
description: The pipeline of an app repo, one job of the repo verbs and one of the deploy verb; the workflows the templates render and those package and operations repos mount; environment branches and promotion; how an image and a package are published; what the deploy verb does; where the jobs run, the runner hosts and the caches they share; and what happens when a deploy is red.
code: PLX-Delivery
maturity: standard
binds: repo
depends: [PLX-Repo]
consumes: [PLX-App, PLX-Host, PLX-Environment]
order: 17
---

A CI/CD system needs state (what exists), events (something changed), and procedures (make it so).
Plexus puts state in git, takes events from a forge someone else operates, and runs only stateless procedures.
This module is everything between a tested commit and a running container or a published package: the verbs a pipeline runs, the workflows that mount them, the branch model that decides what runs where, where the jobs run and the caches they share, and the recovery when a deploy fails.

It binds a repo, and each section says which kind: an app repo publishes images and deploys them, a package repo publishes packages, the operations repo deploys third-party apps and publishes nothing.
The app's side of being deployed, the compose file, the healthcheck, the Dockerfile and the image's name, is [PLX-App](../contracts/app.md); the host's side is [PLX-Host](../contracts/host.md).


## § 1 The verbs and the jobs

> - `PLX-Delivery/ReleaseVerified`: A release, run by the pipeline or by hand, MUST publish only content that has passed `test` and, for an app, the app's `e2e`, and MUST deploy only an artifact so published.

A pipeline runs two kinds of verb.
The repo verbs are root mise tasks of the repo ([§ 3 PLX-Repo](../contracts/repo.md)), which a job runs in a checkout exactly as a developer runs them, in the order of the gates: `test`, which runs `check` first, then `build`, `e2e` and `publish`.
`publish` puts the repo's tested artifacts into a registry: in an app repo each app's image (§ 4), in a package repo its packages (§ 5); the operations repo's is empty.
`deploy` is the one delivery verb, a command of `plx` ([PLX-CLI](cli.md)), the same for every repo, and no repo has a task for it: it launches a published image where the operations repo's inventory places the app (§ 6).
`deploy` never builds: the operations repo deploys images it never built, a rollback re-launches an image published long ago, and a re-run deploys the same artifact again.
Whatever operates on a repo without having written it reaches it only through these verbs (`PLX-Repo/OperatorBoundary`); the incantations behind them are the repo's own.

What has been done is decided by content, never by a diff.
Every task behind the repo verbs is keyed by Turbo's hash of its inputs, and a task whose hash a cache already holds is replayed from there (§ 8); `publish` is the one task never replayed.
An app's image is found in the registry by the hash of the app's `build` task (§ 4).
The same inputs are therefore built once and tested once, whatever branch or run asks: a run on content already seen replays `check`, `test`, `build` and `e2e`, and its `publish` only adds the commit's tag to each image.
That an image was tested follows from the order of the steps in one job, and nothing records it: `publish` runs only once `test`, `build` and `e2e` have passed in that job, on the same machine.
Hand-run, `publish` publishes what the checkout holds, and `deploy` deploys the image the commit names.


## § 2 Workflows and the pipeline

> - `PLX-Delivery/NoControlPlane`: A tenant MUST NOT operate its own CI control plane.
> - `PLX-Delivery/Forge`: The forge SHOULD be GitHub, used as the hosted service and not self-hosted.
> - `PLX-Delivery/GeneratedWorkflows`: A tenant repo SHOULD carry only the workflows its templates generate.
> - `PLX-Delivery/NoWorkflowLogic`: A tenant repo MUST NOT carry logic in workflow YAML.

This section binds every repo that mounts a verb on the forge.
A workflow is a mount, named after the occasion that runs the verbs, and a step of it is one command: logic lives in `plx-ci` and `plx`, never in workflow YAML.

**An app repo** carries three workflows, which `repo-turbo` renders in full.
None of them calls a reusable workflow or an action of `plexus-ms`, so none carries a Plexus version, and the `plx` and `plx-ci` pins in the repo's `mise.toml` are the one version its CI runs.
The pipeline is two jobs.
The job `repo` runs the repo verbs in one checkout, with these steps: the checkout, mise, `plx-ci setup repo`, then `mise run test`, `mise run build`, `mise run e2e` and `mise run publish`, as far as its workflow goes.
The job `deploy` runs `plx deploy`, after `plx-ci setup deploy` and a checkout of the operations repo.

| Workflow | Started by | The job `repo` runs | Then |
|---|---|---|---|
| `on_commit` | a push to any branch but `main` and `develop` | `test` | – |
| `on_pr` | a pull request, tested as the merge result | `test`, `build`, `e2e` | – |
| `on_push` | a push to `main` or `develop`, or a run by hand | `test`, `build`, `e2e`, `publish` | the job `deploy` |

Where a suite fails, the job keeps the suites' `test-results/` as an artifact of the run for five days, readable by whoever can read the repository.
Turbo decides inside the one job what runs and what is replayed, and `publish` decides for each app whether its image is built (§ 4).
`plx-ci setup` is the one step that prepares a job: the logins to the forge's registries, where the caches are, joining the overlay on a forge runner, and the secrets a later step is handed (§ 8).
Actions of third parties appear where a step needs one, the checkout, mise and the upload of the artifact, each pinned by the template to a commit.

`on_commit` runs `test` on a branch before a pull request exists, so that a failing check or test is known early and nothing is built for work in progress; where the developer's machine writes the shared cache, a push whose hook ran the same `test` costs the job a replay (§ 8).
`on_pr` adds the build and the suites, and publishes nothing.
Neither starts a run for a change to nothing but Markdown, and the next run that does start loses nothing, since the hashes see past it.
`on_push` has no paths filter: the forge counts a branch created at a commit the repo already knows as a push of no files, and a filtered workflow would start nothing for it.
A newer push to the same ref cancels a running job `repo`, `publish` included, in all three workflows, since nobody waits for the older commit's verdict.
The job `deploy` is never cancelled, since a deploy cut off between migrate and up would strand the host; it is queued per branch, at most one running and the newest waiting.

**A package repo and the operations repo** mount the verbs through the reusable workflows of `plexus-ms/tooling`, named with a leading underscore and referenced by the version tag:

| Repo, template | Workflows |
|---|---|
| Package repo, `repo-turbo` with `publishes_packages` | `on_pr` (`test`, the changeset guard, and the `changeset` mount where `updates` is listed beside `repo-turbo`), `on_push` (`test`, then the package shape of `publish`, on its trunk) |
| Operations repo, `repo-operations` | `on_commit` and `on_pr` (`test`), `deploy` (the third-party apps under `apps/`) |
| Any repo, `updates` beside its repo template | `plx-update` ([§ 3 PLX-Updates](updates.md)) |

A job of theirs that runs a repo's own code asks for a `repo` slot, and one that does not for a `delivery` slot (§ 8).
A package repo's `main` admits nothing but pull requests, so it has no `on_commit`, and its "version packages" branch is pushed with the workflow token, which starts no workflow of its own.
The operations repo's `main` takes an operator's direct pushes, which `on_commit` checks, and its `deploy` deploys every app under `apps/` on every push that touches `apps/` (§ 6).

GitHub Actions *is* a control plane, but one someone else operates, with git as input; that is the allowed shape.
A runner host of the tenant's own (§ 8) is none either: the forge holds the runs and schedules the jobs, and the host executes the job it is handed and keeps no record of it.
The forge is tier-0 for deploys, so a forge outage means no automated deploys; running systems keep running, git is distributed, and the verbs stay hand-runnable, so it costs deploy availability, never data.
Not self-hosting avoids *operating* tier-0, not *depending* on it, and leaving GitHub means rewriting a few YAML files and keeping every verb.


## § 3 Environment branches and promotion

> - `PLX-Delivery/EnvironmentBranches`: An app repo MUST use environment branches: `main`→`production`, `develop`→`staging`.
> - `PLX-Delivery/OperationsTrunk`: The operations repo SHOULD have a single `main`, its environments being inventory groups, never branches.
> - `PLX-Delivery/NoAppChangesets`: An app repo MUST NOT use changesets.
> - `PLX-Delivery/HotfixBackMerge`: A hotfix, branched from `main` and merged to `main`, MUST be back-merged `main → develop` immediately.
> - `PLX-Delivery/FastForwardPromotion`: Promotion MUST be a fast-forward of `main` to `develop`, so that `main` carries no merge commits of its own.
> - `PLX-Delivery/PromotableDevelop`: `develop` MUST stay promotable; unfinished or still-soaking work lives on feature branches, never parked on `develop`.
> - `PLX-Delivery/NoSelectivePromotion`: Selective promotion (cherry-picks, path-restricted merges) MUST NOT be used.
> - `PLX-Delivery/SingleMonorepo`: A tenant SHOULD start with a single web monorepo (one repo holding `apps/` and `packages/` for one web ecosystem) and add a further app repo only for a product that persistently needs a release cycle of its own.

This section binds app repos.
`production` and `staging` are the environment names a deploy asks the platform inventory for ([PLX-Environment](../contracts/environment.md)).
Staging and production may share a VM or take one each, since both sit inside one tenant's trust domain and [PLX-Tenancy](../contracts/tenancy.md) partitions tenants, not environments.
An app release has no version number to reconcile: a release is an image keyed by git SHA, and the deploy that follows is keyed by the same SHA.
"Promote staging to prod" is fast-forwarding `main` to `develop` (`git push origin origin/develop:main`, the `promote` task the template ships), never a merge commit.
A merge commit on `main` is a commit `develop` does not know, so every later promotion would have to merge again; a fast-forward keeps `main` a pointer into `develop`'s history, and git refuses the push when it would be anything else.
The hotfix back-merge is what keeps the fast-forward possible: after it, `main` is an ancestor of `develop` again.
Release tooling built for registries (changesets) has nothing to version in an app repo, which is why it is excluded outright; packages version by different physics (§ 5), and the two models are never mixed.

Which host an environment *is*, is inventory, not convention: `main`→`production` and `develop`→`staging` name environments, and the deploy verb is the one place that maps a branch to its environment.
The binding, which VM, which inventory record, which domain, lives in the operations repo's inventory ([§ 3 PLX-Platform](platform.md)), one record per app and environment.
The job `deploy` reads it from a checkout of the tenant's operations repo, made with a token of the tenant's GitHub App ([PLX-Environment](../contracts/environment.md)).
An app without a record in an environment has no deployment there, and a push to that environment's branch publishes its image and deploys nothing.
The operations repo itself needs no environment branches because it has no release cycle of its own to promote: staging and prod are two inventory groups in one file, and a playbook run targets one of them.

The model: **the unit of deployment is the app; the unit of promotion is the repo.**
A release acts per app and on content: an app whose inputs, its own directory plus every workspace package it depends on, did not change is neither built nor redeployed.
A merge to an environment branch releases every app into that environment and builds exactly the ones whose inputs changed.
A docs-only merge builds nothing, a change to a test alone builds and deploys nothing, a `packages/ui` change rebuilds its dependents, and an unchanged app's image is found in the registry, tagged with the new commit, and left running where the host already serves it.
The decision is a content hash per app, Turbo's hash of the app's `build` task (§ 4).
That one definition covers merge commits, squash merges, multi-commit direct pushes and force-pushes identically, stateless and without bookkeeping.
Promotion builds nothing that `develop` built: an app whose image exists for the promoted tree is tagged and deployed from it, and only an app whose inputs on `main` differ from everything the registry has seen is built again.
The hashing is the tools', not YAML logic: Turbo hashes the build, and `publish` looks the hash up in the forge registry (§ 4).

Promotion is the whole repo: `develop → main` asserts *everything on `develop` is prod-ready*.
Selective promotion would put on prod a repo state that never existed on staging, destroying the one guarantee environment branches exist to give.

Two boundaries of the model.
The operations repo has no release cycle: its ops side is not an app, and applying it is a playbook run by an operator, never by CI ([§ 1 PLX-Platform](platform.md)); the third-party apps it holds *are* apps, which its `deploy` deploys from `main` (§ 6).
And the escape valve is a repo split, not a process patch: two products in one tenant that *persistently* need independent release cadences go to two repos, inside the same org and on the same contract, and promotion never becomes partial.


## § 4 Publishing an image

This section binds app repos.
An app's image is a copy of the output its `build` left, named by its commit and by the hash of its build (`PLX-App/ImageName`), in the tenant's forge registry under the tenant's own organisation.
It is pushed with the job's own forge token, never with a token that crosses an organisation.
`publish` runs each app's `publish` script after the app's `build`, in the job and on the machine where `e2e` ran against the same output; the script of an app from `app-nextjs` is `plx-ci image`, which:

- reads `<hash>` from the build output, where the build ID is Turbo's hash of the app's `build` task, and runs no Turbo dry run;
- where the registry holds `build-<hash>`, adds the commit's tag to that image and builds nothing;
- where it does not, builds the image from the output directory with the app's Dockerfile and pushes it under both tags.

No app writes the registry check or the build itself.
The image is built for linux/amd64, through the runner host's BuildKit service where the job has `BUILDKIT_HOST` (§ 8) and through the runner's own Docker elsewhere, and no layer cache is kept in a registry.
The Dockerfile is what makes the image; nothing assembles one without it.
The headers of `plx-ci image` and of its build in `tooling` state the steps and what the image's manifest holds.

A lockfile change or a force-push rebuilds nothing whose inputs did not change, and a change to tests alone publishes nothing new, since test files are not inputs of `build` ([§ 2 PLX-JS](js.md)).
The registry is the one place that says whether an image exists: the image is no Turbo task, so the cache and the registry cannot disagree, and the arrangement holds for a stack without Turbo.
Nothing starts the image or its compose file before the staging deploy; the deploy's healthcheck and rollback are the image's check (§ 6).

The build happens outside Docker, and the Dockerfile of `app-nextjs` only copies the one directory it left into a Debian slim base pinned by digest ([§ 7 PLX-App](../contracts/app.md), [§ 3 PLX-JS](js.md)), so the image cannot differ from what `e2e` tested.
That output runs only on the platform it was built on, so `plx-ci image` refuses to build an image from it on a machine other than Linux x64.
A repo has one server-actions key for all its apps, the field `server-actions-key` of the item `repo_<repo>` in the vault `<owner>-ci`; `plx-ci setup` reads it, and the `build` and `publish` steps are handed it and no other step is.
The key is no input of the hash and lies in plain text in the output, so in the trusted cache and in every image; development machines never get it, and a new key is taken together with a change that moves the build hash.
The same hash restores the same output from the cache; two builds that miss it are not byte-equal, and differ in Next's preview-mode keys, prerendered pages and traces.
Publishing for one platform (amd64) is the default; multi-arch is a deferred decision with a trigger (§ 6.7 PLX).

An app whose Dockerfile is not from the template builds itself, in stages, from a context that `turbo prune --docker` makes, so that its image is independent of the other apps' dependencies.
Its `publish` script is `plx-ci image --pruned`, whose source in `tooling` states how the context is completed to the layout of the repo root.
The server-actions key and the npmrc of the tenant's private packages reach such a build as BuildKit secrets, never as build arguments.
On a runner host such a build runs on the BuildKit service, whose layer cache every job of the host shares (§ 8).
Its Dockerfile therefore bakes no secret into a layer, and a step that reads a secret through a mount may be served from the cache of another job's build, made with that job's secret.

Images accumulate in the forge's registry unboundedly, each under its commit, which rollback and re-deploys rely on.


## § 5 Publishing a package

This section binds package repos.
Packages are published into a registry keyed by semver, and that different physics wants a different branch model from the apps'.
A package repo is trunk-based on a single `main`, versioned and published by **changesets**, which accumulates changeset files on one branch and bumps them in one pull request there; a second long-lived branch would force reconciling version numbers on every release.
Changeset files have random names and the bump is one central step, so simultaneous feature branches never conflict and never double-publish.
The repo's `publish` task is `changeset publish`, which builds nothing, so `build` runs before it; the workflow on the trunk builds and publishes in steps of its own.

How a release runs:

- **Two phases.** Changesets accumulate on `main`; `changesets/action` opens a "version packages" pull request that bumps versions and writes changelogs; merging it publishes.
  The only manual step is recording a changeset with each publishable change; versioning and publishing run in CI, never locally.
  `on_pr` runs `test` plus a `changeset status` guard that fails when a publishable change ships without a changeset; an empty changeset records a no-release change.
  The "version packages" branch is exempt from the guard: `changeset version` builds it by consuming the changeset files it releases.
  Changesets formats nothing it writes (`"format": false` in `.changeset/config.json`), since Biome formats no Markdown there and changesets would start it in a way pnpm cannot run.
- **The bot's changesets.** The update bot writes no changesets, so its branches are exempt from the guard, which counts any file changed under a package's directory and so would trip on a devDependency bump that owes no release.
  They get their changeset from `plx changeset`, mounted on the bot's pull requests by `_changeset.yml`, which `on_pr` calls only where `updates` is listed beside `repo-turbo`, and committed to the bot's branch under an author the bot ignores ([§ 2 PLX-Updates](updates.md)).
  A moved runtime dependency owes a patch, a moved peer range a major, a devDependency nothing; the verb's header in `tooling` states the rule in full, which is the ecosystem's (pnpm's `update --changeset` applies the same one).
  It holds because a package declares what it ships: nothing is bundled into a published artifact, so a release of a dependency releases its dependents through the declared graph.
- **Token-less via OIDC.** Publishing to npm authenticates through GitHub OIDC *trusted publishing* (`id-token: write`), not a stored npm token, which also makes provenance automatic.
  A package cannot be registered as a trusted publisher until it exists, so each package's **first** publish is a one-time manual `npm publish`, token-authenticated and therefore *without* provenance; the attestation chain starts at the second release.
- **Tags and GitHub Releases are automatic:** `changeset publish` tags each `@plexus-ms/<pkg>@x.y.z`, the action pushes them and cuts a Release from the changelog.
  The release branch (`main`) is protected by a ruleset requiring the pull request's checks; keep it that way, since this is what stands behind the upstream guarantees (§ 1.6 PLX).

A `@plexus-ms/*` package is tenant-neutral methodology, never substance; this is the standard's guardrail and it binds every publish.
A tenant publishing packages of its own ([§ 1 PLX-Updates](updates.md)) takes the same shape, into the forge's package registry instead of npm: the template's answer `package_registry` is `github`.
The packages are private to the tenant, carry the tenant's forge organisation as their scope, which that registry requires, and name the registry in their `publishConfig`.
`publish` authenticates with the workflow's own token (`packages: write`), so there is no stored token here either, no trusted publisher to register and no manual first publish.
A repo that installs such packages says so with the answer `private_packages_scope`.
The template then maps the scope to the registry in `pnpm-workspace.yaml`, exempts it from the release age there and in the update bot's rules ([§ 2 PLX-Updates](updates.md)), and grants the repo's workflows `packages: read`.
No repo holds a token for reading: a CI job writes its own token into a user-level npmrc of its own, which an app's own Dockerfile receives as a BuildKit secret for its installs (§ 4), and a developer keeps one in `~/.npmrc`.
The forge grants a workflow of another repo read access per package, by hand in the package's settings, so a new package is granted to each repo that installs it; a missing grant fails the install with a 403.
A package is built before it is published: its `exports` name compiled files, with a `default` condition so that `require` resolves them as well, and the relative imports in the output carry `.js`.
The consumer of a published package compiles nothing of it.

A change to a package is published before its consumer takes it, since a consumer's CI installs only what the registry has; where the consumer has to prove the change first, `on_push` started by hand on the package repo's branch with a dist-tag publishes that branch's pending changesets as snapshot versions under the tag.

In development no release stands between a package and the app that uses it.
`plx umbrella up`, run in the directory that holds the clones, makes that directory one pnpm workspace over them, links each dependency to the clone whose version its range admits, and rebuilds the linked packages on every change through their `dev` scripts; `plx umbrella down` deletes what it generated.
The repos' lockfiles are untouched in between, CI never sees the umbrella, and the verb's header in `tooling` states how settings are merged.

Code utilities start in `@plexus-ms/std`, the standard *library* ("the standard" alone always names PLX itself), and a concern graduates to its own package once it has its own audience or release cadence.
Tool configs bundle into `@plexus-ms/config` as subpath exports (`@plexus-ms/config/biome`, `/tsconfig`, …), each a one-line `extends` target, because they share one audience and one cadence and each separate package costs a manual bootstrap publish.
Packages follow semver, enforced by changesets: a breaking change is a major bump, and its changeset carries a migration note so the changelog doubles as the upgrade guide.
Application plumbing, the "standardize boundaries" edges, is extracted into a package when a second app needs the same plumbing, never speculatively from the first (§ 4.6 PLX).

The initiative's packages live in `plexus-ms/libraries`, which does not carry the Plexus version (§ 1.5 PLX): npm semver via changesets is its versioning.
It is generated from `repo-turbo` like a tenant's web repo and takes its arrangement by taking Plexus versions.
`plx` and `@plexus-ms/lib` live in `tooling` and carry the Plexus version instead, because they run around an app and are never imported by one; `@plexus-ms/config` is a library, since an app's manifests depend on it.


## § 6 Deploy semantics

This section binds every repo that deploys: app repos through their pipeline, the operations repo for the third-party apps under its `apps/`.
It describes what the shared deploy verb (`plx deploy`, [PLX-CLI](cli.md)) does, so the contract requirements riding on it ([`PLX-App/Healthcheck`](../contracts/app.md), [§ 9.2 PLX-App](../contracts/app.md)) make sense.
The verb's behaviour is documented here rather than required; the contracts it serves are what carry requirements.

```
deploy(host, tenant, app, image_ref):
  render compose.yaml from the invoking checkout, pinning image_ref
  → ssh, one line of shell per step, printed verbatim by --dry-run
        → stage the rendered file next to the one currently serving
        → docker compose pull                # against the staged file
        → docker compose run --rm migrate   # only if the file declares it;
                                            # same image, idempotent, roll-forward-only
        → swap the staged file into place, keeping the previous one
        → docker compose up -d
        → wait for the app service's healthcheck
        → on failure: restore the previous file, docker compose up -d, alert
```

The verb renders the app's `compose.yaml` from the invoking checkout onto the host, pinning the image ref in place of `${PLEXUS_DEPLOYMENT_IMAGE}`, and the commit in place of `${PLEXUS_COMMIT_SHA}` where it is given one and the file uses the placeholder ([§ 3 PLX-App](../contracts/app.md)).
Before staging, it refuses a rendered file whose app service declares no `healthcheck` (`PLX-App/Healthcheck`), which it could never see turn healthy, and never reaches the host.
A failure anywhere before the swap, a pull or a migrate, leaves the host exactly as it was, so the previous release keeps serving from its own compose file; the failing job is the alert.
The verb ends without pulling or restarting when the host already serves the app from the same rendered file, healthy.
A ref that names the image already live is the same deployment: a release tags every app's image with its commit, an unchanged app's among them, so the verb compares the images and not their refs.
The commit an app is handed is left out of the comparison too, and the host keeps the one it shows.
A promotion therefore restarts only the apps whose image or compose file changed, and the operations repo's deploy of every app on every push restarts only the one that changed.

The verb reads everything from git (the compose file) and from the host (`docker ps` is runtime truth) and stores nothing.
"Which version is live" is the running container's image, queryable from reality, and equally the image pinned in the compose file the host serves from.
Rollback needs no memory across runs: the verb keeps the previous compose file until the run ends, and the image it pins is still in the host's cache.
The rollback path never pulls: it has to work while the registry is down or a tag has been pruned, so it re-launches the cached image under the compose file it was serving from.

The wait is deadline-based, not one-shot: the verb waits until the app service's container reports `healthy` to Docker or a deadline expires (reference: ~60 s), so a transient blip inside the window is absorbed.
A down database fails the deploy, correctly, since the new code cannot serve, and the ensuing rollback is harmless by idempotence; the verb acts on *whether* the app service turned healthy, never on *why* not.
The alert is deliberately minimal: hand-run, it is the verb's nonzero exit and its stderr; mounted in CI, the failing job *is* the alert, surfaced however the forge notifies.
A richer channel is an observability concern (§ 12.4 PLX).

Rollback's limit: it re-ups the previous image; it never reverses a migration.
By the time the healthcheck fails, `migrate` has already run, and the old code comes back up against the new schema.
That is sound only because the stateful profile makes it sound: every migration is backward-compatible with the release currently in production (`PLX-App/Stateful/ExpandContract`).
For the rare deploy that deliberately breaks that discipline, reverting is a restore from backup, not a re-up.

A *first* deploy has no previous compose file: if the app service does not turn healthy, the verb fails loudly, and bringing a new app up is the operator's supervised act.
`compose up -d` re-creates containers in place, so every deploy costs a few seconds of downtime, the accepted trade at this scale; zero-downtime choreography is a deferred decision with a trigger (§ 6.9 PLX).

The verb has a fence, and crossing it takes a deliberate, documented decision: no persistent state, no daemon, no UI, no reconciliation loop, no provisioning of platform resources at deploy time.
Anything outside it is an existing tool's job or an architecture change; whatever answers zero downtime, it stays a verb, not a reconciler.

The verb has two forms and three callers.
An app repo's job `deploy` runs the form for a whole repo, `plx deploy --inventory <path>`, in a checkout of the commit: it takes the environment from the branch, and deploys every app under `apps/` that has a record in that environment, each as the image `PLX-App/ImageName` names for the commit, all at once.
Each app's narration is printed as one block, and the run ends with one line per app, `✓` or `✗`, and fails if any app failed; one app's failure stops no other's deploy, and an app without a record is named in one line and deployed nowhere.
The operations repo's `deploy` runs the form for one app, for each third-party app under its `apps/`, from `main`, with the image already pinned in the committed file, each app's target looked up in the inventory by the `deploy-targets` verb.
An app under `apps/` whose record sits in an inventory file without a `plexus_deploy_target` fails that job, which names the app and the file: the repo holds the app to deploy it, and a silent omission would report a deploy that never ran.
Hand-run, it is `plx deploy deploy@host app --image <ref>` from any checkout that has the compose file, or `plx deploy --environment <name> --inventory <path>` for every app of a checkout.
`plx -n deploy …` prints every ssh line it would run, which is what makes a forge-less deploy possible, with or without the tool.
The deploy host is substance: the inventory record's `plexus_deploy_target` ([PLX-Environment](../contracts/environment.md)).
It is reached over the tenant's overlay network or a public forward, whichever the tenant's platform provides (§ 8).


## § 7 Failed deploys and recovery

> - `PLX-Delivery/PromotionFreeze`: While a staging deploy is red, `develop → main` MUST NOT be merged.
> - `PLX-Delivery/Recovery`: Recovery from a failed deploy MUST be a re-run of the failed job or a hand-run deploy of the same artifact, never an empty commit.

A failed deploy parks promotion, and recovery is named, not improvised.
The changed set carries no memory, so the pipeline never *rediscovers* a failed deploy.
After the rollback and alert (§ 6), the environment branch is ahead of what actually runs, and the next unrelated merge will not close the gap.
Closing it is the operator's move, using mechanisms that already exist: re-run the failed job (same SHA, same artifact) once the cause is fixed, or invoke the hand-runnable deploy verb directly.
A red staging deploy directly falsifies `develop`'s prod-readiness, hence the promotion freeze.


## § 8 Where the jobs run

> - `PLX-Delivery/PrivateRunners`: A runner of the tenant's own MUST serve only that tenant's private repos.
> - `PLX-Delivery/CIVault`: CI's credentials MUST live in the vault `<owner>-ci` ([§ 3 PLX-Secrets](secrets.md)), read with one service account token, the one CI secret a repo holds, and reach a workflow in no other way; the one exception is the credentials of the tenant's GitHub App, which a repo that reads nothing else from the vault MAY hold on the forge instead, as the variable `GH_CLIENT_ID` and the secret `GH_PRIVATE_KEY`.
> - `PLX-Delivery/TrustedCache`: A key of the tenant's cache buckets MUST NOT be held outside its runner hosts and the vault they read it from, and a token of a trusted cache server MUST NOT be held outside the runner hosts, CI's vaults and CI's jobs; a development machine or an agent session MAY hold the token of a shared cache server.

This section binds every repo that mounts a verb on the forge, and the tenant that keeps runner hosts and caches.
Three questions of the template decide where a repo's jobs run and what they reach, each answered per repo and a fact rather than a secret:

- the **strategy** (`ci_strategy`): `github`, the forge's runners, or `byom`, slots on runner hosts of the tenant's own;
- the **overlay** (`ci_overlay`), how a deploy reaches the app hosts;
- the **cache host** (`turbo_cache_host`), the runner host that serves the tenant's caches on the overlay.

The repo variable `CI_STRATEGY` overrides the strategy for the next run.
While the tenant's runner hosts are down, `CI_STRATEGY=github` puts the next run on the forge's runners without a commit, and deleting it is the way back.

**Slots.**
A runner host runs container slots of two kinds, named for the jobs they run, and a job asks for one by its label, `ci-repo` or `ci-delivery`; under `github` it asks for `ubuntu-latest`.
A `repo` slot runs a repo's own code, the job `repo` of an app repo among it.
It shares the host's tool caches and pnpm store with the other `repo` slots, holds the tokens of the host's cache servers, and never holds the deploy key.
A `delivery` slot runs `deploy` and nothing of a repo's code, mounts nothing another job can write, and holds no cache token.
A job on a `repo` slot can therefore change a tool or a stored package that a later job there runs, a build that holds the trusted cache's token and the server-actions key among them; that is accepted inside CI, which is the trusted cache's boundary, since no `repo` slot holds the deploy key.
The role `actions_runners` takes the slots as a map by kind, each with a count and a memory cap, and its defaults in `tooling` say how a slot registers: just in time, for one job in a fresh container of the environment image, so that nothing registered outlives its job and no registration token is stored.

**The runner host** holds its slots, the BuildKit service, its two cache servers and the environment image, and runs nothing else.
There is one way to set one up, whether it lasts for years or for hours, on the tenant's own hardware or rented: user-data given to a stock Debian machine at its creation, which installs the collection `plexus.ci` at a pinned Plexus version and runs its playbook against the host itself.
The role is the one implementation, and the user-data holds no logic: it states the slots by kind and whether the host serves its caches on the overlay, and carries one secret, the token of a service account that reads the vault `<owner>-ci-host`.
The playbook locks the host down first and then reads that vault and sets up the rest; its header in `tooling` states the steps and the values it takes.
The host drops all traffic to the provider's metadata addresses, where the user-data is served, from every sender but cloud-init's own units, so that no job reads it, not even through the BuildKit service.
A host with a `delivery` slot joins the tenant's overlay, since `deploy` reaches the app hosts over it, and so does the cache host (below); a host with `repo` slots alone needs none.

A runner host is created and destroyed with Terraform.
`tooling` ships a module that creates one runner host from a few variables, its name, its machine type and location, its slots by kind and whether it serves its caches on the overlay, and renders the user-data itself.
The tenant's operations repo holds a Terraform root in `ci/`, rendered by `repo-operations`, which calls the module once per host of a map of hosts; the service account token reaches it as an `op://` pointer.
A host is added to the map and applied to create it, and removed and applied to destroy it, and the root's state says which hosts exist.
A runner host is replaced, never updated: a new Plexus version or a new slot configuration is a new machine, and the old one is destroyed.
The playbook can be run again by hand on the host, and nothing schedules it; nothing starts or destroys a runner host by itself, and no playbook run from outside manages one.

**The environment image** is the one machine a job meets on a slot and on an agent's Linux machine: the official runner with mise, `plx-ci`, the vault's CLI and Docker's client, built on the runtime base image of `app-nextjs`, so that a build in it runs on the Debian release of the image that ships, published from `tooling` at the Plexus version and pinned by the role.
Every slot runs it unprivileged on the host's network, without a Docker socket, which would be root on the host, under the engine's `no-new-privileges` and the memory cap of its kind.

**The BuildKit service** builds the images of `publish` for every slot: one daemon on the host's loopback, whose address the role hands every slot as `BUILDKIT_HOST`, reached with Docker's client through buildx's remote driver and the job's own registry credentials.
Its build steps run on a network of their own, from which they reach the internet and neither the host's loopback nor the jobs' traffic.
It is shared by every job on the host, and so are its bounded memory and its layer cache: any job that reaches it can prune the cache, and a step that read a secret through a mount is reused by another job's build with the first job's secret (§ 4).

**The caches** are Turbo's remote cache, which replays a task whose inputs did not change from an earlier run on any machine that reads the same bucket.
Each tenant keeps two buckets, with a lifecycle rule that expires objects after thirty days as their only eviction:

- the shared bucket, `<owner>-ci-turbo`, holds `check` and `test`, written by CI and by every development machine and agent session of the tenant, and the `build` and `e2e` of those machines, which CI never reads;
- the trusted bucket, `<owner>-ci-turbo-trusted`, holds `build` and `e2e`, and is written by CI alone (`PLX-Delivery/TrustedCache`).

Every runner host runs two long-lived cache servers, one per bucket, for its own slots: the shared one on port 8585 and the trusted one on port 8586 of the host's loopback.
The host generates their tokens when it is set up and hands them to its `repo` slots alone, and no token of such a host leaves it.
The buckets' keys stay with the servers, in files only root can read: no job, development machine or agent session holds one.
Any number of hosts serve the same two buckets, so every machine of the tenant sees one cache, and no job starts a cache server.
One permanent runner host per tenant, the cache host, also serves the two servers on its overlay address, with fixed tokens from the vault: its one pair of servers listens on every address, with the fixed tokens for its own slots too, and its firewall admits the two ports on loopback and on the overlay alone.
The shared server's fixed token is given to development machines and agent sessions; the trusted server's is held by CI alone, for a job on the forge's runners.
That only CI's ephemeral peers reach the trusted port there is a policy of the tenant's overlay, set by hand.

A repo names its cache host in the answer `turbo_cache_host`, which `repo-turbo` renders into its `mise.toml`, and empty means no remote cache.
The answer serves development machines, agent sessions and jobs on the forge's runners, and a slot's environment, which names its own host's servers on loopback, overrides it; the tokens come from the environment, as `PLX_TURBO_SHARED_TOKEN` and `PLX_TURBO_TRUSTED_TOKEN`.
A job on the forge's runners of a repo that names a cache host joins the tenant's overlay as an ephemeral peer to reach it, where the overlay is `netbird`, and `plx-ci setup` hands it both fixed tokens; any other machine off the overlay runs without a remote cache.

The mise tasks call Turbo through `turbow`, a script `repo-turbo` renders into the repo, which picks the server by the verb and by whether it runs in a job of the forge.
In a job, `build`, `e2e` and `publish` use the trusted server and no local cache, and `check` and `test` the shared one; outside a job every verb uses the shared server.
Where no server is named, its token is missing, or it refuses the token or does not answer, the verb runs without a remote cache and says so in one line; in a job, a trusted server named without its token fails the verb instead.
Its header states the cases.
A server that stops answering during a run only makes Turbo warn and run the tasks, so a green job shows that the tasks passed, not that the cache was reached.

Nothing restored from the shared bucket may enter a build that ships.
In an app repo that holds by construction: `check` and `test` have no outputs and depend on no build ([§ 2 PLX-JS](js.md)), so the shared cache puts verdicts into a checkout and no files, and no cleaning step and no second job guard it.
A pass of `check` or `test` on a development machine therefore counts in CI, and its `build` and `e2e` never do.
CI is the boundary of the trusted bucket, and the jobs of a pull request are inside it: a pull request's `e2e` reads and writes the trusted bucket as a push to an environment branch does, under the hashes of the content it builds.
`TURBO_TEAM` is the repo's `<owner>-<repo>` on every machine, so that CI and a development machine find each other's entries; it keeps a tenant's repos apart inside a bucket and is no access control.
Cache artifacts are not signed: who can write a bucket decides what it holds.

**The overlay** is how `deploy` reaches an app host that has no public SSH.
Under `none` the host is reached as the inventory names it, a public address or a forward.
Under `netbird` a job on the forge's runners joins the tenant's overlay for its length, as an ephemeral peer, and leaves with the job; its setup key comes from the vault, and the key's policy allows the app hosts' SSH and the cache host's two ports and nothing else.
A job on a slot joins nothing, since the slot shares the host's network and the host is on the overlay already.

**The vaults.**
What a job reads lives in the vault `<owner>-ci`, and `plx-ci setup` reads it through one function: through the runner's Connect server where the runner carries one, and with the service account otherwise, so that no workflow has a step or a condition for that choice.

| Item | Fields | Read by |
|---|---|---|
| `repo_<repo>` | `server-actions-key` | the job `repo` of an app repo (§ 4) |
| `deploy-ssh` | an SSH key | every deploy |
| `github-app` | `client-id`, `private-key` | the job `deploy`, for its token to the operations repo; `plx-update` and `changeset`, to push ([PLX-Updates](updates.md), § 5) |
| `netbird` | `setup-key` | a job on the forge's runners under `netbird` |
| `turbo-cache` | `shared-token`, `trusted-token` | a job on the forge's runners of a repo that names a cache host |

What a runner host reads when it is set up lives in a vault of its own, `<owner>-ci-host`, and reaches no job: the key of the tenant's GitHub App, the buckets' keys, the overlay's setup key, the Connect server's credentials, and the cache host's fixed tokens.
Whether a repo's workflows hand their jobs the service account token of `<owner>-ci` is the answer `ci_service_account`; with no, they do not mention it, for a repo whose jobs all read the vault through a Connect server.
1Password limits the reads of a service account per hour and per day, which a day of CI can exhaust on 1Password's smaller tiers, so a runner host runs a **Connect server** of its own (`actions_runners_connect`), an encrypted copy of the CI vault on loopback whose address and token every slot carries.
It does so where one set of Connect credentials can serve several hosts; where it cannot, its jobs read the vault with the service account.

The GitHub App is the tenant's one App and the tenant's own, installed on every repo that mounts a verb.
It holds `Contents: write`, `Pull requests: write` and `Workflows: write`, for the pull request by which a repo takes a version and the changeset a bump owes, which covers the read of the operations repo; for the runners, `Self-hosted runners: write` on the organisation, or `Administration: write` on the one repository they register at.
Each job mints a token for the one repo and the permissions it needs, but whoever holds the App's key can use its permissions on every repo it is installed on; narrowing that takes a second App.
The two mounts that only push, `_plx-update.yml` and `_changeset.yml`, take the App's client ID and key from the forge where a repo holds them there (`PLX-Delivery/CIVault`), and from the vault otherwise.

**What a tenant sets up** once, by hand:

- The vault `<owner>-ci` with the items above, whose service account token is the one CI secret of a repo; the App, installed on every repo; and on each inventory file that holds app records, its `plexus_deploy_target`.
  A tenant with no app to deploy and no vault sets `GH_CLIENT_ID` and `GH_PRIVATE_KEY` at its organisation instead.
- The caches, for a tenant that keeps them: the two buckets with their lifecycle rule, and a storage key for each in `<owner>-ci-host`.
- Under `byom`: the vault `<owner>-ci-host` with its items and a service account that reads it alone, the hosts in the map of the operations repo's `ci/`, and, where a host runs one, a Connect server in 1Password with access to the CI vault alone.
- Under `netbird`: a setup key whose policy allows the app hosts' SSH and the cache host's ports, and the policy that admits only CI's ephemeral peers to the cache host's trusted port.

Two trade-offs are named rather than implied.
A runner host persists between jobs, against "primitives should rarely remember anything": what it keeps is the tool caches and the pnpm store of its `repo` slots and the BuildKit service's layer cache, and it is replaced, never repaired.
Where a runner host shares a hypervisor with production, CI is down whenever production is, and the fix that would rescue production cannot pass it; the deploy verb being hand-runnable and the fallback being one variable away is what makes that acceptable.


## Maintaining

The delivery verbs are commands of `plx` and `plx-ci` ([PLX-CLI](cli.md)), and the workflows that mount them carry no logic of their own.
Both ship from `plexus-ms/tooling` at the Plexus version: the tools on npm, the reusable workflows by the version tag, and an app repo's workflows in `repo-turbo`, which pin no version of their own.
A tenant repo pins both tools in its `mise.toml`, and the pins move when the repo takes a version ([§ 3 PLX-Updates](updates.md)), so the verbs a workflow asks for are the ones the pinned tools have.
Each verb's source file and each workflow states in its header what it does step by step.
The verbs are tested in `tooling`, the deploy verb against a fake `ssh` and a fake `docker`, and `tooling`'s `e2e` creates each template as a newborn with `plx new` and runs the newborn's own verbs ([PLX-Updates](updates.md)).
A workflow is forge-specific and disposable, while a verb is portable and permanent, which is why logic never lives in the YAML.
A runner host is the playbook of `plexus.ci` with its roles `actions_runners` and `turbo_cache`, and the Terraform module beside them, which is written for Hetzner Cloud and for no other provider.
The upstream repos that are no template's consumer (`tooling` and `compendium`) mount `_check.yml` by hand: `tooling` with `test` on a push and `test`, then `e2e`, on a pull request, the compendium with `test` on a push.

§§ 4 to 6 carry no requirements: what they describe is done by the tooling and the templates, and the requirements the deploy verb serves are PLX-App's.
Preview environments per pull request are deliberately absent, a deferred decision with its trigger in § 6.8 PLX.
