---
title: PLX-Delivery – from a tested commit to a running or published artifact
short_title: PLX-Delivery
description: The four jobs of the pipeline (test, e2e, publish, deploy) and the verbs behind them; the workflows that mount them on the forge; environment branches and promotion; how an image and a package are released; what the deploy verb does; where the jobs run and the caches they share; and what happens when a deploy is red.
code: PLX-Delivery
maturity: standard
binds: repo
depends: [PLX-Repo]
consumes: [PLX-App, PLX-Host, PLX-Environment]
order: 17
---

A CI/CD system needs state (what exists), events (something changed), and procedures (make it so).
Plexus puts state in git, takes events from a forge someone else operates, and runs only stateless procedures.
This module is everything between a tested commit and a running container or a published package.
That is four jobs made of the repo's verbs and the ops verbs, the workflows that mount them, the branch model that decides what runs where, where the jobs run and the caches they share, and the recovery when a deploy fails.

It binds a repo.
Each section says which kind of repo it binds: an app repo releases images and deploys them, a package repo releases packages, the operations repo deploys third-party apps and releases nothing.
The app's side of being deployed, the compose file, the healthcheck, the Dockerfile, is [PLX-App](../contracts/app.md); the host's side is [PLX-Host](../contracts/host.md).


## § 1 The verbs and the jobs

> - `PLX-Delivery/ReleaseVerified`: A release, run by the pipeline or by hand, MUST publish only content that has passed `test` and, for an app, the app's `e2e`, and MUST deploy only an artifact so published.

The pipeline is four jobs, each a verb, beside the `plan` that says what a run owes (§ 2).
`test` runs the repo's `test`, which runs `check` first: lint, compile and every other static check, then every test that lives beside the code, repo-wide ([§ 3 PLX-Repo](../contracts/repo.md)).
It needs no built app and gates everything after it: a commit that fails here builds and launches nothing.
`e2e` runs, for one app, the repo's `build` of it and then its `e2e`, which runs the app's suites against that build's output.
A repo that publishes or runs an artifact does so through two more verbs: `publish`, a versioned artifact from tested code into a registry, and `deploy`, a published artifact launched into an execution environment.
`publish` makes an app's image from the output the app's build left, unless the registry holds it already, and puts it under its commit in the tenant's forge registry (§ 4); `deploy` launches it where the operations repo's inventory places the app in the branch's environment.
`deploy` never builds: the operations repo deploys images it never built, a rollback re-launches an image that was published long ago, and a re-run deploys the same artifact again.
Whatever operates on a repo without having written it reaches it only through these verbs and the image build (`PLX-Repo/OperatorBoundary`); the incantations behind them are the repo's own.

The verbs are of two kinds, and the difference is where their logic lives.
`test` and `e2e` are the repo's own: root mise tasks, with whatever they mean in its toolchain, which a job runs in a checkout of the repo exactly as a developer runs them.
`plan`, `publish` and `deploy` are ops verbs: they run outside the repo, on the forge, and are the same for every repo of their kind.
The first two are commands of `plx-ci`, the last of `plx` ([PLX-CLI](cli.md)), and every one is hand-runnable from a checkout with the same keys in the environment.
A package repo's `publish` is the one exception in shape, an arrangement of forge steps around changesets (§ 5), hand-runnable all the same.

What has been tested is decided by content, never by a diff.
Every task behind the repo's verbs is keyed by Turbo's hash of its inputs, and a task whose hash its cache already holds is replayed from there (§ 8).
An app's image is keyed by the hash of the app's `build` task and found in the registry under it (§ 4).
The same inputs are therefore built once and tested once, whatever branch or run asks, and a run whose hashes all hit replays `test`, runs no `e2e` job and builds no image.
That an image was tested is the order of the jobs, and nothing records it: `publish` runs only once the run's `test` job and every `e2e` job of the run have passed.
A later run on the same content, a promotion of `main` to a `develop` tip among them, replays `test`, finds `build` and `e2e` in the trusted cache, finds the image, and publishes and deploys it without building or testing it again.
Hand-run, `publish` publishes what it is pointed at.


## § 2 Workflows and the pipeline

> - `PLX-Delivery/NoControlPlane`: A tenant MUST NOT operate its own CI control plane.
> - `PLX-Delivery/Forge`: The forge SHOULD be GitHub, used as the hosted service and not self-hosted.
> - `PLX-Delivery/GeneratedWorkflows`: A tenant repo SHOULD carry only the workflows its templates generate.
> - `PLX-Delivery/NoWorkflowLogic`: A tenant repo MUST NOT carry logic in workflow YAML.

The templates generate the workflows, and the reusable workflows they call live in `plexus-ms/tooling`, named with a leading underscore and referenced by the version tag.
With them every repo runs `test` on every pull request, tested as the merge result, in a workflow `on_pr`, and a change to nothing but Markdown starts no run.

| Repo, template | Workflows | Under which answers |
|---|---|---|
| App repo, `repo-turbo` | `on_commit` (`test` on a push to any branch but its environment branches), `on_pr` (`test`, then the plan and `e2e` per app with work), `on_push` (as `on_pr`, then `publish` per app and `deploy` per app with a target, on a push to an environment branch) | always |
| Package repo, `repo-turbo` with `publishes_packages` | `on_pr` (`test`, the changeset guard), `on_push` (`test`, `publish` on its trunk) | always |
| | the `changeset` mount in `on_pr` | `updates` listed beside `repo-turbo` |
| Operations repo, `repo-operations` | `on_commit` and `on_pr` (`test`), `deploy` | always |
| | `housekeeping` (the instances) | `ci_strategy` is `hybrid` |
| Any repo, `updates` beside its repo template | `plx-update` | always |

`housekeeping` is the daily retention of what the runs leave behind, and `plx-update` the mount by which the repo takes a version ([§ 3 PLX-Updates](updates.md)).

