---
title: PLX-Delivery – from a tested commit to a running or published artifact
short_title: PLX-Delivery
description: The pipeline of a repo, one job of the repo verbs and one of the deploy verb; the workflows the templates render in full for each kind of repo; declared environments, their branches and promotion; how an image and a package are published; what the deploy verb does; where the jobs run, the runner hosts and the caches they share; what happens when a deploy is red; and a repo's version, from its tags, and its release.
code: PLX-Delivery
maturity: standard
binds: repo
depends: [PLX-Repo]
consumes: [PLX-App, PLX-Stack, PLX-Host]
order: 17
---

A CI/CD system needs state (what exists), events (something changed), and procedures (make it so).
Plexus puts state in git, takes events from a forge someone else operates, and runs only stateless procedures.
This module is everything between a tested commit and a running container or a published package: the verbs a pipeline runs, the workflows that mount them, the branch model that decides what runs where, where the jobs run and the caches they share, the recovery when a deploy fails, and the version a repo releases.

It binds a repo, and each section says which kind: an app repo publishes images and deploys them, a package repo publishes packages, the operations repo deploys the stacks of software the tenant does not build and publishes nothing.
An app's side, its Dockerfile and its image's name, is [PLX-App](../contracts/app.md); a stack's side of being deployed, its compose file, its healthchecks and its directory on the host, is [PLX-Stack](../contracts/stack.md); the host's side is [PLX-Host](../contracts/host.md).


## § 1 The verbs and the jobs

> - `PLX-Delivery/ReleaseVerified`: A pipeline, run on the forge or by hand, MUST publish only content that has passed `test` and, for an app, the app's `e2e`, and MUST deploy only an artifact so published.

A pipeline runs two kinds of verb.
The repo verbs are root mise tasks of the repo ([§ 3 PLX-Repo](../contracts/repo.md)), which the job `repo` runs in a checkout exactly as a developer runs them, in the order of the gates: `test`, which runs `check` first, then `build`, `e2e` and `publish`.
`publish` puts the repo's tested artifacts into a registry: in an app repo each app's image (§ 4), in a package repo its packages (§ 5); the operations repo's is empty.
The delivery verbs are commands of `plx` ([PLX-CLI](cli.md)), the same for every repo, and no repo has a task for them ([§ 2 PLX-Repo](../contracts/repo.md)): `deploy` deploys each stack of the repo to the host the stack's environment file names (§ 6), `promote` moves an environment's branch (§ 3), and `release` tags the repo's next version (§ 9).
`deploy` never builds: the operations repo deploys images it never built, a rollback re-launches an image published long ago, and a re-run deploys the same artifact again.
Whatever operates on a repo without having written it reaches it only through these verbs (`PLX-Repo/OperatorBoundary`); the incantations behind them are the repo's own.

What has been done is decided by content, never by a diff.
Every task behind the repo verbs is keyed by Turbo's hash of its inputs, and a task whose hash a cache already holds is replayed from there (§ 8); `publish` is the one task never replayed.
The same inputs are therefore built once and tested once, whatever branch or run asks, and an app's image is built once per content and made once per content and version (§ 4).
That an image was tested follows from the order of the steps in one job, and nothing records it: `publish` runs only once `test`, `build` and `e2e` have passed in that job, on the same machine.
Hand-run, `publish` publishes what the checkout holds, and `deploy` deploys the images the commit names.


## § 2 Workflows and the pipeline

> - `PLX-Delivery/NoControlPlane`: A tenant MUST NOT operate its own CI control plane.
> - `PLX-Delivery/Forge`: The forge SHOULD be GitHub, used as the hosted service and not self-hosted.
> - `PLX-Delivery/GeneratedWorkflows`: A tenant repo SHOULD carry only the workflows its templates generate.
> - `PLX-Delivery/NoWorkflowLogic`: A tenant repo MUST NOT carry logic in workflow YAML.

This section binds every repo that mounts a verb on the forge; its template renders every workflow it carries in full, with the one exception of § 8.
A workflow is a mount, named after the occasion that runs the verbs, and a step of it is one command: logic lives in `plx-ci` and `plx`, never in workflow YAML.
No `run:` line holds an expression of the forge or logic of the shell: an input reaches a tool through the step's `env:`, and beyond a plain command a line holds at most a quoted variable of that `env:`, as the argument of a third-party tool that cannot read it from the environment, or is the step that leaves the overlay, `sudo netbird down || true`, which must not fail a job that has done its work.

The job `repo` runs the repo verbs in one checkout, in the order of the gates, as far as its workflow goes, with the `plx` and `plx-ci` the repo's `mise.toml` pins, on a `repo` slot (§ 8).
The job `deploy` runs nothing of the repo's code, on a `delivery` slot: it installs `plx`, `plx-ci` and the collection `plexus.platform` at the Plexus version the template wrote into the workflow, and Ansible at a major the templates state, and runs `plx deploy` (§ 6); a run installs Ansible and the collection whether or not a stack has a file for the environment, and `plx deploy` needs them only where one has.
It is never cancelled, since a deploy cut off between migrate and up would strand the host; it is queued, at most one running and the newest waiting, per branch.

`plx-ci setup` is the one step that prepares a job, of a kind it is told: `repo`, told with `--publishes` what the repo's `publish` puts into a registry (`images`, `npm`, `github` or `nothing`), `deploy`, `changeset`, `update`, and the promotion of an environment (§ 3).
It accepts a job `deploy`, and the job `repo` that publishes images in `on_push`, only on a declared `env/<name>`.
It does the logins to the forge's registries, finds the caches, joins the overlay on a forge runner, mints the token of the tenant's GitHub App for the jobs that need one, for the one repo and the permissions they need, and hands a later step the secrets it needs (§ 8); its header in `tooling` states its steps.
Actions of third parties appear where a step needs one, the checkout, mise, the upload of a failed suite's results and a package repo's `changesets/action`, each pinned by the template to a commit.

**An app repo** carries `on_commit` and `on_pr`, which `repo-turbo` renders, `on_push` where it declares an environment, and one more workflow for each environment that promotes itself (§ 3).
Their triggers are rendered from the environments the repo declares, each branch `env/<name>` listed by its name.

| Workflow | Started by | The job `repo` runs | Then |
|---|---|---|---|
| `on_commit` | a push to any branch but a declared `env/<name>`, `main` among them | `test` | – |
| `on_pr` | a pull request, tested as the merge result | `test`, `build`, `e2e` | – |
| `on_push` | a push to a declared `env/<name>`, or a run by hand on one | `test`, `build`, `e2e`, `publish` | the job `deploy`, of the environment `<name>` |
| the promotion of `<name>` | a green run on the branch `<name>` promotes from, where it promotes itself | – | `env/<name>` fast-forwarded (§ 3) |

