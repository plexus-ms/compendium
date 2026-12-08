---
title: PLX-Repo – the repo contract
short_title: PLX-Repo
description: What Plexus asks of every repo — a marker, mise and hk as the one executable answer to "how do I run you", and the standard verbs.
code: PLX-Repo
maturity: standard
binds: repo
depends: []
order: 1
---

The repo contract sits at the seam between a repo and everything that operates on it: a developer at a fresh checkout, a git hook, a CI job, `plx doctor`.
It asks three things of a repo, and nothing about what the repo contains: that it carries a marker, that it answers the standard verbs through one front door, and that its checks run before code leaves the machine.
A JS/TS monorepo, a Python service, an Ansible operations repo and the compendium itself take the same contract with different incantations behind the same names.
The requirements bind the repo, the authors' side, except where a line names the operating side.

Every other module that binds a repo or an app depends on this one: [PLX-App](app.md) asks for its verbs, [PLX-Stack](stack.md) is where its stacks live, [PLX-Delivery](../approaches/delivery.md) calls them, [PLX-Updates](../approaches/updates.md) bumps the pins that live where this contract says facts live.


## § 1 The marker

> - `PLX-Repo/Marker`: Every repo MUST carry a `PLEXUS.md` marker at its root whose YAML frontmatter parses.

`plx doctor` checks `PLX-Repo/Marker`.

The marker's format is that of § 1.4 PLX; a repo's marker carries no `profile`, which is a stack's.
A repo is bound by this contract by being a repo; the marker does not list the contracts, only the templates the repo is generated from, and the root marker names the Plexus version the repo is on (§ 1.5 PLX).


## § 2 mise and hk

> - `PLX-Repo/Toolchain`: Every repo MUST bootstrap its toolchain's entry-point tools in `mise.toml`.
> - `PLX-Repo/CanonicalHome`: A fact with an ecosystem-canonical home MUST live in that home and MUST NOT be restated elsewhere.
> - `PLX-Repo/Hooks`: Every repo MUST wire hk git hooks: a pre-commit hook that is fast and whose steps are the repo's choice, and a pre-push hook that runs `check` and `test`.
> - `PLX-Repo/HooksDelegate`: Git hooks SHOULD delegate to mise tasks.
> - `PLX-Repo/NoTaskGraph`: mise tasks MUST NOT encode cross-project ordering.
> - `PLX-Repo/NoCommandAlias`: A repo MUST NOT carry a mise task that merely runs a command of `plx` under a name of its own.

`plx doctor` checks of `PLX-Repo/Hooks` that `hk.pkl` wires a pre-commit hook and a pre-push hook, written literally in its `hooks` block, not what either runs.

