---
title: The Plexus CLI
short_title: CLI
description: The plx family of command-line tools — the published plx with the tenant's and the operator's verbs, plx-ci with the CI verbs and plx-template, the template engine, and the unpublished plx-dev that cuts the Plexus version — why it replaced the shell scripts, where it lives, what it must not become, and how a repo takes it.
code: PLX-CLI
maturity: candidate
binds: repo
depends: [PLX-Repo]
order: 29
---

This module is the `plx` family of command-line tools:

- `plx`, published as `@plexus-ms/cli`, the base in every tenant repo, with the ops verbs a tenant's CI runs and the helpers an operator of many repos runs;
- `plx-ci`, published as `@plexus-ms/cli-ci`, the CI verbs on top of it;
- `plx-template`, published as `@plexus-ms/cli-template`, the template engine `plx` renders and merges with, a tool of its own that knows nothing of Plexus;
- `plx-dev`, which cuts the Plexus version and is never published.

`plx`, `plx-ci` and `plx-dev` are built on `@plexus-ms/lib`.
`@plexus-ms/lib` renders and merges templates through `plx-template`, which depends on no Plexus package.

A repo takes `plx` and `plx-ci` as one line each in its `mise.toml` tools table, written by the repo templates and moved with each version the repo takes, and its workflows call the pins, but for a job `deploy`, which installs both at the same version itself, with the collection `plexus.platform` at that version and Ansible, which it runs the stack playbook from; `plx-template` arrives as a dependency of `plx`, at the same version.
The page states the case for the tool and the rules that keep it a bag of verbs rather than a system; it is a candidate, so it states no requirements yet.


## § 1 What exists

`plx` carries these verbs, each documented in the header of its source in `tooling`:

- `overview`, the map of a folder of repos;
- `doctor`, the repo's checks (§ 13.4 PLX);
- `new`, which creates a repo, or an app or a stack inside a repo, from the templates it bundles and the answers it is given ([§ 3 PLX-Updates](updates.md));
- `apply`, which brings a repo's files in line with its markers after one was edited by hand ([§ 3 PLX-Updates](updates.md));
- `update`, by which a repo takes a version, and `update --recursive`, which runs it over many repos ([§ 3 PLX-Updates](updates.md));
- `requirements`, the standard's requirements check (§ 1.8 PLX);
- `changeset`, the changeset a dependency bump owes ([§ 5 PLX-Delivery](delivery.md));
- `umbrella up` and `umbrella down`, one pnpm workspace over several clones for developing a package in the app of another repo ([§ 5 PLX-Delivery](delivery.md));
- `deploy`, the ops verb ([§ 6 PLX-Delivery](delivery.md)), which deploys every stack of a checkout that has a file for an environment, to the host that file names, through the stack playbook, the environment following from the branch `env/<name>` in a job or from `--environment`; it reads no repo but the checkout;
- `promote <name>`, which fast-forwards the branch `env/<name>` of a declared environment to where its declared source is ([§ 3 PLX-Delivery](delivery.md));
- `release [major|minor|patch]`, which tags `main` with the repo's next version and creates its release on the forge ([§ 9 PLX-Delivery](delivery.md)).

A command of `plx` holds what is identical in every repo, and a repo's mise task what the repo knows and `plx` cannot; no task merely renames a command, so a repo runs `deploy`, `promote` and `release` as commands of `plx` ([§ 2 PLX-Repo](../contracts/repo.md)).

`new` tells a repo from an app by where the directory lies: inside a repo whose root holds a marker, it creates an app with the root marker's answers, and anywhere else a repo.
A repo is created from its repo template with `updates` beside it, as in `plx new <dir> repo-turbo updates` or `plx new <dir> repo-operations updates` ([PLX-Updates](updates.md)).
It renders, writes the files and the marker's frontmatter (§ 1.4 PLX), and runs the birth commands the templates declare, such as `git init` and `mise install`; it never asks a question, and a missing answer fails it with every missing question and its help.
`apply` renders each unit whose marker changed since `HEAD` twice, as `HEAD` has the marker and as the working tree has it, merges the difference into the working tree, and commits nothing.
Where a marker lists templates, `new` of an app and `apply` run only when the root marker names the running `plx`'s version: the templates it bundles are its own version's.

Beside the checks of the requirements, `doctor` checks the markers as configuration (§ 13.4 PLX), as findings of no requirement that no deviation silences.
The checks against the templates run only where the running `plx` is the version the root marker names, and are skipped with a line saying so otherwise; the headers of its source state each check and its scope.

The verbs are mounted on the forge by the workflows every repo template renders in full ([§ 2 PLX-Delivery](delivery.md)), which call `plx` and `plx-ci` at the version the repo is on, and are run by hand from a checkout otherwise.
The workflows carry no logic, only the mounts.