A job is a verb and is named after the verb it mounts.
A workflow is a mount, named after the occasion that runs the verbs.
Three occasions ask for them.
A commit pushed to a branch of its own (`on_commit`) runs `test`, so that a failing check or test is known before a pull request exists and nothing is built for work in progress; after a push whose hook ran the same `test`, the job replays it from the shared cache (§ 8).
A pull request (`on_pr`) runs `test`, then the plan and the `e2e` of each app with work, on the merge result rather than the branch tip; it builds no image and needs no Docker.
A run that answers nobody is not started: a pushed branch without a pull request gets no build, and a Markdown-only change starts nothing, while the next run that does start loses nothing, since the hashes see past it.
A push to an environment branch (`on_push`) asks whether the content may ship: `test`, the plan and the `e2e` of each app with work, then `publish` and `deploy` into the branch's environment, `main` into production and `develop` into staging (§ 3).
Unlike `on_commit` and `on_pr`, it has no paths filter.
The forge counts a branch created at a commit the repo already knows as a push of no files, and a filtered workflow would start nothing for it; the hashes make a Markdown-only push cheap anyway.
Inside each workflow the reusable workflows form a `needs` chain: `_check.yml`, the `test` job, whose `tasks` are `test` unless a caller names others; `_e2e.yml`, the plan, the `e2e` jobs and, under `hybrid`, `cleanup`; and `_publish-deploy.yml`, `publish`, the display-version jobs and `deploy`.
`test` gates the plan and every `e2e`, and every `e2e` of the run gates every `publish`, so a failed `test` launches no instance and builds nothing, and a failed `e2e` of one app publishes nothing in that run.

A run plans once for the whole repo.
Its `plan` job computes every app's build hash from one Turbo dry run, with the trusted cache named, and looks `build-<hash>` up in the forge registry; without the platform in its environment it refuses, since its hash would then be one no build has.
The same dry run asks the trusted cache whether it holds what an app's `e2e` job would run, and an app gets that job only where it has work.
An app with suites has work when its `build` or the `e2e` of any of its suites is a miss; an app without a suite, whose image is made from the build output, when its image is missing and its `build` is a miss; an app with a Dockerfile of its own and no suite never.
What the plan cannot find out, a cache that did not answer or a job without the cache's keys, counts as work, and the plan says why in one line.
The plan also says what each app's image is made from, its build output or a pruned context (§ 4), and, when the run is going to deploy, where each app deploys, from the operations repo's inventory ([PLX-Environment](../contracts/environment.md)); it emits the matrices.
`e2e` fans out over the apps with work, and `cleanup` deletes whatever `plan` launched for them.
A run in which no app has work runs no `e2e` job, and its `publish` still runs.
`test` and `e2e` are jobs of their own, each from a fresh checkout, so that nothing the shared cache restored for `test` is in the tree that `e2e` builds and writes to the trusted cache (§ 8).
The legs stay independent in what they run: a broken app does not stop a sound one's `e2e`.
`publish` runs for every app of the run, and `deploy` for every app with a target in the environment, after the publishes.
In a repo with display versions `on_push` has two more jobs, one before the deploys that reads what each app shows and one after them that tags the version a production release cuts ([PLX-Releases](releases.md)).
A promotion builds no image that `develop` built (§ 3).
A run by hand on an environment branch republishes and redeploys every app from the images it finds, and a run by hand on a branch that names no environment publishes and deploys nothing.

A package repo's `on_push` is `test` then `publish`, the package shape of the verb (§ 5), on its trunk.
Its `main` admits nothing but pull requests, so `on_commit` has nothing to run there, and the "version packages" branch is pushed with the workflow token, which starts no workflow of its own.
The operations repo's `main` takes an operator's direct pushes, so `on_commit` checks those.
Its `deploy` workflow deploys the third-party apps under `apps/` from `main`, every app on every push that touches `apps/`.
The deploy verb ends at once where the host already serves the app's file (§ 6), so only a changed app restarts.
`housekeeping` runs daily in the operations repo, for the tenant's throwaway instances (§ 8).

Cancellation sits on `test` and `e2e` and never on `publish` or `deploy`.
A newer push to the same ref cancels the jobs still going for the older commit, whose verdict nobody waits for any more, and its `cleanup`, which runs whatever the legs ended in, deletes its instances.
A `publish` or `deploy` already started runs to its end, since a deploy cut off between migrate and up would strand the host.
Deploys of one app to one host keep their own queue, at most one running and the newest waiting.

Every mount is thin: checkout, secrets plumbing, one or two invocations of a verb.
The mount's only logic is the strategy expression that says where the job runs (§ 8).
The tenant's own workflows are generated by the templates and carry the Plexus version; a tenant repo carries no reusable workflow of its own, and the underscore says at a glance which files are triggered and which are called.
A tenant's workflows hold one secret, the CI vault's service account token; everything else a job needs is read from the vault `<owner>-ci` (§ 8, [§ 3 PLX-Secrets](secrets.md)).

GitHub Actions *is* a control plane, but one someone else operates, with git as input; that is the allowed shape.
A runner host of the tenant's own (§ 8) is no control plane either: the forge holds the runs and schedules the jobs, and the host executes the job it is handed and keeps no record of it.
`PLX-Delivery/NoControlPlane` forbids operating the scheduler, not the machine a job runs on.
The forge is tier-0 for deploys either way: CI is the deploy trigger and the registry holds the images, so a forge outage means no automated deploys.
What bounds the damage is the usual pair.
Running systems keep running and git is distributed, so an outage costs deploy availability, never data; and the verbs stay hand-runnable, so a forge-less deploy remains possible, just not convenient.
Not self-hosting avoids *operating* tier-0, not *depending* on it.
Code and CI configs are not personal data, and a self-hosted forge would be a tier-0 dependency the tenant has to secure and back up before it protects anything.
Leaving GitHub means adjusting the mounts, never the logic: a tenant on another forge rewrites a few YAML files and keeps every verb.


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
A version people can read is a tag made after the fact, which decides nothing and which no file holds ([PLX-Releases](releases.md)).
Branches map to deploy targets.
"Promote staging to prod" is fast-forwarding `main` to `develop` (`git push origin origin/develop:main`, the `promote` task the template ships), never a merge commit.
A merge commit on `main` is a commit `develop` does not know, so the next promotion has to merge again, and `main` becomes a chain of promotion merges that says nothing.
A fast-forward keeps `main` a pointer into `develop`'s history, and git refuses the push when it would be anything else.
The hotfix back-merge is what keeps the fast-forward possible: after it, `main` is an ancestor of `develop` again.
Release tooling built for registries (changesets) has nothing to version in an app repo, which is why it is excluded outright; packages version by different physics (§ 5), and the two models are never mixed.