Plexus mandates the language-neutral [mise-en-place](https://mise.jdx.dev/) for toolchain management and [hk](https://hk.jdx.dev/) for git-hook wiring, and these are the two tools this contract names.
Both are required rather than suggested defaults because the contract's whole point is one executable answer to "how do I run you".
The pipeline calls the verbs and nothing else, a second reader at any Plexus repo types the same six verbs, and a hook that bypasses mise would be a second encoding of the same check.

mise is the front door, not the landlord: it bootstraps the toolchain's entry point onto the PATH, exports env, wires hooks, and names the verbs, then hands off to the ecosystem's own machinery.
Every fact past the bootstrap lives where its ecosystem natively binds it; mise pins only the facts that have no such home.
The canonical home matters twice over: it is where a developer of that ecosystem already looks, and it is the API the machine ecosystem reads.
Update bots, IDEs, and the ecosystem's own tools all consume the canonical files and are blind to a custom scheme.
The shell is accordingly graph-blind: the task graph belongs to the ecosystem's graph-aware tool, to which the verbs delegate.
mise knows nothing of a workspace's dependency edges and every ecosystem already has a tool that does (cargo, go, gradle natively; JS/TS via the one [PLX-JS](../approaches/js.md) designates).
That delegation is one line in one task, which makes it the deliberate swap point: a repo that outgrows its orchestrator changes the line behind the verbs, and nothing above them.
hk configuration (`hk.pkl`) is likewise a plumbing layer over mise tasks, which is why hooks delegate.
The two hooks differ in what they owe.
A commit is made often, so pre-commit owes only speed, and what runs there is the repo's; a toolchain module says what its template runs there ([§ 1 PLX-JS](../approaches/js.md)).
A push is where code leaves the machine, so pre-push runs the gates the pipeline runs first, `check` and `test`.
Where the toolchain shares a cache with CI, a pull request whose push passed them costs CI cache hits for the same questions ([§ 8 PLX-Delivery](../approaches/delivery.md)).
Hooks self-install via the `mise.toml` `[hooks] postinstall` on the first `mise install`, with no per-repo or per-machine step; `HK=0 git …` bypasses a hook when needed.
The templates' `postinstall` installs the hooks only where hk is on the PATH.
A CI job whose mise installs only the tools the job names has no hk and needs no hooks, so the step stays silent there instead of failing.

A mise task holds what the repo knows and `plx` cannot: what depends on the repo's toolchain, or the binding of a shared verb to this repo's paths, as the compendium's `check` binds the requirements check to its own pages.
A command of `plx` holds what is identical in every repo, so a task that merely runs one would be a second name for the same thing, kept in every repo (`PLX-Repo/NoCommandAlias`).
Deploying, promoting and releasing are therefore commands of `plx`, `deploy`, `promote` and `release`, and no repo has a task for them ([PLX-CLI](../approaches/cli.md)); the six verbs of § 3 stay six, since each is the repo's own incantation behind a shared name.

The answer to *"how do I run you?"* is always a mise verb, asked at the repo root: `mise :verb` answers repo-wide, `mise :verb <name>` scopes the answer to the one app or package of that name.
The verbs live only at the root; a per-app `mise.toml` would be a second encoding of the same delegation.


## § 3 The standard verbs

> - `PLX-Repo/Verbs`: Every repo MUST answer `dev`, `build`, `check`, `test`, `e2e` and `publish` as root mise tasks, each taking an optional app or package name, a verb the repo has no use for existing all the same as an empty task that passes, and MUST NOT have a root task `verify`.
> - `PLX-Repo/VerbSemantics`: A verb that does anything MUST do what its name promises: `dev` takes a fresh checkout to a running development environment; `build` produces the production artifacts; `check` runs every static check, lint and compile included, and nothing that executes the code under test; `test` runs `check` first and then every test that lives beside the code, needs no built app and runs on any platform; `e2e` runs, after `build`, the suites that need the built app, and does not run `test`; `publish` puts what `build` produced in the checkout into its registries, and neither checks nor tests it; `test` and `e2e` each provide whatever environment their tests need, and neither skips a test because of the machine it runs on, a machine that cannot run a test failing it instead.
> - `PLX-Repo/FreshCheckout`: Every verb but `publish` MUST succeed from a fresh checkout, and `publish` from a checkout in which `build` has passed, given the credentials of the registries it writes to; installing dependencies and building what a verb needs first is the repo's own business, never the caller's.
> - `PLX-Repo/OperatorBoundary`: Whatever operates on a repo without having written it, the pipeline first, MUST reach it only through the standard verbs.

`plx doctor` checks of `PLX-Repo/Verbs` that `dev`, `build`, `check`, `test`, `e2e` and `publish` exist as root mise tasks and that no `verify` is left, not what they run, in which order, or whether they pass.

The verbs are the ecosystem-neutral layer every repo answers, and an ecosystem that has no use for a verb answers it with an empty task that passes, never with a missing verb.
No verb is required to do work: a repo without tests conforms, and so does one that publishes nothing.
`PLX-Repo/OperatorBoundary` binds the operating side, not the repo.
A toolchain module such as [PLX-JS](../approaches/js.md) specifies the incantations behind them for one ecosystem.
The pipeline ([§ 1 PLX-Delivery](../approaches/delivery.md)) invokes a repo only through these names, so the names are load-bearing and the incantations are not.
They are deliberately ecosystem-neutral: `check` and `test` subsume what a JS/TS repo answers with biome, tsc and its test runner and a Go repo answers with vet and `go test`.

`check`, `test`, `build`, `e2e` and `publish` are an order of gates, each worth running only once the one before it passed.
The order is kept by the mise tasks and by the pipeline, never by the ecosystem's task graph, which holds only what one task needs of another's output.
`test` runs `check` first (`PLX-Repo/VerbSemantics`), so that the one verb answers both of the gates a push asks, and a caller cannot run the tests of code that does not compile; no other verb runs another.
`e2e` runs its suites against what `build` produced, and run by hand it answers its own gate alone.
`test` holds every test that needs nothing but the code and the environment it provides, a database among them; it is one tier, with no split into unit and integration tests, and a package may keep finer scripts for its own use.
`e2e` holds what needs the app built and started, which is why it comes after `build`.
A test that skipped where its machine lacks something would pass there and fail elsewhere, and a cache would keep that pass as if the work had happened; a machine that cannot run a test therefore fails it.
`publish` puts what the repo ships into a registry, and what that means is the repo's own: an app repo pushes each app's image, a package repo publishes its packages, and a repo that publishes nothing has an empty `publish`.
Every verb answers repo-wide, or scoped to one app or package by its name: `build`, `check` and `test` with what the named unit depends on, and `e2e` with every suite that depends on it.
A verb that applies only to the whole repo accepts a name and ignores it, as `publish` does in a package repo, which publishes every package with a pending release, and in an app repo, which makes every app's image.
Deploying, promoting and releasing are no verbs of a repo (§ 2): `deploy` launches what `publish` put into the registry, `promote` moves an environment's branch, and `release` cuts a version of the repo ([§§ 6, 3 and 9 PLX-Delivery](../approaches/delivery.md)).
Migration is deliberately not a verb: at deploy time the repo is absent and the artifact is what is present.
Migrating is a capability of the image, declared in its stack's compose file (`PLX-Stack/Stateful/MigrateService`) and invoked by the deploy through docker.
Toolchain pinning follows § 2, so setup is `git clone && mise :dev` everywhere.


## Maintaining

The contract names no ecosystem, and the pressure to let one in is constant: every new incantation looks like it belongs here first.
The test is whether a repo in a different ecosystem could answer the line unchanged.
If not, it belongs in a toolchain module.

The marker's frontmatter is read by `plx` (§ 1.4 PLX).
A change to its format that breaks an existing marker is made only in a major Plexus version (§ 1.5 PLX).
A change that breaks no existing marker is made in a minor or a patch: a key added whose default keeps the previous behaviour, or a key removed while the behaviour stays the same.

Approaches on the authors' side: [PLX-JS](../approaches/js.md), [§§ 4 and 5 PLX-Delivery](../approaches/delivery.md), [PLX-Updates](../approaches/updates.md).
On the operating side: [PLX-Delivery](../approaches/delivery.md), the hooks, `plx doctor` (§ 13.4 PLX).