`plx-ci` carries what a CI job needs beside the repo's verbs and the ops verbs, at the Plexus version from the same repo: `setup`, the one step that prepares a job of each kind ([§ 2 PLX-Delivery](delivery.md)), and `image`, which the repo's `publish` runs at its root to make every app's image ([§ 4 PLX-Delivery](delivery.md)).
Each is one line of a workflow or a script and runnable by hand with the same keys in the environment.
It is a package of its own so that the CI of one tenant can change without moving every tenant's `plx`.

`PLX_DRY_RUN`, the `-n` of every verb, and `PLX_UPDATE_NOW`, the `--now` of `update`, are read by their value: `true` or `1` for yes, unset, empty, `false` or `0` for no, and any other value a usage error.
`update` takes the version from `PLX_UPDATE_TO` where no `--to` is given, and an empty one names none.

`plx-template` is the template engine, at the Plexus version from the same repo, and `plx` depends on it as a library.
It knows templates, answers, rendering and three-way merging.
It knows nothing of Plexus: not the marker, not a Plexus version, not git history, a forge or a pull request.
It keeps no state and asks no question.
The one command it runs is git's merge of a file; the birth commands a template declares it returns to its caller.
It has two verbs: `render` writes templates rendered with a set of answers into a directory, and `merge` three-way merges what changed between two renders into a directory that has local edits, leaving each conflict in its file between markers.
An update is two renders and a merge, which a human can run by hand ([§ 3 PLX-Updates](updates.md)); the headers of its source state the manifest a template carries and the rules of the merge.

`plx-dev` cuts a Plexus version (`ship`, § 1.5 PLX); it is the unpublished package `@plexus-ms/dev` in `tooling`, run from the maintainers' checkout of it (§ 3).

The verbs serve three roles: the upstream, which cuts a Plexus version (`plx-dev ship`); a tenant repo, which lives on one and releases versions of its own (`update`, `apply`, `deploy`, `promote`, `release`, `changeset`); and an operator of many repos, the maintainers or a tenant's own (`overview`, `doctor`, `new`, `update --recursive`, `umbrella`).
Two tests draw the line between the first and the other two: the upstream's verbs work with no knowledge of any consumer, and the tenant's and the operator's work with published artifacts and the tenant's own repos alone.
The upstream's verbs are therefore not in `plx`, and `@plexus-ms/lib` holds nothing that cuts a Plexus version, so that a tenant repo pins nothing it cannot run.
The compendium's requirements check stays in `plx`: the compendium runs it from its pin in `mise check` like any repo's check, and it knows no consumer.
The shell that remains is the platform template's playbook wrapper, which prefixes the vault's CLI, and the contract verbs both repo templates ship as mise tasks.

The verbs are TypeScript rather than shell because dense bash, with its quoting and its heredocs, is harder for a human to maintain than TypeScript of the same portability.
The tighter supply chain of § 2 comes with it.


## § 2 What justified a CLI

Three things a shell-script surface cannot do are answered by the same tool.

**One parser instead of four.**
The marker (§ 1.4 PLX), a module's frontmatter (§ 1.3 PLX), a stack's environment files ([§ 3 PLX-Stack](../contracts/stack.md)) and its `compose.yaml` ([PLX-Stack](../contracts/stack.md)) are formats that several verbs read.
Read by separate awk or sed, they form an unwritten contract: a quoted value, an indented list or a reordered key breaks one reader silently.
`@plexus-ms/lib` holds one reader of the marker, which reads its frontmatter as configuration, the module frontmatter and a stack's environment files, one line-based editor of frontmatter, one editor that sets and removes keys in a marker's frontmatter and leaves every other byte a human wrote as it was, and one detector of conflict markers.
The deploy parses the compose file for the images of the stack's apps, which it resolves to their digests, and `plx doctor` for the checks of the stack contract.
Everything else the deploy needs of it, it asks the running containers, which is reality rather than a parse.

**Rung one of the ladder for the verbs themselves.**
A published `@plexus-ms/cli` is immutable and provenance-attested ([§ 5 PLX-Delivery](delivery.md)), pinned in a repo's `mise.toml` at the Plexus version, and moved by the pull request in which the repo takes a version ([§ 1 PLX-Updates](updates.md)).
The version tag of `tooling` pins only what is no package, the collections, the Terraform modules and the sweep's workflow ([§ 8 PLX-Delivery](delivery.md)), and every version tag is locked by an immutable release (§ 1.6 PLX).
The playbook wrapper reaches a tenant by a template, the second rung of § 4.3 PLX.
For the verbs that is a tighter supply chain, not only better ergonomics.