Which host an environment *is*, is inventory, not convention: `main`→`production` and `develop`→`staging` name environments.
The binding, which VM, which inventory record, which domain, lives in the operations repo's inventory ([§ 3 PLX-Platform](platform.md)), one record per app and environment.
`plan` reads it from a checkout of the tenant's operations repo made with the tenant's GitHub App ([PLX-Environment](../contracts/environment.md)).
An app without a record in an environment has no deployment there, and a push to that environment's branch releases its image and deploys nothing.
The operations repo itself needs no environment branches because it has no release cycle of its own to promote: staging and prod are two inventory groups in one file, and a playbook run targets one of them.

The model: **the unit of deployment is the app; the unit of promotion is the repo.**
A release acts per app and on content: an app whose inputs, its own directory plus every workspace package it depends on, did not change is neither built nor redeployed.
A merge to an environment branch releases every app into that environment and builds exactly the ones whose inputs changed.
A docs-only merge builds nothing, a change to a test alone builds and deploys nothing, a `packages/ui` change rebuilds its dependents, and an unchanged app's image is found in the registry, tagged with the new commit, and left running where the host already serves it.
The decision is a content hash per app, Turbo's hash of the app's `build` task (§ 4).
That one definition covers merge commits, squash merges, multi-commit direct pushes and force-pushes identically, stateless and without bookkeeping.
Promotion builds nothing that `develop` built: an app whose image exists for the promoted tree is tagged and deployed from it (§ 2).
Only an app whose inputs on `main` differ from everything the registry has seen is built again.
The hashing is the verb's, not YAML logic: `plx-ci plan` reads the build hashes through Turbo, looks them up in the forge registry, and prints what the run owes.

Promotion is the whole repo: `develop → main` asserts *everything on `develop` is prod-ready*.
Selective promotion would put on prod a repo state that never existed on staging, destroying the one guarantee environment branches exist to give.

Two boundaries of the model.
The operations repo has no release cycle: its ops side is not an app and the deploy verb never touches it; applying it is a playbook run by an operator, never by CI, on its own occasions ([§ 1 PLX-Platform](platform.md)).
Third-party apps hosted in the operations repo are the exception that proves it: they *are* apps, so the deploy verb does touch them.
It is mounted on the operations repo's `main` and fanned out over every app under `apps/` with a target in the inventory, the verb itself telling an unchanged app from a changed one.
And the escape valve is a repo split, not a process patch.
If two products in one tenant *persistently* need independent release cadences, one moves into its own repo, still inside the tenant's org and access boundary, still on the same contract.
Granularity problems are solved by moving a product into a release cycle of its own, never by making promotion partial.


## § 4 Releasing an image

This section binds app repos.
An app's image is a copy of the output its `build` left, pushed to the tenant's forge registry under the git SHA it was published for.
It lives under the tenant's own organisation and is pushed with the repo's own forge token, never with a token that crosses an organisation.
An app's image is made once per content, by `publish`, after the run's `test` and `e2e` jobs passed on the same content:

- `e2e` builds the app through Turbo against the trusted cache, which then holds the output, and runs the app's suites against it (§ 1); it builds an app without a suite all the same, so that the output its `publish` needs is there.
- `publish`, where the forge registry holds no `build-<hash>` for the app, removes the app's output directory, restores it from the trusted cache by running the app's `build`, refuses an output whose build ID is not the hash, builds the image from the app's Dockerfile with that output as its context, and pushes it as `build-<hash>` and `<sha>`; where the trusted cache misses, that `build` builds the app in the publish job.
- `publish`, where `build-<hash>` exists, adds `<sha>` to it and builds nothing.

The plan says what an image is made from: the build output for an app whose marker lists `app-nextjs`, a pruned context for every other app (below).
`publish` builds through the runner host's BuildKit service where the job has `BUILDKIT_HOST`, which the runner role gives every slot (§ 8), and through the runner's own Docker where it has not, as on the forge's runners.
Either way the image is built for linux/amd64, with no layer cache, and its manifest holds the image and nothing else.

`<hash>` is Turbo's hash of the app's `build` task, which is also the build ID inside the image, and `<sha>` is the reference a deploy takes.
The hash is what `plan` looks up, so a lockfile change or a force-push rebuilds nothing whose inputs did not change, and a change to tests alone publishes nothing new, since test files are not inputs of `build` ([§ 2 PLX-JS](js.md)).
The registry is the one place that says whether an image exists: the image is no Turbo task, so the cache and the registry cannot disagree, and the arrangement holds for a stack without Turbo.
Nothing records that an image was tested: `publish` runs only after the `test` job and every `e2e` job of the same run, so an image in the registry passed `test` and `e2e` for its content (`PLX-Delivery/ReleaseVerified`).
Nothing starts the image or its compose file before the staging deploy either; the deploy's healthcheck and rollback are the image's check (§ 6).

The build happens outside Docker, where the `e2e` job ran it, and the Dockerfile of `app-nextjs` only copies the one directory it left into the runtime base image, a Debian slim image pinned by digest ([§ 7 PLX-App](../contracts/app.md)).
What *build* means is encoded once, in the task graph, and the image cannot differ from what `e2e` tested.
The build output carries the native modules of the machine that built it, and the platform is part of the build's hash, so an output built on one platform is never restored into an image for another.
CI gives the build the app's server-actions key, read from the vault item `app_<name>`.
The key is no input of the hash and lies in plain text in the output, so in the trusted cache and in every image; development machines never get it, and a new key is taken together with a change that moves the build hash.
The same hash restores the same output from the cache; two builds that miss it are not byte-equal, and differ in Next's preview-mode keys, prerendered pages and traces.
Publishing for one platform (amd64) is the default; multi-arch is a deferred decision with a trigger (§ 6.7 PLX).