Where a suite fails, the job keeps the suites' `test-results/` as an artifact of the run for five days, readable by whoever can read the repository.

`on_commit` runs `test` on a branch before a pull request exists, so that a failing check or test is known early and nothing is built for work in progress; where the developer's machine writes the shared cache, a push whose hook ran the same `test` costs the job a replay (§ 8).
`on_commit` runs on a push to any branch but an environment's, whatever files it changes, so that every such push has a run of its head commit, which is what an auto-promotion from that branch follows; `on_pr` starts no run for a change to nothing but Markdown, and the next run that does start loses nothing, since the hashes see past it.
A newer push to the same ref cancels a running job `repo`, `publish` included, in each of them, since nobody waits for the older commit's verdict.

**A package repo**, `repo-turbo` with `publishes_packages`, carries `on_pr` and `on_push`, and no `on_commit`, since its `main` admits nothing but pull requests.
`on_pr` runs the job `repo` through `test`, and the jobs of § 5 beside it.
`on_push`, on a push to `main`, runs the job `repo` through `build`, then the publish step of § 5; a run waits for the one before it and is never cancelled, so that two publishes never overlap.

**An operations repo**, `repo-operations`, carries `on_commit`, on a push to any branch but a declared `env/<name>`, its `main` among them, which takes an operator's direct pushes, and `on_pr`, each the job `repo` through `test`; `deploy`, the job `deploy` alone, on a push to a declared `env/<name>` (§ 6); and the promotion of each environment that promotes itself, as in an app repo.

**Every repo** that lists `updates` beside its repo template carries `plx-update`, one job that takes a Plexus version with `plx update` ([§ 3 PLX-Updates](updates.md)).

GitHub Actions *is* a control plane, but one someone else operates, with git as input; that is the allowed shape.
A runner host of the tenant's own (§ 8) is none either: the forge holds the runs and schedules the jobs, and the host executes the job it is handed and keeps no record of it.
The forge is tier-0 for deploys, so a forge outage means no automated deploys; running systems keep running, git is distributed, and the verbs stay hand-runnable, so it costs deploy availability, never data.
Not self-hosting avoids *operating* tier-0, not *depending* on it, and leaving GitHub means rewriting a few YAML files and keeping every verb.


## § 3 Environment branches and promotion

> - `PLX-Delivery/DefaultBranch`: Every repo's default branch MUST be `main`.
> - `PLX-Delivery/EnvironmentBranches`: A branch `env/<name>` MUST NOT take a commit of its own.
> - `PLX-Delivery/NoAppChangesets`: An app repo MUST NOT use changesets.
> - `PLX-Delivery/FastForwardPromotion`: A branch `env/<name>` MUST only ever be fast-forwarded.
> - `PLX-Delivery/PromotableMain`: `main` MUST stay promotable; unfinished or still-soaking work lives on feature branches, never parked on `main`.
> - `PLX-Delivery/NoSelectivePromotion`: Selective promotion (cherry-picks, path-restricted merges) MUST NOT be used.
> - `PLX-Delivery/SingleMonorepo`: A tenant SHOULD start with a single web monorepo (one repo holding `apps/` and `packages/` for one web ecosystem) and add a further app repo only for a product that persistently needs a release cycle of its own.

This section binds every repo with stacks, an app repo or an operations repo for the stacks it holds, and `PLX-Delivery/DefaultBranch` binds every repo.
`main` is the default branch of every repo, and every change lands there, by pull request or by push.
A repo without stacks, such as a package repo, has `main` alone and publishes from it (§ 5).

**Declared environments.**
A repo with stacks declares its environments in its root marker (§ 1.4 PLX), as a map keyed by the environment's name that names, for each, the branch it promotes from and whether it promotes itself:

```yaml
environments:
  staging:
    promotes_from: main
    auto_promote: true
  production:
    promotes_from: staging
```

`promotes_from` is required and names `main` or another declared environment, `auto_promote` is a boolean and false where it is left out, `main` is no environment's name, and a declaration whose sources form a cycle is invalid; `plx doctor` checks the declaration as configuration (§ 13.4 PLX).
The declaration is the one place that orders the environments: `staging` and `production` above are names the repo chose, and no tool reads a meaning into a name, so a repo with one environment or with three declares them the same way.
Every environment file of the repo's stacks names a declared environment, and every declared environment has a file in at least one stack (`PLX-Stack/FileNamesDeclared`, `PLX-Stack/DeclaredHasFile`).
Which host an environment *is*, which hostname, which values, is its file beside each stack ([§ 3 PLX-Stack](../contracts/stack.md)), one file per stack and environment, so a deploy reads only its own repo.
A stack without a file for an environment has no deployment there, and a push to that environment's branch publishes its apps' images and deploys nothing of it.
A repo that declares no environment has no pipeline of images and no deploy workflow, and `plx deploy` refuses it.
Two environments may share a VM or take one each, since both sit inside one tenant's trust domain and [PLX-Tenancy](../contracts/tenancy.md) partitions tenants, not environments.
The workflows are rendered from the declaration, so an edit of it is followed by `plx apply` (§ 1.4 PLX); an invalid declaration renders as none, which removes the pipeline's workflows, and `plx doctor` reports it.

**Environment branches.**
Each declared environment has its branch, `env/<name>`, which comes into being with the first promotion to it.
A push to it runs the pipeline that builds, makes the images and deploys the environment `<name>` (§ 2), and no other branch runs that pipeline, `main` included; a branch `env/<name>` of a name the repo does not declare runs none.
The branch only ever fast-forwards and takes no commit of its own, so it is always a pointer into the history of the branch it promotes from, and through it into the history of `main`.
Nothing in the tooling enforces that on the forge: `plx promote` and the auto-promotion only ever fast-forward and refuse otherwise, and the rest is the people who push.
An emergency is handled by a person with plain git and is no feature of any tool; a commit so made on `env/<name>` reaches `main` before the next promotion, which cannot fast-forward until it has.