**Verbs that travel.**
A toolbox script cannot travel to a tenant's repo; a subcommand of a pinned tool can.
`new` moves the marginal repo's and app's cost toward zero; the verb that would do the same for a tenant, `new tenant`, is not written.


## § 3 Where it lives and what runs it

TypeScript in `tooling`, as `@plexus-ms/cli` with `@plexus-ms/lib` and `@plexus-ms/cli-template`, published through trusted publishing at the Plexus version (§ 1.5 PLX).
The tool is arrangement, like the workflows and the collections it sits beside, and one number names the version and the tools a repo runs.
It is released with the Plexus version (§ 1.5 PLX).
`plx-dev` and the requirements check are the maintainers' and are public all the same: they are methodology, and they carry no tenant's substance.

The runtime is no objection.
mise installs npm tools directly, and every repo and every CI runner already goes through mise ([§ 2 PLX-Repo](../contracts/repo.md)).
An operations repo has no Node toolchain, only the runtime the two tools run on, which it pins in its tools table like any tool; the bot keeps both lines current.
A few hundred lines of TypeScript with a YAML dependency read at least as well as awk, and they take unit tests in the ordinary way.
Integration tests in `tooling` fake mise, docker, curl, `gh` and `npm`.

Taking a version moves the tool's pins and re-renders the workflows in one pull request per consumer, so the verbs a workflow asks for are the ones the pinned `plx` has.
A workflow that asks for a verb the pinned `plx` lacks fails as a usage error, loudly.

The tool that cuts the Plexus version is neither pinned nor published (§ 1.5 PLX).
The engine a repo is rendered with travels with the version: `plx` depends on `@plexus-ms/cli-template` at its own version, and the templates it carries are that version's (§ 1.5 PLX).
An update renders the side of the version it runs at with its own engine, and the side of any other version with that version's `plx-template` and templates, fetched from the npm registry into a scratch directory, so that a version's templates are only ever rendered by its own engine and the operator's `PATH` has no say in it.
The engine runs on the Node that runs `plx`, with git for the merge of a file, so a repo's templates need no tool of another runtime in the repo.


## § 4 What it must not become

The manifesto's objection to control planes applies to a tool of one's own.
Three rules keep a CLI a bag of verbs rather than a system:

- Every subcommand is stateless and hand-runnable, and `--dry-run` prints the exact commands it would run, and for `deploy` runs each stack's playbook with `--check --diff`, which reaches the host and changes nothing there.
  A stranded operator copies the printed commands; that is the degradation test, kept.
- The tool has no configuration file of its own.
  It reads the artifacts that already exist: markers, environment files, `compose.yaml`, module pages, and the templates it bundles.
- Nothing is installed on a host for a deploy; that stays true.
  The work on the host is the stack playbook's, run from the deployer over SSH ([§ 1 PLX-Platform](platform.md)), so what reaches a host is readable in the collection at the version the repo is on, not in a script shipped alongside.

Two dry runs have an effect: the dry run of `ship` previews the unreleased templates in scratch clones, and that of `deploy` renders the compose files into a temporary directory it names and runs each stack's playbook in check mode, which reaches the host; both are performed in every mode because nothing the operator owns changes.


## § 5 What it does not solve

The command tasks in the infrastructure roles stay Ansible ([PLX-Infrastructure](infrastructure.md)).
The hook and task stanzas repeated across the upstream repos stay manual sync, because the upstream repos are not consumers of any template.
A tenant's restore drill scripts and per-stack backup hooks are the prototypes of [backups per service](backup.md) and move upstream with that module, not with this one.


## § 6 Order of migration

Every script the tool was written to replace is gone; the verbs not written are those of § 2.


## Maintaining

`plexus-ms/tooling` ships the tools as `@plexus-ms/cli`, `@plexus-ms/cli-ci` and `@plexus-ms/cli-template`, with `@plexus-ms/lib` as the core of the first two, at the Plexus version, published with provenance from that version's release (§ 1.6 PLX).
The repo templates write the pins into every tenant repo, and taking a version moves them.
`plx-dev` is the workspace package `packages/dev` beside them, private and never published: `mise ship` builds it and runs it, and nothing outside the maintainers' checkout depends on it.
`@plexus-ms/cli-template` is published first, since `@plexus-ms/lib` and `@plexus-ms/cli` depend on it.
The template library behind the engine's adapter is pinned exact, and the update bot proposes its bump alone and never merges it unattended, because it decides the bytes every template renders to.
The tool is a primitive of [PLX-Delivery](delivery.md), [PLX-Updates](updates.md) and § 13.4 PLX.

The page becomes standard, with the rules of § 4 as its requirements, when two tenants' repos that are not the maintainers' pin it.