An app whose Dockerfile is not from the template builds itself, in stages, from a context that `turbo prune --docker` makes, so that its image is independent of the other apps' dependencies; `plx-ci` completes the pruned context to the layout of the repo root, and its source in `tooling` states how.
The app's server-actions key reaches such a build as a BuildKit secret, never as a build argument.
Such an app without a suite gets no `e2e` job, and its `build` verb does not run in CI.
Such a build runs on the runner host's BuildKit service under `on-prem` and `hybrid`, whose layer cache every job of the host shares (§ 8).
Its Dockerfile therefore bakes no secret into a layer, and a step that reads a secret through a mount may be served from the cache of another job's build, made with that job's secret.

Images accumulate in the forge's registry unboundedly, each under its commit, which rollback and re-deploys rely on.


## § 5 Releasing a package

This section binds package repos.
Packages release into a registry keyed by semver, and that different physics wants a different branch model from the apps'.
A package repo is trunk-based on a single `main`, versioned and published by **changesets**.
Why trunk-based: changesets accumulates changeset files on one branch, bumps them in one PR on that branch, and publishes from it.
A second long-lived branch forces reconciling version numbers between branches on every release, a perpetual back-merge tax; changesets is a trunk-based tool, and pairing it with environment branches fights it.
Concurrency is not a reason to avoid this: changeset files have random names and the bump is deferred to one central step, so simultaneous feature branches never conflict and never double-publish.

How a release runs:

- **Two phases.** Changesets accumulate on `main`; `changesets/action` opens a "version packages" PR that bumps versions and writes changelogs; merging it publishes.
  The only manual step is recording a changeset with each publishable change; versioning and publishing run in CI, never locally.
  `on_pr` runs `test` plus a `changeset status` guard that fails when a publishable change ships without a changeset; an empty changeset records a no-release change.
  The "version packages" branch is exempt from the guard: `changeset version` builds it by consuming the changeset files it releases, so changed packages without changesets is its expected state.
  Changesets formats nothing it writes (`"format": false` in `.changeset/config.json`), since Biome formats no Markdown there and changesets would start it in a way pnpm cannot run.
- **The bot's changesets.** The update bot writes no changesets, so its branches are exempt from the guard.
  The guard counts any file changed under a package's directory, so a devDependency bump would trip it, though it owes no release.
  They get their changeset from `plx changeset`, mounted on the bot's pull requests by `_changeset.yml`, which `on_pr` calls only where `updates` is listed beside `repo-turbo`, and committed to the bot's branch under an author the bot ignores ([§ 2 PLX-Updates](updates.md)).
  A moved runtime dependency owes a patch, a moved peer range a major, a devDependency nothing; the verb's header in `tooling` states the rule in full.
  The rule is the ecosystem's (pnpm's `update --changeset` and Renovate's proposed `changesets` option apply the same one).
  It holds because a package declares what it ships: nothing is bundled into a published artifact, so a release of a dependency releases its dependents through the declared graph.
- **Token-less via OIDC.** Publishing authenticates through GitHub OIDC *trusted publishing* (`id-token: write`), not a stored npm token, which also makes provenance automatic.
  A package cannot be registered as a trusted publisher until it exists, so each package's **first** publish is a one-time manual `npm publish`.
  That publish is token-authenticated and therefore *without* provenance; the attestation chain starts at the second release, and CI takes over after.
- **Tags and GitHub Releases are automatic:** `changeset publish` tags each `@plexus-ms/<pkg>@x.y.z`, the action pushes them and cuts a Release from the changelog.
  The release branch (`main`) is protected by a ruleset requiring the pull request's checks; keep it that way, since this is what stands behind the upstream guarantees (§ 1.6 PLX).

A `@plexus-ms/*` package is tenant-neutral methodology, never substance; this is the standard's guardrail and it binds every publish.
A tenant publishing packages of its own ([§ 1 PLX-Updates](updates.md)) takes the same shape, into the forge's package registry instead of npm: the template's answer `package_registry` is `github`.
The packages are private to the tenant, carry the tenant's forge organisation as their scope, which that registry requires, and name the registry in their `publishConfig`.
`publish` authenticates with the workflow's own token (`packages: write`), so there is no stored token here either, no trusted publisher to register and no manual first publish.
A repo that installs such packages says so with the answer `private_packages_scope`.
The template then maps the scope to the registry in `pnpm-workspace.yaml`, exempts it from the release age there and in the update bot's rules ([§ 2 PLX-Updates](updates.md)), and grants the repo's workflows `packages: read`.
No repo holds a token for reading.
A CI job writes its own token into a user-level npmrc of its own, which an app's own Dockerfile receives as a BuildKit secret for its installs (§ 4), and a developer keeps one in `~/.npmrc`.
The forge grants a workflow of another repo read access per package, by hand in the package's settings, so a new package is granted to each repo that installs it; a missing grant fails the install with a 403.
A package is built before it is published: its `exports` name compiled files, with a `default` condition so that `require` resolves them as well, and the relative imports in the output carry `.js`.
The consumer of a published package compiles nothing of it.

A change to a package is released before its consumer takes it, since a consumer's CI installs only what the registry has.
Where the consumer has to prove the change first, `on_push` is started by hand on the package repo's branch with a dist-tag.
It then publishes that branch's pending changesets as snapshot versions under the tag and leaves the trunk, the versions and the tags alone.

In development no release stands between a package and the app that uses it.
`plx umbrella up`, run in the directory that holds the clones, makes that directory one pnpm workspace over them: it merges the repos' workspace settings into a generated `pnpm-workspace.yaml`, installs, and rebuilds the linked packages on every change through their `dev` scripts.
A dependency is linked to the clone where its range admits the clone's version, and the verb reports each one that is not.
Where two repos set the same key differently, a range that lies within the other wins, and anything else is an error that names both.
A generated `mise.local.toml` sets `PLX_UMBRELLA_ROOT`, which the Next.js template's `next.config.ts` reads as the root its bundler resolves from.
`plx umbrella down` deletes what was generated and installs each repo on its own again; the repos' lockfiles are untouched in between, and CI never sees the umbrella.
Code utilities start in `@plexus-ms/std`, the standard *library* ("the standard" alone always names PLX itself, never this package), the default home for any small shared concern.
A concern graduates to its own package once it has its own audience or its own release cadence: a consumer should not take updates because an unrelated helper changed.
Tool configs are the one deliberate exception to per-concern packages: they bundle into `@plexus-ms/config` as subpath exports (`@plexus-ms/config/biome`, `/tsconfig`, …), each still a one-line `extends` target.
They share one package because they share one audience and one release cadence, and each separate package costs a manual bootstrap publish.
A config splits out only if it ever grows its own cadence.
Packages follow semver, enforced by changesets: a breaking change is a major bump, and its changeset carries a migration note so the changelog doubles as the upgrade guide.