**Promotion.**
Promoting an environment moves its branch to where its declared source is.
`plx promote <name>` fetches, then fast-forwards `env/<name>` on the forge to the head of `main` or of `env/<source>` as the remote has it, and creates the branch where it does not exist yet.
It takes no other argument and has no override, and it refuses a name the repo does not declare, a move that is no fast-forward, and a shallow clone whose history cannot tell.
Its push, like `plx release`'s, runs no pre-push hook of the repo.
It refuses as well when the branch of its source does not exist yet, and says to promote the source first; until then an auto-promotion has nothing to follow.
Where the branch already stands at its source, it moves nothing and says so.
What it makes is one push, which git itself refuses when it is no fast-forward, so a person without the tool promotes `staging` of the example with `git fetch origin` and `git push origin origin/main:refs/heads/env/staging`.
An environment with `auto_promote: true` is promoted by a workflow the template renders for it, after every green run on the branch it promotes from: the run of `test` on `main` (§ 2), or the pipeline's run, through its deploy, on `env/<source>`.
The meaning is the same for every source, and so is the push, which fails and moves nothing where the branch cannot fast-forward.
The promotion's job ends without promoting where the head of the source is no longer the commit of the run it follows, since the run of that newer commit promotes it; `plx promote` by hand promotes the head of the source.
A branch the job promotes therefore receives the commit whose run on its source was green, save for the window between the job's comparison and its push, in which a newer push to the source is promoted as well.
Where the job does not promote, it says so on the run.
The job's one condition is the followed run's outcome, not a name.
The promoting push is made with the token of the tenant's GitHub App (§ 8), so that it starts the pipeline on `env/<name>`: a push with a workflow's own token starts no workflow; the job's checkout takes the whole history, from which `plx promote` tells a fast-forward.
The forge runs a promotion workflow from the default branch's copy alone, so a repo whose default branch is not `main` has none (`PLX-Delivery/DefaultBranch`).

The model: **the unit of deployment is the stack; the unit of promotion is the repo.**
Publishing acts per app and deploying per stack, both on content: a push to `env/<name>` builds exactly the apps whose inputs, their own directory plus every workspace package they depend on, changed (§ 4), deploys every stack of the repo that has a file for `<name>`, and restarts only the services whose image or configuration changed (§ 6).
The decision is a content hash per app, Turbo's hash of the app's `build` task, which covers merge commits, squash merges, multi-commit direct pushes and force-pushes identically, stateless and without bookkeeping: a docs-only change builds nothing, and a `packages/ui` change rebuilds its dependents.
Images are made on a push to an environment's branch alone, never on `main`.
The first environment a commit reaches builds what is new, and a promotion further on builds nothing that an environment before it built: only an app whose inputs differ from everything the registry has seen is built again, and a new version gives an image no more than the version (§ 9).

Promotion is the whole repo: promoting `<name>` asserts that *everything on its source is ready for `<name>`*.
Selective promotion would put into an environment a repo state that never ran in the one it promotes from, destroying the one guarantee environment branches exist to give.
Since an environment's branch takes no commit of its own, nothing is ever merged back: every change, a fix included, lands on `main` and reaches each environment by promotion, which is why `main` stays promotable.
Release tooling built for registries (changesets) has nothing to version in an app repo, whose version is its tags (§ 9), which is why it is excluded outright; packages version by different physics (§ 5), and the two models are never mixed.

Two boundaries of the model.
The operations repo's playbooks have no release cycle: its ops side is not an app, and applying it is a playbook run by an operator, never by CI ([§ 1 PLX-Platform](platform.md)); the stacks it holds, of software the tenant does not build, are stacks like any other, with environments it declares and branches it promotes as above, which its `deploy` deploys (§ 6).
And the escape valve is a repo split, not a process patch: two products in one tenant that *persistently* need independent release cadences go to two repos, inside the same org and on the same contract, and promotion never becomes partial.


## § 4 Publishing an image

This section binds app repos.
An app's image is a copy of the output its `build` left, named by its commit (`PLX-App/ImageName`) and carrying the version of that commit (§ 9), in the tenant's forge registry under the tenant's own organisation, and pushed with the job's own forge token.
The repo's `publish` makes every app's image once, at the checkout's root, after Turbo's `publish` run has built every app: `plx-ci image` takes `apps/<app>/` as the build context, as `build` left it, and the app's `apps/<app>/Dockerfile`, which does not build the app (`PLX-App/Dockerfile`).
The image's key is Turbo's hash of the app's `build` task together with the version of the commit (§ 9); the hash is asked of Turbo and never of a file the app writes, so one rule serves an app of any toolchain.
An image the registry holds under the key is only tagged with the commit; where the registry holds one of the same hash under another version, the new image is made from it by adding the version, without building its content again; any other is built for linux/amd64 and pushed under its key and its commit.
The step runs outside Turbo so that it sees every variable the build's hash reads, which a Turbo task's strict environment drops.
The hash is the one the build ran with only where git ignores the build output (`PLX-App/WorkspacePackage`), since the output would otherwise be an input of the hash it is keyed by.
The hash covers the Dockerfile and `.dockerignore` only while they are among the build's `inputs`, which the default includes; an app that narrows its `inputs` keeps its hash when they change, and its old image is only tagged.
No app writes the registry check or the build itself, and the header of `plx-ci image` in `tooling` states its steps.
The registry is the one place that says whether an image exists, so the cache and the registry cannot disagree, and a change to tests alone publishes nothing new, since test files are not inputs of `build` ([§ 2 PLX-JS](js.md)).
Nothing starts the image or its compose file before the deploy of the first environment it reaches; the deploy's healthcheck and rollback are the image's check (§ 6).

The build happens outside Docker, and its output runs only on the platform it was built on, so `plx-ci image` refuses to make an image from it on a machine other than Linux x64; the Dockerfile of `app-nextjs` copies the one directory into a Debian slim base pinned by digest ([§ 7 PLX-App](../contracts/app.md), [§ 3 PLX-JS](js.md)).
Where the job reaches a trusted cache server, the `build` that `e2e` and `publish` depend on is restored from what the step `build` wrote, and the image is the directory `e2e` tested; where it reaches none, each of the three steps builds the app again from the same inputs, and the image is a build of the content `e2e` tested, not of its directory.
A repo has one server-actions key for all its apps, the field `server-actions-key` of the item `repo_<repo>` in the vault `<owner>-ci`, which `plx-ci setup` reads and hands to the `build` and `publish` steps alone.
The key is no input of the hash and lies in plain text in the output, so in the trusted cache and in every image; development machines never get it, and a new key is taken together with a change that moves the build hash.
Publishing for one platform (amd64) is the default; multi-arch is a deferred decision with a trigger (§ 6.7 PLX).

Images accumulate in the forge's registry unboundedly, each under its commit, which rollback and re-deploys rely on.


## § 5 Publishing a package

