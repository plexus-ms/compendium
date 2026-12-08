---
title: PLX-JS – the JS/TS toolchain
short_title: PLX-JS
description: The one toolchain arrangement for JS/TS repos — pnpm workspace plus Turborepo behind the standard verbs, a task graph of data dependencies, packages that export their source in an app repo, node pinned in mise.toml and in the image's base, dev tools as devDependencies, Biome for format and lint, E2E suites as packages of their own, and PostgreSQL for tests from a pinned binary.
code: PLX-JS
maturity: standard
binds: repo
depends: [PLX-Repo]
order: 16
---

[PLX-Repo](../contracts/repo.md) names six verbs and says nothing about what runs behind them.
This module is the arrangement behind them for one ecosystem, JS/TS, the first toolchain the standard has specified.
A Python or Go repo takes the same repo contract with a toolchain module of its own, when one is written.


## § 1 The toolchain

> - `PLX-JS/TaskGraph`: The task graph MUST stay with Turborepo: leaf tasks are `package.json` scripts and the workspace edges are read from each `package.json`, never re-encoded in mise tasks or CI configuration.
> - `PLX-JS/NoLeafMise`: A leaf project MUST NOT carry a `mise.toml`.
> - `PLX-JS/DevTools`: JS-ecosystem dev tools (turbo, biome, …) MUST be devDependencies, never mise `[tools]` entries.
> - `PLX-JS/NoEngines`: A `package.json` MUST NOT carry `engines`.

A JS/TS repo takes this approach by being generated from the template `repo-turbo`, and the template does the arrangement.
An app repo is a pnpm workspace plus Turborepo, and each root verb delegates to one `turbo run` of the task of the same name, `check`, `test`, `build`, `e2e`, `publish` or `dev` (§ 2); a package repo's `publish` is `changeset publish` ([§ 5 PLX-Delivery](delivery.md)).
mise installs only node for the JS/TS toolchain, and the package manager arrives through node itself.
A `postinstall` hook enables corepack, which installs the pnpm version pinned in the root `package.json` `packageManager` field, the single pnpm pin (Turborepo requires the field anyway).
Node has two homes, one per place it runs.
The toolchain's node is a major in the `[tools]` of the root `mise.toml`, which mise installs for a developer and for CI alike and resolves to a release of that major.
The update bot proposes only a new major.
The image's node is the base image of the app's Dockerfile, a tag of the same major pinned by digest, so that the same inputs give the same image; the update bot moves tag and digest together.
A node major waits for approval on the update bot's dependency dashboard, and moves both homes in one pull request ([§ 2 PLX-Updates](updates.md)).
The root `mise.toml` also lets mise read node's idiomatic version files, though not as a version source, since the pin in `[tools]` decides.
That makes every `package.json` a file mise recognises, which is what lets `[monorepo].config_roots` match a directory under `packages/` or `apps/` that has no mise config of its own (`PLX-JS/NoLeafMise`).
Without it, `mise install --monorepo` fails in a repo whose roots are only packages.
The dev tools are on the PATH through mise's `_.path`.
The four requirements bind the people who add to that arrangement: a new package, a new tool, a new task.

Each fact sits in its canonical home ([§ 2 PLX-Repo](../contracts/repo.md)):

- the pnpm version where pnpm itself and every update bot reads it;
- dev tools where npm's ecosystem versions them;
- the task graph where turbo reads it;
- the toolchain's node among the tools mise installs;
- the image's node in the Dockerfile's `FROM`, where docker and the update bot read it.

The image's node cannot come from the toolchain's pin: with a digest the tag no longer chooses the image, so a version passed in as a build argument would choose nothing.
`pnpm-workspace.yaml` (`packages:` globs plus a `catalog:` pinning shared dev-tool versions) owns install and linking; turbo owns ordering and caching on top of it.
The division of labor is exact: pnpm knows the package graph but not tasks, mise knows tasks but not the graph, turbo knows both.
Formatting and linting is Biome, called directly and not through Turbo: repo-wide by `check`, beside `plx doctor`, and on staged files by the pre-commit hook, which then runs `check`; the pre-push hook runs `test`, which runs `check` first ([§ 2 PLX-Repo](../contracts/repo.md)).
Biome is pinned exactly, because a formatter's minor release can reformat the repo, for instance by formatting a file type it left alone before.
The update bot proposes the bump, and the lint in CI decides whether it merges.
`biome.json` names its schema by the installed package's path, so the schema follows the pin and carries no version of its own.
The stack contract names no toolchain, so where it asks a stateful stack for a `seed` entry point (`PLX-Stack/Stateful/Seed`), this toolchain spells it.
It is a `seed` script in the `package.json` of the app whose image the stack's `migrate` runs, run by a developer against a fresh database and never by the deploy.
An app from `app-nextjs` runs its tests with `node --test`, which runs no `.tsx` file and resolves no `@/` import; an app with such tests names its own runner in its `test` script.
The concrete arrangement, the `mise.toml`, `turbo.json`, root `package.json`, hook config, Dockerfile, is not restated here.
The template ships it ([PLX-Updates](updates.md)), and staying current with the template *is* the conformant arrangement.