Application plumbing, the "standardize boundaries" edges (framework glue, common auth concerns, repeatable non-domain features), is extracted into a package when a second app needs the same plumbing, never speculatively from the first.
Until then it lives in the app that needs it (§ 4.6 PLX).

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

The verb renders the app's `compose.yaml` from the invoking checkout onto the host, pinning the image ref in place of `${PLEXUS_DEPLOYMENT_IMAGE}`.
Where it is given them and the file uses their placeholders, it pins the display version and the commit the same way ([§ 1 PLX-Releases](releases.md)).
Before staging, it refuses a rendered file whose app service declares no `healthcheck` (`PLX-App/Healthcheck`), which it could never see turn healthy, and never reaches the host.
A failure anywhere before the swap, a pull or a migrate, leaves the host exactly as it was, so the previous release keeps serving from its own compose file; the failing job is the alert.
The verb ends without pulling or restarting when the host already serves the app from the same rendered file, healthy.
A ref that names the image already live is the same deployment: a release tags every app's image with its commit, an unchanged app's among them, so the verb compares the images and not their refs.
The display version and the commit an app is handed are left out of the comparison too, and the host keeps the ones it shows ([§ 4 PLX-Releases](releases.md)).
A promotion therefore restarts only the apps whose image or compose file changed, and the operations repo's deploy of every app on every push restarts only the one that changed.

The verb reads everything from git (the compose file) and from the host (`docker ps` is runtime truth) and stores nothing.
"Which version is live" is the running container's image, queryable from reality, and equally the image pinned in the compose file the host serves from.
Rollback needs no memory across runs: the verb keeps the previous compose file until the run ends, and the image it pins is still in the host's cache.
The rollback path never pulls: it has to work while the registry is down or a tag has been pruned, so it re-launches the cached image under the compose file it was serving from.

The wait is deadline-based, not one-shot: the verb waits until the app service's container reports `healthy` to Docker or a deadline expires (reference: ~60 s).
A transient blip inside the window is absorbed; only sustained unhealthiness fails the deploy.
Because the healthcheck covers the hard dependencies, a down database fails the deploy, correctly, since the new code cannot serve, and the ensuing rollback is harmless by idempotence.
The verb never needs to diagnose *why* the app service did not turn healthy; it only ever acts on *whether*.

The alert is deliberately minimal: hand-run, it is the verb's nonzero exit and its stderr; mounted in CI, the failing job *is* the alert, surfaced however the forge notifies.
A richer channel is an observability concern (§ 12.4 PLX).

Rollback's limit: it re-ups the previous image; it never reverses a migration.
By the time the healthcheck fails, `migrate` has already run, and the old code comes back up against the new schema.
That is sound only because the stateful profile makes it sound: every migration is backward-compatible with the release currently in production (`PLX-App/Stateful/ExpandContract`).
For the rare deploy that deliberately breaks that discipline, reverting is a restore from backup, not a re-up.

Two more edges, named rather than implied.
A *first* deploy has no previous compose file: if the app service does not turn healthy, the verb simply fails loudly.
Nothing was serving before, so nothing is lost, and bringing a new app up is the operator's supervised act.
And `compose up -d` re-creates containers in place, so every deploy buys its simplicity with a few seconds of downtime, the accepted trade at this scale.
Zero-downtime choreography is a deferred decision with a trigger (§ 6.9 PLX), not an ambient expectation.

The verb has a fence, and crossing it takes a deliberate, documented decision: no persistent state, no daemon, no UI, no reconciliation loop, no provisioning of platform resources at deploy time.
Inside the fence, logging, clean rollback and good error messages are invested in freely.
Anything outside it is either an existing tool's job or an architecture change, not feature creep; whatever answers zero downtime, it stays a verb, not a reconciler.

The verb has one name and three callers.
An app repo's `on_push` runs it per app with a target in the environment, after `publish` (§ 4), from the target `plan` read in the inventory.
The operations repo's `deploy` runs it for the third-party apps under its `apps/`, from `main`, with the image already pinned in the committed file, each app's target looked up in the inventory by the `deploy-targets` verb.
An app under `apps/` whose record sits in an inventory file without a `plexus_deploy_target` fails the job, which names the app and the file: the repo holds the app to deploy it, and a silent omission would report a deploy that never ran.
An app under `apps/` with no record at all has no deployment, and the job's log names it.
Hand-run, it is `plx deploy deploy@host app --image <ref>` from any checkout that has the compose file.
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
> - `PLX-Delivery/TrustedCache`: A key that can write the tenant's trusted cache bucket MUST NOT be held outside CI, and a development machine or a cloud session that writes the shared cache bucket MUST do so with a key limited to that bucket.

This section binds every repo that mounts a verb on the forge, and the tenant that holds the keys of its caches.
Two questions of the template decide where the jobs run, each answered per repo and a fact rather than a secret:

- the **strategy** (`ci_strategy`: `github`, `on-prem` or `hybrid`), where a job of each size runs;
- the **overlay**, how a deploy reaches the app hosts.

The repo variable `CI_STRATEGY` overrides the strategy for the next run, and `github` remains a working answer for every repo.

**Sizes.**
Every job has a size, `small`, `medium` or `large`, that says what machine it wants, and asks for its runner by it.
The label is `ci-<size>` where the tenant's own runners serve the size, `ubuntu-latest` where the forge's do.
`test` is medium, since lint, compiling and the tests want cores and a few gigabytes.
`e2e` is large, the memory for an app's build and a browser.
`plan`, `publish`, `deploy`, `cleanup` and `housekeeping` are small, a shell with a token.
`test` and `e2e` need no Docker daemon; `publish` builds its image through one the strategy provides.
The size is the job's, and the strategy maps it to a machine.