This section binds package repos.
Packages are published into a registry keyed by semver, and that different physics wants a different branch model from the apps'.
A package repo is trunk-based on a single `main`, versioned and published by **changesets**, which accumulates changeset files on one branch and bumps them in one pull request there; a second long-lived branch would force reconciling version numbers on every release.
Changeset files have random names and the bump is one central step, so simultaneous feature branches never conflict and never double-publish.
The repo's `publish` task is `changeset publish`, which builds nothing, so the job `repo` of `on_push` runs `build` before `changesets/action`, whose publish script is `mise run publish` (§ 2).

How a release runs:

- **Two phases.** Changesets accumulate on `main`; `changesets/action` opens a "version packages" pull request that bumps versions and writes changelogs; merging it publishes.
  The only manual step is recording a changeset with each publishable change; versioning and publishing run in CI, never locally.
  `on_pr` runs `test` plus a `changeset status` guard that fails when a publishable change ships without a changeset; an empty changeset records a no-release change.
  The "version packages" branch is exempt from the guard: `changeset version` builds it by consuming the changeset files it releases, and it is pushed with the workflow's own token, which starts no workflow, so its pull request runs no checks.
  Changesets formats nothing it writes (`"format": false` in `.changeset/config.json`), since Biome formats no Markdown there and changesets would start it in a way pnpm cannot run.