## § 2 Tasks and their hashes

> - `PLX-JS/SourcePackages`: In an app repo, a workspace package that is not an app MUST NOT have a `build` script, and every entry point its `package.json` names in `exports`, `main` or `types` MUST be a source file of the package.

The requirement binds whoever adds a package to an app repo; only apps build there.
Each verb delegates to the Turbo task of its name, and `turbo.json` holds one rule for the edges between tasks: a task depends on another when it needs that task's output, or, for `check` and `test` in an app repo, when its verdict depends on source it does not hold itself.
In an app repo a package's source is what the apps compile, so `check` and `test` depend on no build, and the shared cache that holds them holds no build output ([§ 8 PLX-Delivery](delivery.md)).
Each depends instead on its own project's `transit`, a task that runs nothing, has no outputs, and depends on the `transit` of every workspace package the project imports; no project has a script of that name, which would run with its `check` and `test`.
The transit carries the source of what a project imports as a hash and nothing else: the hash of `check` and `test` moves with every package the project imports, directly or through another, and neither waits for a build or for another project's `check`.
That matters because a pass on one machine is replayed on every other through the shared cache, so the hash must move with everything the check read, or a stale pass would be replayed everywhere for as long as the project's own files stand still.
In a package repo a package's `dist/` is a build product and never a commit, so `check` and `test` there depend on `^build`, the builds of the workspace packages they import; that is what makes every verb answerable from a fresh checkout.
`build` depends on `^build` in both, which in an app repo finds no package to build.
`e2e` depends on the build of the app it tests, which a suite reaches as a workspace dependency (§ 3).
In an app repo `publish` depends on the `build` of the same project and on nothing else, is never cached, and runs the `publish` script of each project that has one, which an app from `app-nextjs` has none of: the apps' images are made after Turbo's run, outside it ([§ 4 PLX-Delivery](delivery.md)); a package repo's `publish` is no Turbo task (§ 1).
No task depends on another to keep an order of gates: `test` does not depend on `check`, and `e2e` not on `test`.
That order is the mise tasks' and the workflows' ([§ 3 PLX-Repo](../contracts/repo.md)), because a task's hash takes in the hashes of the tasks it depends on: `test` on `build` would put the app's platform into the hash of `test`, and a pass on one platform would no longer count on another.
A cache setting holds for a whole `turbo run`, so the tasks run Turbo through the rendered script `turbow`, which names the cache a verb may use, and `check` and `test` never share a run with `build`, `e2e` and `publish`, which read and write another cache ([§ 8 PLX-Delivery](delivery.md)).

A task's hash is what the caches key it by, so what enters it is chosen task by task.
Test files are not inputs of `build`: the root `turbo.json` takes them out of its `inputs` by their names and directories, so a change to a test alone rebuilds nothing and deploys nothing.
The patterns reach the builds of packages too, so a package whose build compiled its tests would restore a stale `dist/` on a hit; no build compiles a test.
An app's build does not type-check, since a type error in a test would fail a miss and pass a hit of the same hash; `check` is the one type gate.
An app's `build` carries the operating system and the architecture in its hash, from `PLX_PLATFORM`, which the root `mise.toml` sets and only the app's own `turbo.json` declares on `build`, so that a build made on one platform is never restored on another.
Package builds, `check` and `test` do not carry it, and a result of theirs counts on every platform.
A variable that changes what is tested is declared in a task's `env`, so it enters the hash; `passThroughEnv` holds only variables that do not, such as `CI`, which no test may read to change what it tests.
An app's own `turbo.json` extends the root's and restates what it changes; an `env` it writes starts with `$TURBO_EXTENDS$`, without which it would replace the root's list.
The build ID of an app from `app-nextjs` is the hash of its `build` task, which Turbo hands the task as `TURBO_HASH`, so a build run outside `mise build` fails rather than produce an output no hash names; the image's key is the same hash, which `plx-ci image` asks Turbo for and does not read from the output ([§ 4 PLX-Delivery](delivery.md)).


## § 3 E2E suites