**Strategies.**

| Strategy | small, medium | large | `publish` builds with | What the tenant operates |
|---|---|---|---|---|
| `github` | the forge's runners (`ubuntu-latest`) | the forge's runners | the runner's Docker | nothing |
| `on-prem` | container slots on a runner host of the tenant's own | a large slot of that host | the host's BuildKit service | the runner host |
| `hybrid` | container slots on a runner host of the tenant's own | a throwaway cloud instance per app with an `e2e` job, launched by `plan` and gone after it | the host's BuildKit service | the runner host and a cloud account |

`github` is the default and the answer with nothing to operate: a fresh machine per job, destroyed afterwards, minutes billed beyond the free allowance.
The forge's largest machine on the free plan is `ubuntu-latest`, so that is what `large` is there.
`on-prem` is a tenant with hardware to spare: every size is a slot of a runner host.
`hybrid` is a tenant with a small runner host and a cloud account.
The small and medium jobs run on the host's slots, which cost nothing per job and pick a job up within seconds.
Each large job runs on an instance of its own, launched by `plan` for that one job and deleted by `cleanup`, so no build contends with another and no large machine idles.
The strategy is the generated workflows' expression `${{ vars.CI_STRATEGY || '<answer>' }}`.
While a runner host or the cloud is down, the way back is one repo variable, `CI_STRATEGY=github`, and the next run is on the forge's runners without a commit; deleting it is the way forward again.

**The registry** of the images is the tenant's forge registry, under the tenant's organisation, and the only credential a job needs for it is its own token (§ 4).

**The caches** are Turbo's remote cache, which replays a task whose inputs did not change from an earlier run on any machine that writes the same cache.
Each tenant keeps two buckets for it, and the verb decides which one a task reads and writes:

- the shared bucket, `<owner>-ci-turbo`, holds `check` and `test`, and is written by CI and by every development machine and cloud session of the tenant;
- the trusted bucket, `<owner>-ci-turbo-trusted`, holds `build` and `e2e`, and is written by CI alone (`PLX-Delivery/TrustedCache`).

A build output in the trusted bucket ships: `publish` makes the image from it, and nobody reads it on the way.
So nothing restored from the shared bucket may enter a build that is written to the trusted bucket or shipped.
In CI, `test` and `e2e` are separate jobs, each from a fresh checkout; the `test` job reaches the shared bucket alone, and the `e2e` and `publish` jobs reach the trusted bucket alone.
CI is the boundary of the trusted bucket, and the jobs of a pull request are inside it: a pull request's `e2e` reads and writes the trusted bucket as a push to an environment branch does, under the hashes of the content it builds.
A pull request from a fork gets no secrets, and so no key to either bucket.
Outside CI no machine holds the trusted keys, so a development machine runs every verb against the shared bucket, `build` and `e2e` included, which is how a developer's build is cached; CI never reads `build` or `e2e` from there.
A pass on a development machine therefore spares CI its `check` and `test`, never its `build` and `e2e`.
The mise tasks call Turbo through `turbow`, a script `repo-turbo` renders into the repo, which chooses the cache by the verb and by whether it runs in a job of the forge (`GITHUB_ACTIONS=true`, not `CI` alone), so the same command does the right thing on a development machine and in CI.
A machine reaches a bucket through a cache server on loopback.
On a development machine that is a long-lived server without a token, on `127.0.0.1:8585` unless `PLX_TURBO_SHARED` names another; a verb that finds none answering runs without a remote cache and says so in one line.
In CI it is a server for the length of the job, started by the step `turbo-cache` of `tooling` on a free port with a token minted for the job, since the slots of a runner host share the host's loopback; a job starts the shared server or the trusted one, never both.
In a job, `build` and `e2e` read and write the trusted cache and no local cache, so that nothing a run of `test` left on the machine enters a trusted build.
`TURBO_TEAM` is the repo's `<owner>-<repo>` on every machine, taken from `origin`, so that CI and a development machine find each other's entries; a team is a name inside a bucket, not access control, and whoever reaches a bucket's server can name any team in it.
The cache is on for every repo generated from `repo-turbo`, package repos included, and depends on no other answer.
No job fails over its cache: a job whose cache cannot be set up, for want of the vault's item or of a server that came up, runs without that remote cache and warns on the run, and a tenant that keeps no bucket gets that warning on every run.
Turbo runs every task when its cache server does not answer, so a green job shows that the tasks passed, not that the cache was reached.
Cache artifacts are not signed: who can write a bucket decides what it holds.

**The overlay** is how `deploy` reaches an app host that has no public SSH.
Under `none` the host is reached as the inventory names it, a public address or a forward.
Under `netbird` a job on the forge's runners joins the tenant's overlay for its length, as an ephemeral peer, and leaves with the job.
Its setup key comes from the vault, and the key's policy allows the app hosts' SSH and nothing else.
A job on a slot of a runner host joins nothing, since the slot shares the host's network and the host is on the overlay already.

**The runner host** (`on-prem` and `hybrid`) is a host of the tenant like every other, set up by the collections ([§ 2 PLX-Platform](platform.md)) through the `plexus.ci` playbook.
Its one role of its own, `actions_runners`, runs a number of container slots per size and a BuildKit service.
Each slot is a systemd unit that mints a just-in-time runner configuration with the tenant's GitHub App and starts a fresh container of the environment image for one job, and the next when that job ends.
Nothing registered outlives its job, and no registration token is stored.