- **The bot's changesets.** The update bot writes no changesets, so its branches are exempt from the guard, which counts any file changed under a package's directory and so would trip on a devDependency bump that owes no release.
  They get their changeset from `plx changeset --commit`, which the job `changeset` of `on_pr` runs on the bot's branches; it commits the file under an author the bot ignores ([§ 2 PLX-Updates](updates.md)) and pushes it with the token of the tenant's GitHub App, so that the new head runs the repo's checks.
  A moved runtime dependency owes a patch, a moved peer range a major, a devDependency nothing; the verb's header in `tooling` states the rule in full, which is the ecosystem's (pnpm's `update --changeset` applies the same one).
  It holds because a package declares what it ships: nothing is bundled into a published artifact, so a release of a dependency releases its dependents through the declared graph.
- **Token-less via OIDC.** Publishing to npm authenticates through GitHub OIDC *trusted publishing* (`id-token: write`), not a stored npm token, which also makes provenance automatic.
  A package cannot be registered as a trusted publisher until it exists, so each package's **first** publish is a one-time manual `npm publish`, token-authenticated and therefore *without* provenance; the attestation chain starts at the second release.
- **Tags and GitHub Releases are automatic:** `changeset publish` tags each `@plexus-ms/<pkg>@x.y.z`, the action pushes them and cuts a Release from the changelog.
  The release branch (`main`) is protected by a ruleset requiring the pull request's checks, the jobs `repo` and `changeset-status` of `on_pr`; keep it that way, since this is what stands behind the upstream guarantees (§ 1.6 PLX).

A `@plexus-ms/*` package is tenant-neutral methodology, never substance; this is the standard's guardrail and it binds every publish.
A tenant publishing packages of its own ([§ 1 PLX-Updates](updates.md)) takes the same shape, into the forge's package registry instead of npm: the template's answer `package_registry` is `github`.
The packages are private to the tenant, carry the tenant's forge organisation as their scope, which that registry requires, and name the registry in their `publishConfig`.
`publish` authenticates with the workflow's own token (`packages: write`), so there is no stored token here either, no trusted publisher to register and no manual first publish.
A repo that installs such packages says so with the answer `private_packages_scope`.
The template then maps the scope to the registry in `pnpm-workspace.yaml`, exempts it from the release age there and in the update bot's rules ([§ 2 PLX-Updates](updates.md)), and grants the repo's workflows `packages: read`.
No repo holds a token for reading: a CI job writes its own token into a user-level npmrc of its own, and a developer keeps one in `~/.npmrc`.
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

This section binds every repo that deploys: app repos through their pipeline, and the operations repo for the stacks it holds.
It describes what the deploy does, so the contract requirements riding on it ([§ 7 PLX-Stack](../contracts/stack.md), [§ 9.2 PLX-Stack](../contracts/stack.md)) make sense.
Its behaviour is documented here rather than required; the contracts it serves are what carry requirements.

The deploy is `plx deploy` ([PLX-CLI](cli.md)), and the work on a host is the stack playbook's, which ships in the collection `plexus.platform` ([§ 1 PLX-Platform](platform.md)).
`plx deploy` finds the stacks of the checkout that have a file for the environment it deploys, and resolves the image of each app for the commit, the one `PLX-App/ImageName` names, to its digest.
It renders each stack's `compose.yaml` from the checkout, with each app's image pinned by its digest in place of `${PLEXUS_TAG}` (`PLX-Stack/ImageRef`).
It hands a container no version and no commit: what a container knows of them is what its image carries (§ 9).
A repo with no stack, a problem the stack loader reports, a missing `ansible-playbook` or collection where some stack has a file for the environment, and an image that does not resolve each refuse the whole run before any host is reached.
It hands the rendered file and the environment's file to the stack playbook, once per stack, all at once, by the `ansible-playbook` on its path, with the collection installed at the Plexus version the repo is on, which the verb does not check and whose install brings what it depends on.
The stack playbook runs where `plx deploy` runs, a CI job or a person's machine, against the one host the environment's file names, as the deploy user and with no privilege escalation but the one rule that reloads the proxy, and is never installed on a host.
It lays out the environment's directory, `/opt/stacks/<stack>-<environment>/`, where it is new, and writes `.env`, `.env.secret` and, where the environment has a `hostname`, its port and its route ([§ 3 PLX-Platform](platform.md)).
Then it writes the rendered file there; where that file changed it pulls and, where the file declares `migrate`, runs it; it brings the stack up and waits for every service that declares a healthcheck to report `healthy`.
A run in which no file changed re-creates no container.
On failure it restores the files it replaced together and brings the stack up again; the route is not rolled back, since it joins the hostname to a port that does not change.
The header of the stack playbook in `tooling` states its steps.

A failure before `up`, a pull or a migrate, leaves the running containers as they were, so the previous deployment keeps serving; the failing job is the alert.
Since every app's image is pinned by digest, a promotion restarts only the services whose image or configuration changed, and so does the operations repo's deploy of every stack on every push.

The deploy reads everything from git (the compose file and the environment's file), from the vault (the secrets) and from the host (`docker ps` is runtime truth) and stores nothing.
"Which release is live" is the running container's image, queryable from reality, which carries the repo's version and the commit it was built from (§ 9), and equally the digest pinned in the compose file the host serves from.
Rollback needs no memory across runs: the host keeps the previous copy of each file it replaced, `.env.secret.prev` among them, and the images it pins are still in the host's cache.
A secret removed from an environment leaves its last value in `.env.secret.prev`, mode 0600, on the host, until `.env.secret` changes again.
The rollback path never pulls: it has to work while the registry is down or a tag has been pruned, so it re-launches the cached images under the compose file the stack was serving from.

The wait is deadline-based, not one-shot: the deploy waits until every service that declares a healthcheck reports `healthy` to Docker or a deadline expires, so a transient blip inside the window is absorbed.
The deadline is sixty seconds for the whole wait, and a healthcheck's `start_period` does not extend it.
A down database fails the deploy, correctly, since the new code cannot serve, and the ensuing rollback is harmless by idempotence; the deploy acts on *whether* the services turned healthy, never on *why* not.
The alert is deliberately minimal: hand-run, it is the deploy's nonzero exit and its stderr; mounted in CI, the failing job *is* the alert, surfaced however the forge notifies.
A richer channel is an observability concern (§ 12.4 PLX).

Rollback's limit: it re-ups the previous images; it never reverses a migration.
Where the compose file changed, `migrate` has already run by the time a healthcheck fails, and the old code comes back up against the new schema.
That is sound only because the stateful profile makes it sound: every migration is backward-compatible with the release the environment currently runs (`PLX-Stack/Stateful/ExpandContract`).
For the rare deploy that deliberately breaks that discipline, reverting is a restore from backup, not a re-up.

A *first* deploy has no previous compose file: if a service does not turn healthy, the deploy takes down the containers and networks it started, keeps the volumes, and fails loudly, and bringing a new stack up is the operator's supervised act.
The deploy removes no environment: a failed first deploy takes down only what it started, and a service the compose file drops is removed with the next deploy ([§ 3 PLX-Platform](platform.md)).
`compose up -d` re-creates containers in place, so every deploy that changes a service costs it a few seconds of downtime, the accepted trade at this scale; zero-downtime choreography is a deferred decision with a trigger (§ 6.9 PLX).

The deploy has a fence, and crossing it takes a deliberate, documented decision: no persistent state, no daemon, no UI, no reconciliation loop, no provisioning of platform resources at deploy time.
Anything outside it is an existing tool's job or an architecture change; whatever answers zero downtime, it stays a verb, not a reconciler.

A deploy reads only its own repo: the stacks, their compose files and their environment files in the checkout of the commit, and nothing of the operations repo or of any other.
A job `deploy` runs `plx deploy` in that checkout: it takes the environment from the branch `env/<name>` it runs on, and deploys every stack of the repo that has a file for that environment.
The operations repo's does the same in its own checkout, where every stack is of software the tenant does not build and so runs the images its committed compose file pins; started by hand, it can be run dry.
Either deploys the stacks all at once; each stack's narration is printed as one block, and the run ends with one line per stack.
A stack that ran ends with the stack playbook's own result, `✓` for a deploy that went through and `✗` for one that was rolled back or failed; the verb adds its own lines for a stack without a file for the environment, an interrupted run and a run that ended before the playbook's last line, and the header of `deploy.ts` in `tooling` holds the words.
In CI a run whose environment files list secrets and that has neither the token of the CI vault nor a Connect server is refused before any host is reached.
The exit code decides: one stack's failure stops no other's deploy and fails the run, a stack without a file for the environment is a skipped line and no error where another stack has one, and a run in which no stack has a file for the environment fails, since a silent omission would report a deploy that never ran.
A signal to `plx deploy` stops every playbook run, reports the stacks it stopped as interrupted and ends non-zero, and a playbook run that takes more than an hour is stopped and fails.
Arguments after `--` reach every playbook run, and what the playbook refuses is in its header.
Two deploys of one environment at once are not supported and can both fail, so whoever deploys by hand keeps clear of the pipeline's run.
Hand-run, it is `plx deploy --environment <name>` in any repo's checkout, which refuses a name the repo does not declare, and the person needs `ansible-playbook`, the collection, ssh access to the host as the deploy user, a session of the vault's CLI where the environment has secrets, and Docker with buildx logged in to the registry where a stack with a file for the environment runs an app of the repo, all only where some stack has one.
`plx -n deploy …` reads everything, the digests among them, and runs each stack's playbook with `--check --diff`: it reaches the host, changes nothing there, and keeps the rendered files in a temporary directory it names, and the `ansible-playbook` command it prints, without `--check --diff`, is the deploy, which is what makes a forge-less deploy possible, with or without the tool.
The deploy host is substance: the `host` of the environment's file ([§ 3 PLX-Stack](../contracts/stack.md)).
It is reached over the tenant's overlay network or a public forward, whichever the tenant's platform provides (§ 8).


## § 7 Failed deploys and recovery

> - `PLX-Delivery/PromotionFreeze`: A person who promotes an environment by hand MUST NOT do so while the last run on the branch it promotes from is red.
> - `PLX-Delivery/Recovery`: Recovery from a failed deploy MUST be a re-run of the failed job or a hand-run deploy of the same artifact, never an empty commit.

A failed deploy parks promotion, and recovery is named, not improvised.
After the rollback and alert (§ 6), the environment's branch is ahead of what actually runs, until a deploy of the branch goes through.
Closing the gap is the operator's move, using mechanisms that already exist: re-run the failed job (same SHA, same artifact) once the cause is fixed, invoke the hand-runnable deploy verb directly, or promote a fix, whose deploy deploys every stack of the repo again (§ 6).
A red run on an environment's branch, its deploy above all, directly falsifies that the branch is ready for the environments that promote from it, hence the promotion freeze.
An environment that promotes itself is promoted only after a green run on its source, and to the commit that ran but for a short window (§ 3), so the freeze is kept for it without a person's act; a hand-run promotion is the person's to keep it for.


## § 8 Where the jobs run

> - `PLX-Delivery/PrivateRunners`: A runner of the tenant's own MUST serve only that tenant's private repos.
> - `PLX-Delivery/CIVault`: What a CI job reads MUST live in the vault `<owner>-ci` ([§ 3 PLX-Secrets](secrets.md)), and what a runner host reads when it is set up in the vault `<owner>-ci-host`, which no job reads; a job MUST read `<owner>-ci` through its runner's Connect server or with one service account token, which is then the one secret of that vault its repo holds, and CI's credentials MUST reach a workflow in no other way; the exception is the credentials of the tenant's GitHub App, which a repo that reads nothing else from the vault MAY hold on the forge instead, as the variable `GH_CLIENT_ID` and the secret `GH_PRIVATE_KEY`.
> - `PLX-Delivery/TrustedCache`: A key of the tenant's cache buckets MUST NOT be held outside its runner hosts and the vault `<owner>-ci-host`, and a token of a trusted cache server MUST NOT be held outside the runner hosts, the vaults `<owner>-ci` and `<owner>-ci-host`, and CI's jobs; a development machine or an agent session MAY hold the token of a shared cache server.

This section binds every repo that mounts a verb on the forge, and the tenant that keeps runner hosts and caches.
Three questions of the template decide where a repo's jobs run and what they reach, each answered per repo and a fact rather than a secret:

- the **strategy** (`ci_strategy`): `github`, the forge's runners, or `byom`, slots on runner hosts of the tenant's own;
- the **overlay** (`ci_overlay`), how a deploy reaches the app hosts;
- the **cache host** (`turbo_cache_host`), the runner host that serves the tenant's caches on the overlay.

The repo variable `CI_STRATEGY` overrides the strategy for the next run.
While the tenant's runner hosts are down, `CI_STRATEGY=github` puts the next run on the forge's runners without a commit, and deleting it is the way back.

**Slots.**
A runner host runs container slots of two kinds, named for the jobs they run, and a job asks for one by its label, `ci-repo` or `ci-delivery`; under `github` it asks for `ubuntu-latest`.
A `repo` slot runs a repo's own code, the jobs `repo`, `changeset` and `update` among it.
It shares the host's tool caches, pnpm store and Playwright's browsers with the other `repo` slots, and holds the tokens of the host's cache servers.
A `delivery` slot runs `deploy` and nothing of a repo's code, mounts nothing another job can write, and holds no cache token.
A job on a `repo` slot can therefore change a tool or a stored package that a later job there runs, a build that holds the trusted cache's token and the server-actions key among them; that is accepted inside CI, which is the trusted cache's boundary.
The code of a `repo` slot also holds the Connect server's token, which reads the deploy key and every runtime secret of the vault `<owner>-ci` ([§ 4 PLX-Secrets](secrets.md)).
Separate `delivery` slots therefore do not keep the deploy key from a `repo` job; they keep a `repo` job from changing what a deploy runs, and give a deploy no cache token.
The role `actions_runners` takes the slots as a map by kind, each with a count and a memory cap, and its defaults in `tooling` say how a slot registers: just in time, for one job in a fresh container of the environment image, so that nothing registered outlives its job and no registration token is stored.

**The runner host** holds its slots, the BuildKit service, its two cache servers and the environment image, and runs nothing else.
There is one way to set one up, whether it lasts for years or for hours, on the tenant's own hardware or rented: user-data given to a stock Debian machine at its creation, which installs the collection `plexus.ci` at a pinned Plexus version and runs its playbook against the host itself.
The role is the one implementation, and the user-data holds no logic: it states the slots by kind and whether the host serves its caches on the overlay, and carries one secret, the token of a service account that reads the vault `<owner>-ci-host`.
The playbook locks the host down first and then reads that vault and sets up the rest; its header in `tooling` states the steps and the values it takes.
The host drops all traffic to the provider's metadata addresses, where the user-data is served, from every sender but cloud-init's own units, so that no job reads it, not even through the BuildKit service.
A host with a `delivery` slot joins the tenant's overlay, since `deploy` reaches the app hosts over it, and so does the cache host (below); a host with `repo` slots alone needs none.

A runner host is created and destroyed with Terraform.
`tooling` ships two modules: one renders the user-data for a machine of any kind, and one creates a runner host on Hetzner Cloud from a few variables, its name, its machine type and location, its slots by kind and whether it serves its caches on the overlay, behind a provider firewall that admits nothing inbound but SSH from the networks the tenant names.
Under `byom` the tenant's operations repo holds a Terraform root in `ci/`, rendered by `repo-operations`, which calls that module once per entry of a map of hosts, and its task `ci-hosts` runs Terraform there with the provider's token and the bootstrap token resolved from `op://` pointers.
A host is added to the map and applied to create it, and removed and applied to destroy it, and the root's state says which hosts exist.
The template asks where the root's state is kept, an S3-compatible bucket by its name, endpoint and region, whose keys reach Terraform as `op://` pointers, and renders the backend once and never re-syncs it; a tenant that names no bucket gets a local backend, whose header tells it to keep the state somewhere durable.
Before an apply removes or replaces a host, the operator runs `ci-runner-unregister` on it as root, which takes its runners off the forge, waiting for the jobs in flight or, with `--now`, stopping them.
A runner host is replaced, never updated: a new Plexus version or a new slot configuration is a new machine, and the old one is destroyed.
The playbook can be run again by hand on the host, and nothing schedules it; nothing starts or destroys a runner host by itself, and no playbook run from outside manages one.

**The environment image** is the one machine a job meets on a slot and on an agent's Linux machine: the official runner with mise, `plx-ci`, the vault's CLI and Docker's client, built on the runtime base image of `app-nextjs`, so that a build in it runs on the Debian release of the image that ships, published from `tooling` at the Plexus version and pinned by the role.
Every slot runs it on the host's network with no capability, so without sudo, without a Docker socket, which would be root on the host, and under the memory cap of its kind.

**The BuildKit service** builds the images of `publish` for every slot, one daemon on the host's loopback that the role names to every slot as `BUILDKIT_HOST`; the role's defaults in `tooling` state how it is reached and fenced.
It is shared by every job on the host, and so are its bounded memory and its layer cache: any job that reaches it can prune the cache.

**The caches** are Turbo's remote cache, which replays a task whose inputs did not change from an earlier run on any machine that reads the same bucket.
Each tenant keeps two buckets, with a lifecycle rule that expires objects after thirty days as their only eviction:

- the shared bucket, `<owner>-ci-turbo`, holds `check` and `test`, written by CI and by every development machine and agent session of the tenant, and the `build` and `e2e` of those machines, which CI never reads;
- the trusted bucket, `<owner>-ci-turbo-trusted`, holds `build` and `e2e`, and is written by CI alone (`PLX-Delivery/TrustedCache`).

Every runner host runs two long-lived cache servers, one per bucket, for its own slots: the shared one on port 8585 and the trusted one on port 8586 of the host's loopback.
The host generates their tokens when it is set up, hands them to its `repo` slots alone and sends them nowhere else, and keeps the buckets' keys in files only root can read.
Any number of hosts serve the same two buckets, so every machine of the tenant sees one cache, and no job starts a cache server.
One permanent runner host per tenant, the cache host, also serves the two servers on its overlay address, with fixed tokens from the vault: its one pair of servers listens on every address, with the fixed tokens for its own slots too, and its firewall admits the two ports on loopback and on the overlay alone.
The shared server's fixed token is given to development machines and agent sessions; the trusted server's is held by CI alone, for a job on the forge's runners.
That only CI's ephemeral peers reach the trusted port there is a policy of the tenant's overlay, set by hand.

A repo names its cache host in the answer `turbo_cache_host`, which `repo-turbo` renders into its `mise.toml`, and empty means no remote cache.
The answer serves development machines, agent sessions and jobs on the forge's runners, and a slot's environment, which names its own host's servers on loopback, overrides it; the tokens come from the environment, as `PLX_TURBO_SHARED_TOKEN` and `PLX_TURBO_TRUSTED_TOKEN`.
A job on the forge's runners of a repo that names a cache host joins the tenant's overlay as an ephemeral peer to reach it, where the overlay is `netbird`, and `plx-ci setup` hands it both fixed tokens; any other machine off the overlay runs without a remote cache.

The mise tasks call Turbo through `turbow`, a script `repo-turbo` renders into the repo, which picks the server by the verb and by whether it runs in a job of the forge: in a job `build`, `e2e` and `publish` use the trusted server, or the job's local cache where none answers, and every other run the shared one.
Where it reaches no server the verb runs without a remote cache and says so, but in a job a trusted server named without its token fails the verbs that would use it, since running on would hide a runner set up wrong; its header states every case, and a green job shows that the tasks passed, not that a cache was reached.

Nothing restored from the shared bucket may enter a build that ships, and in a job no build is restored from it at all.
In an app repo that holds by construction: `check` and `test` have no outputs and depend on no build ([§ 2 PLX-JS](js.md)), so the shared cache puts verdicts into a checkout and no files, and no cleaning step and no second job guard it.
In a package repo `check` and `test` read the builds of the packages they import, so in a job they first run every task `build` their task graph holds, in a Turbo run of their own against the trusted server and the job's local cache, or that cache alone where no trusted server answers, and then run against the shared server, which Turbo asks for no build it finds in the local cache.
The guarantee holds for the tasks named `build`: a `check` or `test` that reads the outputs of a task by another name is outside it.
A pass of `check` or `test` on a development machine therefore counts in CI, and its `build` and `e2e` never do.
CI is the boundary of the trusted bucket, and the jobs of a pull request are inside it: a pull request's `build` and `e2e`, and in a package repo the builds its `check` and `test` read, read and write the trusted bucket as a push to an environment branch does, under the hashes of the content they build.
`TURBO_TEAM` is the repo's `<owner>-<repo>` on every machine, so that CI and a development machine find each other's entries; it keeps a tenant's repos apart inside a bucket and is no access control.
Cache artifacts are not signed: who can write a bucket decides what it holds.

**The overlay** is how `deploy` reaches an app host that has no public SSH.
Under `none` the host is reached at the address the environment's file names, a public one or a forward.
Under `netbird` a job on the forge's runners joins the tenant's overlay for its length, as an ephemeral peer, and leaves with the job; its setup key comes from the vault, and the key's policy allows the app hosts' SSH and the cache host's two ports and nothing else.
A job on a slot joins nothing: it shares its host's network, which is on the overlay where the host has a `delivery` slot, and a `repo` slot reaches the caches on its own host's loopback.

**The vaults.**
What a job reads lives in the vault `<owner>-ci`, and `plx-ci setup` reads it through one function: through the runner's Connect server where the runner carries one, and with the service account otherwise, so that no workflow has a step or a condition for that choice.

| Item | Fields | Read by |
|---|---|---|
| `repo_<repo>` | `server-actions-key` | the job `repo` of an app repo (§ 4) |
| `github-app` | `client-id`, `private-key` | the jobs that push, `update`, `changeset` and an environment's promotion, where the forge holds no credentials of the App ([PLX-Updates](updates.md), §§ 3 and 5) |
| `deploy-ssh` | `private key` | the job `deploy` of every repo that deploys |
| `netbird` | `setup-key` | a job on the forge's runners under `netbird` |
| `turbo-cache` | `shared-token`, `trusted-token` | a job on the forge's runners of a repo that names a cache host |

What a runner host reads when it is set up lives in a vault of its own, `<owner>-ci-host`, and reaches no job: the key of the tenant's GitHub App, the buckets' keys, the overlay's setup key, the Connect server's credentials, and the cache host's fixed tokens.
Whether an app repo's workflows hand their jobs the service account token of `<owner>-ci` is the answer `ci_service_account`; with no, they do not mention it, for a repo whose jobs all read the vault through a Connect server; a package repo's and an operations repo's hand it to their jobs `changeset` and `update`, and to no job `repo`; the job `deploy` of a repo that deploys, where it answers `ci_service_account` yes, hands it to its setup step, which reads the deploy key and the overlay's setup key, and to the step of `plx deploy`, whose stack playbook resolves the environment files' pointers, which a tenant keeps in the vault `<owner>-ci`; where the runner carries a Connect server, `plx deploy` reads through it and does not use the token, as setup does.
1Password limits the reads of a service account per hour and per day, which a day of CI can exhaust on 1Password's smaller tiers.
A runner host runs a **Connect server** of its own where the tenant asks for one (`actions_runners_connect`), an encrypted copy of the CI vault on loopback whose address and token every slot carries, so that its jobs' reads leave that budget alone; without one, its jobs read the vault with the service account.
Whether one set of Connect credentials serves several hosts at once is untried.
The Connect server's token reads every secret of the CI vault, so on a host that runs one a `repo` slot can read every item of that vault.

The GitHub App is the tenant's one App and the tenant's own, installed on every repo that mounts a verb.
It holds `Contents: write`, `Pull requests: write` and `Workflows: write`, for the pull request by which a repo takes a Plexus version, the changeset a bump owes and an environment's promotion; for the runners, `Self-hosted runners: write` on the organisation, or `Administration: write` on the one repository they register at.
`plx-ci setup` mints the token of the jobs that need one, `changeset`, `update` and an environment's promotion to push to their own repo, for that one repo and the permissions they need, but whoever holds the App's key can use its permissions on every repo it is installed on; narrowing that takes a second App.
The jobs that only push, `update`, `changeset` and an environment's promotion, take the App's client ID and key from the variable `GH_CLIENT_ID` and the secret `GH_PRIVATE_KEY` where the repo or its organisation holds both (`PLX-Delivery/CIVault`), and from the vault otherwise; a job that has neither fails in one line that names both.
On GitHub Free, organisation secrets and variables reach public repositories only.

**What a tenant sets up** once, by hand:

- The vault `<owner>-ci` with the items above, among them `deploy-ssh` for every repo that deploys, the runtime secrets the environment files' pointers name, in the shape `op://<owner>-ci/<stack>/<environment>/<field>`, and its service account token ([§ 3 PLX-Secrets](secrets.md)); and the App, installed on every repo.
  A tenant with no app to deploy and no vault sets `GH_CLIENT_ID` and `GH_PRIVATE_KEY` at its organisation instead.
- The caches, for a tenant that keeps them: the two buckets with their lifecycle rule, and a storage key for each in `<owner>-ci-host`.
- Under `byom`: the vault `<owner>-ci-host` with its items and a service account that reads it alone, the hosts in the map of the operations repo's `ci/` with the provider's token its pointer names and a durable place for its state, and, where a host runs one, a Connect server in 1Password with access to the CI vault alone, which holds the deploy key and the runtime secrets.
- Under `netbird`: a setup key whose policy allows the app hosts' SSH and the cache host's ports, and the policy that admits only CI's ephemeral peers to the cache host's trusted port.

**The sweep** is the workflow `housekeeping` of an operations repo that answers `housekeeping`, which sweeps daily the throwaway instances that the pipelines of an earlier Plexus version launched.
It is the one workflow a template renders that calls a reusable workflow of `plexus-ms`, `_housekeeping.yml` of `tooling` at the Plexus version the repo is on, and both leave with the question once no tenant has such instances.

Two trade-offs are named rather than implied.
A runner host persists between jobs, against "primitives should rarely remember anything": what it keeps is the tool caches and the pnpm store of its `repo` slots and the BuildKit service's layer cache, and it is replaced, never repaired.
Where a runner host shares a hypervisor with the stacks it deploys, CI is down whenever they are, and the fix that would rescue them cannot pass it; the deploy verb being hand-runnable and the fallback being one variable away is what makes that acceptable.


## § 9 Versions and releases

This section binds every repo that releases, and the version reaches the images of a repo with apps.

**A repo's version** is a plain semver git tag, `X.Y.Z` without `v`, and no file in the repo holds it.
It is the repo's own number, not the Plexus version the repo is on, which its root marker names (§ 1.5 PLX).
The version of a commit is the highest semver among the tags reachable from it, and `0.0.0` where there is none; tags of any other form, such as the tags changesets writes for a package (§ 5), are ignored.
A commit after a tag carries that tag's version, so a version names its release and every commit after it until the next.
A package a repo publishes keeps its own semver, by changesets, in its `package.json` (§ 5).

**Releasing** is `plx release [major|minor|patch]`, `minor` where no step is given, run by someone logged in to `gh`.
It fetches, computes the next version from the version of `origin/main`, tags `origin/main` with it, pushes the tag, and creates a release on the forge that lists the subjects of the commits since the previous tag.
It moves no branch and touches no file, and its tag is lightweight; the first release of a repo without tags is `0.1.0`.
It refuses where `origin/main` holds no commit since the previous version, and a run that failed after pushing the tag is finished by running it again while `origin/main` still stands at the tag, and cuts the next version otherwise.
The release is an ordinary one, which can be edited, and not immutable like the releases that lock the Plexus version's tags (§ 1.6 PLX); immutable releases of a repo's own versions are a deferred decision (§ 6.11 PLX).

Releasing and promoting are separate acts.
A release tags the head of `main`, which an environment's branch may not have reached yet, and deploys nothing.
The version reaches an environment when the environment's branch is promoted to the tagged commit or a later one (§ 3), and an environment promoted to that commit before the release shows the previous version until its pipeline runs again.
Where the branch already stands at the tagged commit, a promotion has nothing to move, and the pipeline started by hand on `env/<name>` deploys the version (§ 2).
To release and ship, a person runs `plx release`, then promotes each environment, a source before the environments that promote from it, and starts the pipeline by hand on each branch that already stands at the tag.

**The version in the image.**
The pipeline bakes into every app's image the three variables `PLX-App/ImageVariables` names, the build commit and the build hash when the image is first made from a build output, and the version each time it makes the image for a version.
None of the three is an input of the Turbo build, so none causes a rebuild: a new version or a new commit changes no build hash.
An image is looked up by the hash of its build and its version (§ 4): where the build hash has an image under another version, the new image is made from it by adding the version, without building its content again, and it keeps the build commit and the build hash it was first made with.
The pipeline's checkout on `env/<name>` fetches the tags and the whole history, so that the version it computes is the commit's, and the image step refuses a shallow clone, which cannot tell it, instead of answering `0.0.0`.
No step of the pipeline treats one environment differently from another for versions: the version is the commit's, wherever it runs.
A deploy that first sees a new tag therefore gives every app a new image, and restarts every service that runs one (§ 6).
The deploy delivers no version and no commit to a container (§ 6), so what an app knows of them is its image's ([§ 10 PLX-App](../contracts/app.md)).


## Maintaining

The delivery verbs are commands of `plx` and `plx-ci` ([PLX-CLI](cli.md)), and the workflows that mount them carry no logic of their own.
Both ship from `plexus-ms/tooling` at the Plexus version: the tools on npm, and every repo's workflows in its templates.
A tenant repo pins both tools in its `mise.toml`, a job `deploy` installs them at the same version, and the pins move when the repo takes a Plexus version ([§ 3 PLX-Updates](updates.md)), so the verbs a workflow asks for are the ones the pinned tools have.
Each verb's source file and each workflow states in its header what it does step by step.
The verbs are tested in `tooling`, the stack playbook against a real Docker daemon, and `tooling`'s `e2e` creates each template as a newborn with `plx new` and runs the newborn's own verbs ([PLX-Updates](updates.md)).
A workflow is forge-specific and disposable, while a verb is portable and permanent, which is why logic never lives in the YAML.
A runner host is the playbook of `plexus.ci` with its roles `actions_runners` and `turbo_cache`, and the Terraform modules beside them, `ci_runner_host_user_data` and `hcloud_ci_runner_host`; Hetzner Cloud is the one provider a runner-host module is written for.
The upstream repos that are no template's consumer (`tooling` and `compendium`) write their workflow `test` by hand, in full, as a template would: one job of the checkout, mise and the verbs, `test` on a push and `test`, then `e2e`, on a pull request in `tooling`, and `test` on a push in the compendium.

§§ 4 to 6 and § 9 carry no requirements: what they describe is done by the tooling and the templates, and the requirements the deploy and the image serve are PLX-Stack's and PLX-App's.
Preview environments per pull request are deliberately absent, a deferred decision with its trigger in § 6.8 PLX.