An app's end-to-end suite is a workspace package of its own at `e2e/<app>`, generated from the template `e2e-playwright`, whose one question `app` names the app's package.
The suite's package, `<app>-e2e`, lists the app as a workspace dependency and has two scripts, `check` and `e2e`; `mise e2e <app>` reaches it by the app's name.
Its `check` type-checks the specs, `setup.ts`, `run.ts` and what they import of the app, and the root `check` runs it with every other; it needs no built app.
The suite's `tsconfig.json` extends the app's own `tsconfig.json` through the suite's workspace link to the app and sets only what is the suite's, so the check reads the app's code with the app's aliases, target and other compiler options, and the specs meet the app's own compiler settings.
The suite has no `turbo.json` of its own: its `check` follows the app's source through the root's rule of § 2, as every project's does, and builds no app, and its `e2e` keeps the root's dependency on the app's build.
Turbo builds the app first, through that dependency, and the suite's script itself fails when the output is missing rather than build it.
The suite's generated `setup.ts` finds the app's directory in `node_modules`, as Node finds a package, and starts the app as its image runs it, a copy of the build output as the standalone server, never `next start` or the development server, and before it what the app's run needs: for an app with a `migrate` or a `seed` script, a throwaway PostgreSQL (§ 4), whose address it hands to the app and the specs as `DATABASE_URL`; comments through the file say each step.
What else the app's run needs is said in `run.ts`, which is the repo's own like the specs and which `setup.ts` calls once the server's port is picked: environment for migrate, seed, the server, every further process and the specs; environment for the server alone; settings of the PostgreSQL server; and further processes started from the same output on ports of their own.
`DATABASE_URL`, `PORT`, `HOSTNAME`, `PLX_E2E_BASE_URL` and `NODE_ENV` are the setup's to give, and a `run.ts` that sets one fails the run, as does a further process that exits before the specs end.
A suite imports nothing from the app's directory by relative path: it seeds through the app's `seed` entry point or through a workspace package, so that what it reaches of the app is what the app exposes.
A change to a spec moves the suite's `e2e` hash and leaves the app's `build` hash alone.
A suite's `e2e` script installs its browser itself, `playwright install chromium` into Playwright's shared cache, before it runs the specs, so that every machine that runs `e2e` has the browser of the suite's Playwright.

An app from `app-nextjs` builds into one directory that runs as it is: Next's standalone output with the static files and `public/` copied into place, and whatever the app's one-shot services such as `migrate` need ([§ 7 PLX-App](../contracts/app.md)).
That directory is the `outputs` of the app's `build`, so a cache hit restores exactly it, and the image is a copy of it ([§ 4 PLX-Delivery](delivery.md)).
A server started in the directory writes caches into it, so a suite starts a copy, and `publish` makes the image, in the same job, from the directory as `build` left it.


## § 4 The database of tests

`test` and `e2e` get a database from a real PostgreSQL server started from a binary, on every machine and in CI alike; there is no container and no emulation such as PGlite, so that a pass is the same evidence everywhere.
A repo whose apps need one answers the question `postgres` of `repo-turbo` with an exact version.
The template then pins the binary in the root `mise.toml` through mise's conda backend and sets `PLX_POSTGRES_MAJOR` to its major, which `test` and `e2e` declare in their `env`, so the major is part of their hash and a change of the minor alone moves none.
A repo without the answer has no PostgreSQL.
A test starts and stops a throwaway cluster through `@plexus-ms/test-postgres` from `libraries`, never through code of its own: the package starts the binary first on the `PATH`, refuses a server of another major than asked, and runs the server as an unprivileged user on a machine where everything runs as root, since PostgreSQL refuses to run as root.
The package also creates a database as a copy of a template, so that a setup which migrates once can give each test file a fresh database of its own.
The cluster's socket lies in the temporary directory, and the operating system limits how long a socket's path may be, so `TMPDIR` is short wherever a test starts a database.


## Maintaining

The template `repo-turbo` in `tooling` is the arrangement authority for this module: the template's `mise.toml`, `turbo.json`, `biome.json`, root `package.json`, and `hk.pkl` are the one encoding of §§ 1, 2 and 4.
An app's own `turbo.json` of § 2 and its build output of § 3 are `app-nextjs`'s, a suite is `e2e-playwright`'s, and the code that starts the cluster of § 4 is `@plexus-ms/test-postgres` in `plexus-ms/libraries`.
A change to a section here is a change to its template in the same version.
The shared configs a generated repo extends (`@plexus-ms/config/biome`, `/tsconfig`) are a library, published from `plexus-ms/libraries` on a version line of its own (§ 1.5 PLX); the template carries only the one-line `extends`.
Its range lives in one place, the `plexus` catalog of `pnpm-workspace.yaml`, and every manifest says `catalog:plexus`.
The template states the range once and never rewrites it, the update bot is its one writer ([§ 2 PLX-Updates](updates.md)), and the manifests a tenant writes by hand follow without an edit.