The **environment image** is the one machine a job meets on a slot, on an instance and on an agent's Linux machine.
It is the official runner with mise, pnpm, `plx-ci`, the vault's CLI, Docker's client and the system libraries a browser needs, built on the runtime base image of `app-nextjs`, so that a build in it runs on the Debian release of the image that ships.
It holds no browser and no PostgreSQL, whose versions follow each repo, and no Docker daemon.
It is published from `tooling` at the Plexus version and pinned by the role.
Every slot runs it unprivileged on the host's network, without a Docker socket, which would be root on the host, under the container engine's `no-new-privileges` and a memory limit per size.
A job installs what the image lacks into its own home and never with `sudo`.
The sizes differ in what their slots share.
A small slot, whose jobs hold the deploy and publish secrets, mounts nothing from the host, the pnpm store included: its jobs run what the image carries and install anything else into their own container, which goes with the job.
Medium and large slots share the host's pnpm store and its tool caches, mise's installs, corepack's downloads and Playwright's browsers, so that a `test` or `e2e` job finds a repo's tools installed.
It follows that a `test` or `e2e` job can change a tool or a stored package that a later job on the same host runs, an `e2e` job that writes the trusted bucket included.
These jobs hold no deploy or publish secret; an `e2e` job holds the trusted cache's key and the app's server-actions key, inside CI, which is the trusted bucket's boundary (`PLX-Delivery/TrustedCache`).

The **BuildKit service** builds the images of `publish` for every slot: one daemon on the host's loopback, whose address the role hands every slot as `BUILDKIT_HOST`, and which a job reaches with Docker's client through buildx's remote driver, with the job's own registry credentials.
Its build steps run on a network of their own, from which they reach the internet and neither the host's loopback nor the jobs' traffic.
It is shared by every job on the host, and so is its layer cache: any job that reaches it can prune the cache, and a step that read a secret through a mount is reused from the cache by another job's build with the first job's secret (§ 4).
Its cache and its memory are bounded, and every build in flight shares that memory.

The slots register at one repository, or at the organisation in a runner group, so that every repo of the tenant uses them.
The operations repo's `deploy` and `housekeeping` need a slot as much as an app repo's jobs do, and on a forge plan without runner groups the organisation's default group serves every private repo.
A change to what a slot runs, its registration, its image, its limits, restarts the slots on the next playbook run, which a job in flight on the host does not survive; a change to the BuildKit service restarts it, and fails a `publish` in flight.
The role also runs the registry pair that the workflows of earlier Plexus versions use, on `:5000` and `:5001` against the weekly buckets `<owner>-ci-registry-<YYYY-wWW>`, which its hourly housekeeping creates; `actions_runners_registry` turns it off on a host that serves no repo on such a version.
Where the runner host shares a hypervisor with production, CI is down whenever production is, and the fix that would rescue production cannot pass it.
The deploy verb being hand-runnable and the fallback being one variable away is what makes that acceptable.

**The instances** of `hybrid` are the one place a job's machine exists for the job alone.
`plan` creates one per leg, from a stock Debian image with user-data that installs Docker, pulls the environment image and runs the runner in a container of it as a small slot does, and waits for every runner to register.
Each carries the run, the attempt and two deadlines as labels, and a leg's job asks for the instance's unique label.
The instances tear themselves down in layers, so that no layer has to be the last: the instance deletes itself after its job, or when no job has started by its no-job deadline.
At its death deadline it mails and deletes itself, and a power-off after that is the last resort.
`cleanup` deletes what the run launched, and the daily `housekeeping` whatever is stopped or past its deadline.
A launched instance sometimes misses its boot: `plan` keeps it stopped for diagnosis, mails the tenant's alerts address, and launches one replacement, and `housekeeping` deletes a kept instance after fourteen days.
The layers and the trap are stated step by step in the headers of `plx-ci`'s instance verbs and the instance's user-data.
Because an instance exists for one job of one attempt, a failed `e2e` is re-run only through a re-run of the whole run, which plans and launches afresh; "re-run failed jobs" queues the job for a runner that no longer exists.
The provider's measured behaviour and its IAM are the [Exoscale field notes](exoscale.md).

**The vault** `<owner>-ci` holds what the strategy needs and nothing a workflow is handed otherwise; which items exist follows from the two answers and from the buckets the tenant keeps:

| Item | Fields | Read when |
|---|---|---|
| `app_<name>` | `server-actions-key` | every build of the app in CI, which puts the key into the output and the image (§ 4) |
| `github-app` | `client-id`, `private-key` | `plan` reads the operations repo's inventory for a deploy; the runner host's slots and the instances mint their runner configurations; `plx-update` and `changeset` push with it ([PLX-Updates](updates.md), § 5) |
| `deploy-ssh` | an SSH key | every deploy |
| `netbird` | `setup-key` | a deploy under `github` with `netbird` |
| `bucket-turbo`, `bucket-turbo-trusted` | `endpoint`, `region`, `access-key-id`, `secret-access-key` | the shared cache for `test`; the trusted cache for the plan, `e2e` and `publish` |
| `bucket-registry` | `endpoint`, `region`, `access-key-id`, `secret-access-key` | a runner host's playbook run, for the role's registry pair |
| `exoscale` | `ci-launch/key`, `ci-launch/secret`, `ci-selfdelete/key`, `ci-selfdelete/secret` | `hybrid`: `plan`, `cleanup` and `housekeeping` launch and delete; an instance deletes itself |
| `smtp-relay` | `host`, `port`, `username`, `password`, `from` | `hybrid`: the mails of a missed boot, a deadline, a sweep |
| `1password-connect` | the Connect server's credentials file and access token | a runner host's playbook run |

The GitHub App is the tenant's one App and the tenant's own, installed on every repo that mounts a verb.
It holds `Contents: write`, `Pull requests: write` and `Workflows: write`, for the pull request by which a repo takes a version and for the changeset a bump owes, which covers the read of the operations repo's inventory.
For the runners it holds `Administration: write` on the app repo where they register at the repository, or `Self-hosted runners: write` on the organisation where they register there.
Each job mints a token for the one repo and the permissions it needs, so the App's breadth is never a job's.
The App's permissions apply to every repo it is installed on, though, so it holds `Administration: write` beyond the app repo, and whoever holds its key can use it there; narrowing that takes a second App.
The two mounts that only push, `_plx-update.yml` and `_changeset.yml`, take the App's client ID and key from the forge where a repo holds them there (`PLX-Delivery/CIVault`), and from the vault otherwise.
They fail with one line naming both when a repo has neither, so that a tenant whose repos read nothing else from a vault needs none.
A tenant under `github` with no overlay and no cache buckets holds the first three items and nothing else.

A job reads the vault with the service account token, one request per secret reference and more.
1Password limits those requests per token and hour (1,000 on the individual and Teams plans, 10,000 on Business) and per account and day (1,000, 5,000 and 50,000), all service accounts together.
A pull request under `hybrid` costs on the order of a hundred, so a day of two tenants' CI exhausts the individual plan's account, and every later job of the day fails at its first read.
A runner host therefore runs a **Connect server** (`actions_runners_connect`): an encrypted copy of the CI vault, synced by one container and served on loopback by another.
It is created once per tenant in 1Password with access to that vault alone, and the slots carry its address and token in their environment, so the reads of every job on a slot leave the account's budget untouched.
A workflow does not choose between the two.
The first step of every job that reads the vault hands the job the service account token only where the runner carries no Connect server's address and token, since `load-secrets-action` warns on every read when it is given both.
A slot's job therefore never holds the service account token, and a tenant whose jobs all run on slots can leave the secret unset.
A launched instance and the forge's runners cannot reach loopback and keep the service account, so the budget is spent by `e2e` under `hybrid` and by everything under `github`.
The address the strategy mails to is a fact, the template answer `alerts_email`, passed to the workflows as an input.

**What a tenant sets up** once, by hand:

- Every strategy: the vault `<owner>-ci`, whose service account token is the one CI secret of every repo, with the items `app_<name>` per app, `deploy-ssh` and `github-app`.
  The App itself, with the permissions above, is installed on every repo, and each host's record in the inventory carries `plexus_deploy_target`.
  A tenant with no app to deploy and no vault sets `GH_CLIENT_ID` and `GH_PRIVATE_KEY` at its organisation instead.
- The caches, under every strategy, for a tenant that keeps them: the buckets `<owner>-ci-turbo` and `<owner>-ci-turbo-trusted`, each with a lifecycle rule expiring objects after thirty days; a storage key for CI with read and write on both, in the items `bucket-turbo` and `bucket-turbo-trusted`; and for each development machine or cloud session that writes the shared cache, a key of its own limited to `<owner>-ci-turbo` (`PLX-Delivery/TrustedCache`).
- `on-prem` and `hybrid`: a runner host in the inventory group `ci`, applied by the operations repo's `ci.yml` (`plexus.ci.playbook`), on the overlay with a policy that lets it reach the app hosts' SSH.
  Its playbook environment holds the App's credentials and, for the registry pair the role runs unless `actions_runners_registry` is off, the storage key of the item `bucket-registry`, with read and write on the pair's buckets and their creation; its slots are set by size (`actions_runners_slots`).
  Both reach the playbook as `op://` pointers the tenant adds to the operations repo's `secrets.env`, which the wrapper resolves from the vault ([PLX-Secrets](secrets.md)); the generated file holds neither.
  The role reads them as `CI_APP_CLIENT_ID`, `CI_APP_PRIVATE_KEY` and `REGISTRY_ENDPOINT`, `REGISTRY_REGION`, `REGISTRY_ACCESS_KEY`, `REGISTRY_SECRET_KEY`.
  A Connect server is created in 1Password (Developer tools, Infrastructure Secrets Management) with access to the CI vault.
  Its `1password-credentials.json` and access token go into the item `1password-connect` and reach the role as `CI_CONNECT_CREDENTIALS` and `CI_CONNECT_TOKEN`.
  A tenant that wants no upstream registry between it and its runners builds the environment image on the host from the same Dockerfile (`actions_runners_image_build`).
- `hybrid`: on the cloud, two IAM roles and keys, a security group admitting SSH only (for the diagnosis of a missed boot), an SSH key registered once, and a relay credential for the mails.
  The launch key may create, list, get, stop and delete instances and read templates, types, security groups and operations; the self-delete key may list, get and delete instances and read operations.
- `netbird`: a setup key whose policy allows the app hosts' SSH and nothing else.

Three trade-offs are named rather than implied.
The runner host persists between jobs, against "primitives should rarely remember anything".
The slots are the speed gain for every job but the large ones under `hybrid`, and what they keep is the tool caches and the pnpm store of the medium and large slots, the BuildKit service's layer cache, and the registry pair.
An hourly housekeeping timer on the host moves the pair to the new week's buckets and removes what the jobs leave behind.
The environment image updates with the version, since the forge stops scheduling onto a runner that falls far behind, and monthly is the floor.
And the write credentials in an instance's user-data are readable by the job that runs there, which is the same exposure as the secrets that job can read anyway, accepted for a tenant's private repos.


## Maintaining

The ops verbs are commands of `plx` and `plx-ci` ([PLX-CLI](cli.md)), and the reusable workflows that mount them carry no logic of their own.
Both ship from `plexus-ms/tooling` at the Plexus version, the tools on npm, the workflows by the version tag, so that a tenant's CI runs one number.
A tenant repo pins both tools in its `mise.toml`, and the pins move together with the workflow refs when the repo takes a version ([§ 3 PLX-Updates](updates.md)).
The verbs a workflow asks for are therefore the ones the pinned tools have.
Each verb's source file and each reusable workflow states in its header what it does step by step.
The verbs are tested in `tooling`, the deploy verb against a fake `ssh` and a fake `docker`, the instance verbs against a fake cloud.
A workflow is forge-specific and disposable, while a verb is portable and permanent, which is why logic never lives in the YAML.

The templates generate the tenant's workflows: `repo-turbo` for an app repo and, with `publishes_packages`, a package repo; `repo-operations` for the operations repo; `updates`, beside either, `plx-update`.
The upstream repos that are no template's consumer (`tooling` and `compendium`) mount `_check.yml` by hand: `tooling` with `test` on a push and `test`, then `e2e`, on a pull request, the compendium with `test` on a push.
`tooling`'s `e2e` creates each template as a newborn with `plx new` and runs the newborn's own verbs ([PLX-Updates](updates.md)).

§§ 4 to 6 carry no requirements: what they describe is done by the tooling and the templates, and the requirements the deploy verb serves are PLX-App's.
Preview environments per pull request are deliberately absent, a deferred decision with its trigger in § 6.8 PLX.
