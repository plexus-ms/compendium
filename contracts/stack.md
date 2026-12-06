---
title: PLX-Stack – the stack contract
short_title: PLX-Stack
description: What a stack and the host the platform prepared owe each other — one compose file of zero or more apps and other services in a fixed place in its repo, a marker naming its profile, each environment a file beside it that reaches the stack through two files on the host, at most one HTTP port on loopback, healthchecks, the host prepared for any stack, a directory per environment on the host, and the deploy — and the two profiles, stateless and stateful.
code: PLX-Stack
maturity: standard
binds: repo
depends: [PLX-Repo, PLX-App]
order: 3
---

The stack contract is the seam between a stack and the host the platform prepared for it.
A **stack** is one compose file of zero or more apps and other services, and it is the unit of deployment: what is deployed, rolled back and given an environment is always a whole stack.
An **app** is a package that runs, with one Dockerfile and one image ([PLX-App](app.md)); a stack names its apps by their images and runs them beside whatever else it needs, a database, a worker, an image the tenant does not build.
Software the tenant does not build is a stack with zero apps: its compose file pins images someone else builds, and nothing else sets it apart.
An **environment** is one stack on one host with its full configuration, held in a file beside the stack's compose file and declared in its repo's root marker (§ 3); its name, such as `production` or `staging`, is one lowercase word without `-` (§ 1.2 PLX).

On one side are the stack's authors, who write its compose file, its marker and its environment files in its repo.
On the other side are the platform, which prepares a host for any stack and knows none, and the deployer, which brings a stack's environment onto its host: `plx deploy`, run by a CI job or by a person, which renders the stack's compose file and runs the stack playbook with the environment's file ([§ 6 PLX-Delivery](../approaches/delivery.md)).
The **stack playbook** is the Ansible playbook of the collection `plexus.platform` that deploys one environment of one stack: run from the deployer against the host the environment's file names, it writes the environment's directory, its route and the rendered compose file, and brings the stack up there ([§ 3 PLX-Platform](../approaches/platform.md)).
Each requirement says which side it binds; most bind the stack.

What the contract deliberately does **not** mention: databases, ORMs, frameworks, or anything interior.
The deploy only needs to know *"is there a migration step and how do I invoke it"*, answered by the compose file.
A stateful stack declares a one-shot `migrate` service and the deploy runs it through docker alone, so the host never needs an app's toolchain.
The backup job only needs *"which services hold state and of what type"*, answered by labels.

The repo answers [PLX-Repo](repo.md), and each app the stack names answers [PLX-App](app.md).


## § 1 The marker

> - `PLX-Stack/Marker`: Every stack MUST carry a `PLEXUS.md` marker in its directory, `stack/PLEXUS.md` or `stacks/<stack>/PLEXUS.md`, whose frontmatter sets `profile` to `stateless` or `stateful`.

`plx doctor` checks `PLX-Stack/Marker`.

The marker's format is the one every marker has (§ 1.4 PLX); a stack's alone carries `profile`.
The profile is the stack's own fact and no other file states it: the platform treats every stack identically through the same files, labels and deploy, and never needs to know it.
A stack that does not meet a requirement of this page lists the requirement's name under `deviations` in its marker and gives the reason in the marker's body.


## § 2 The layout and the compose file

> - `PLX-Stack/Compose`: Every stack MUST be one compose file, `stack/compose.yaml` in a repo that has one stack and `stacks/<stack>/compose.yaml` for each stack of a repo that has several, which declares every service the stack runs and serves all of the stack's environments.
> - `PLX-Stack/Layout`: A repo MUST NOT hold both `stack/` and `stacks/`, MUST NOT hold `stacks/` with exactly one directory, and MUST NOT keep a compose file of a stack at its root or inside an app.
> - `PLX-Stack/SourceRepo`: Every stack MUST have exactly one source repo, the repo that holds its directory.
> - `PLX-Stack/AppInStack`: Every app MUST have its image named in the compose file of at least one stack of its repo.
> - `PLX-Stack/ImageRef`: A stack's compose file MUST name the image of each of its apps as `<registry>/<owner>/<app>:${PLEXUS_TAG}`, the image `PLX-App/ImageName` names, and MUST pin every other image literally.
> - `PLX-Stack/TenantLabel`: Every service in the stack's compose file MUST carry the label `plexus.tenant=<slug>`.
> - `PLX-Stack/DevCompose`: The deployer MUST NOT read a stack's `compose.dev.yaml`.

`plx doctor` checks `PLX-Stack/Layout` and `PLX-Stack/AppInStack`; of `PLX-Stack/Compose` that every stack has its `compose.yaml`; of `PLX-Stack/ImageRef` that every image naming an app of the repo has that form, with or without an error message, and every other image holds no interpolation; and of `PLX-Stack/TenantLabel` that every service carries a `plexus.tenant` label with a value, not that the value is the tenant's slug.

A repo with one stack holds it in `stack/`, and the stack has the repo's name.
A repo with several holds each in `stacks/<stack>/`, and each has the name of its directory, one of which may be the repo's name.
A repo with no stack, such as a package repo, has neither directory.
The two layouts, for a repo `shop` of the tenant `acme` whose environments, in this example, are `production` and `staging`:

```
shop/                          shop/
├── apps/                      ├── apps/
│   └── shop/                  │   ├── shop/
│       ├── Dockerfile         │   └── admin/
│       └── PLEXUS.md          ├── packages/
├── packages/                  └── stacks/
└── stack/                         ├── shop/
    ├── PLEXUS.md                  │   ├── PLEXUS.md
    ├── compose.yaml               │   ├── compose.yaml
    ├── compose.dev.yaml           │   ├── production.yaml
    ├── production.yaml            │   └── staging.yaml
    └── staging.yaml               └── admin/
                                       ├── PLEXUS.md
                                       ├── compose.yaml
                                       └── production.yaml
```

A stack named in one directory of `stacks/` alone would be a second spelling of `stack/`, which is why a repo has `stacks/` only for two stacks or more.
Neither the repo's root nor an app holds a compose file of a stack: an app is a package and its image (§ 1.2 PLX), and the stack it runs in is a fact of the repo, not of the app.

A stack has one compose file for all of its environments, never one per environment.
Its environments differ by values, which reach it through its environment files (§ 3), never by run shape.
The compose file is the run shape: the migrate command, a worker service added in the same commit as the job queue, a new data service, the container port, the backup labels.
Every one of those facts changes with the code, so the file versions with the code.
It is also the only statement of what a stack needs: no manifest beside it lists its variables or its secrets.

The image name is what maps a service to its app: a service runs an app when its image is that app's, `<registry>/<owner>/<app>`, and no service name is special except `migrate` (§ 9.2).
Several services may run the same app's image, a web process and a worker among them.
An app belongs to one stack: an app whose image two stacks name is not what the layout is designed for.
One shared variable, `${PLEXUS_TAG}`, tags every app's image, and the deployer, `plx deploy`, replaces each by the image's digest when it renders the file (§ 6).
`${PLEXUS_TAG:?set by the deploy}` is the recommended spelling: standard compose interpolation, and anyone running the unrendered file gets that message instead of a silent empty tag.
An interpolation with an error message, `${PLEXUS_TAG:?…}`, is the same reference and satisfies `PLX-Stack/ImageRef`.
An image the tenant does not build is pinned in the file, by a tag or a digest, and moves only by a commit.

`compose.dev.yaml`, which a stack's directory may hold, is the services a developer needs locally, a database or a mail catcher, and is what a developer runs with Compose.
Nothing that deploys reads it, and the compose file is not what a developer runs: it names images by a tag only a deploy sets, and loads the files `.env` and `.env.secret` only a deploy writes.

A compose file of a stack with one app, a worker on the same image, a database and its migration:

```yaml
services:
  web:
    image: ghcr.io/acme/shop:${PLEXUS_TAG:?set by the deploy}
    env_file:
      - path: .env
      - path: .env.secret
        required: false
    ports:
      - "127.0.0.1:${PLEXUS_LOOPBACK_PORT:?set by the deploy}:3000"
    healthcheck:
      test: ["CMD", "node", "healthcheck.js"]
      start_period: 60s
      start_interval: 1s
    labels:
      plexus.tenant: acme
  worker:
    image: ghcr.io/acme/shop:${PLEXUS_TAG:?set by the deploy}
    command: ["node", "worker.js"]
    env_file:
      - path: .env
      - path: .env.secret
        required: false
    healthcheck:
      test: ["CMD", "node", "healthcheck-worker.js"]
    labels:
      plexus.tenant: acme
  migrate:
    image: ghcr.io/acme/shop:${PLEXUS_TAG:?set by the deploy}
    command: ["node", "migrate.js"]
    profiles: ["migrate"]
    env_file:
      - path: .env
      - path: .env.secret
        required: false
    labels:
      plexus.tenant: acme
  db:
    image: postgres:17.2
    volumes:
      - db:/var/lib/postgresql/data
    env_file:
      - path: .env
      - path: .env.secret
        required: false
    labels:
      plexus.tenant: acme
volumes:
  db:
```

The platform reads runtime truth from the host (`docker ps`, labels), never from a bookkeeping database, which is why the labels matter.
`PLX-Stack/TenantLabel` is the one home of the tenant label; the slug it carries is the tenant's ([PLX-Tenancy](tenancy.md)).

A tenant's platform is its own sovereign Vercel or Railway, with one difference in where an environment is kept.
Such a platform keeps each environment's values, domain and secrets in a store of its own; here an environment is a file beside the stack (§ 3), and the vault holds only the values of its secrets.
The run shape stays in the repo in both, as a Dockerfile or a `railway.toml` there and as the compose file here.
Software the tenant does not build fits without a second mechanism: its stack lives in the layout above, in whichever repo the tenant keeps it, the operations repo by default, its images are pinned in the file, and the same deploy is mounted on that repo.


## § 3 The environment

> - `PLX-Stack/EnvFiles`: The deployer MUST provide every value an environment gives its stack as an environment variable, through two files in the environment's directory on the host: `.env` for the values under `env`, `COMPOSE_PROJECT_NAME` and, where the environment has a `hostname`, `PLEXUS_LOOPBACK_PORT`, and `.env.secret` for the values the pointers under `secrets` resolve to.
> - `PLX-Stack/EnvFileLoad`: The stack's compose file MUST load both files via `env_file`, `.env.secret` marked optional.
> - `PLX-Stack/NoCommittedSecrets`: The stack's source repo MUST NOT hold the value of a secret, and MUST NOT track a `.env` or a `.env.secret`.
> - `PLX-Stack/ReservedPrefix`: The stack MUST NOT define keys of its own under the prefix `PLEXUS_`, which is reserved for the bindings the platform, the deployer and the pipeline provide.
> - `PLX-Stack/EnvironmentFile`: Every environment of a stack MUST be one file in the stack's directory, named after the environment, `<environment>.yaml`, with a name of lowercase letters alone, and the stack's directory MUST NOT hold a file `<name>.yml`; the file MUST set `host`, the SSH destination of the environment's host, an address with an optional `user@` before it and an optional `:port` after it, MUST set no keys but `host`, `hostname`, the public name the proxy serves, `env`, a map of names to strings, and `secrets`, a map of names to `op://` pointers, MUST NOT list a name under both `env` and `secrets`, and MUST NOT list `COMPOSE_PROJECT_NAME` or a name under the prefix `PLEXUS_` under either.
> - `PLX-Stack/EnvironmentParity`: The environment files of a stack MUST all list the same names under `env`, and the same names under `secrets`.
> - `PLX-Stack/EnvironmentCoverage`: Every variable the stack's compose file interpolates, but for the variables of the table below, MUST be listed under `env` of its environment files, and a secret MUST reach a container through `env_file` alone, never by interpolation.
> - `PLX-Stack/FileNamesDeclared`: Every environment file of a stack MUST name an environment its repo declares under `environments` in its root marker.
> - `PLX-Stack/DeclaredHasFile`: Every environment a repo declares under `environments` in its root marker MUST have a file in at least one of the repo's stacks.

`plx doctor` checks `PLX-Stack/EnvFileLoad` on the service that publishes the loopback port and on every service that runs the image of one of the stack's apps, and of `PLX-Stack/NoCommittedSecrets` that the repo tracks no `.env` and no `.env.secret`.
It checks `PLX-Stack/EnvironmentFile`, of `host` its form and not that the host answers, refusing a number or a boolean under `env` with the advice to quote it, and of its last clause that neither `env` nor `secrets` lists `COMPOSE_PROJECT_NAME` or any name under `PLEXUS_`; and it checks `PLX-Stack/EnvironmentParity`.
It checks of `PLX-Stack/EnvironmentCoverage` that every variable interpolated in a value of the compose file is listed under `env` of every environment file; it reads no key of the compose file, and not how a secret reaches a container.
A compose file that interpolates a name under `PLEXUS_` that the table below does not list fails `PLX-Stack/EnvironmentCoverage` and is refused by the deploy before a registry or a host is reached; an app reads what its image carries from its own environment, never by interpolation ([§ 10 PLX-App](app.md)).
`PLEXUS_TAG` stands only in the `image` of a service: interpolated anywhere else, it is reported and refused in the same way, since the deploy hands a container no commit.
It checks `PLX-Stack/FileNamesDeclared` and `PLX-Stack/DeclaredHasFile`, the files and the declaration, not the branches.

The seam is "the deployer hands the stack an environment", and the environment is a file beside the stack.
An environment's file lies in the stack's directory and is named after the environment, `stack/<environment>.yaml` or `stacks/<stack>/<environment>.yaml`, as `stack/production.yaml` for an environment its repo calls `production`, and it holds the whole of the environment's configuration: the host, the public name, the values, and pointers to the secrets in the tenant's vault ([PLX-Secrets](../approaches/secrets.md)).
`compose` names no environment, since `compose.yaml` is the stack's own file.

```yaml
host: 192.0.2.10
hostname: shop.example.com
env:
  PUBLIC_URL: https://shop.example.com
  LOG_LEVEL: info
secrets:
  DATABASE_PASSWORD: op://acme-ci/shop/production/database-password
```

`host` is an SSH destination, not a name from an inventory, so that a deploy reads only its own repo ([§ 6 PLX-Delivery](../approaches/delivery.md)).
It is an address, optionally with `user@` in front and `:port` behind, as in `deploy@192.0.2.10:2222`, and an IPv6 address is in brackets when a port follows.
Without a user the deploy connects as the deploy user the platform's playbook creates, and without a port on port 22.
`hostname` is optional: an environment without one gets no loopback port and no route, which suits a stack that serves nothing over HTTP (§ 4).
Values in git are deliberate: every fact of an environment but a secret's value is diffed, greppable, and versioned with the code it configures, and readable when the vault is not.
Sensitivity is the one property that forces a value out of git, and the vault holds only what git cannot, which the file points at.

The environments of a stack differ by values, never by names: each lists the same names under `env` and under `secrets`, so a value one environment lacks is a failed check, not a failed deploy.
The compose file is the only statement of what a stack needs (§ 2), and every variable it interpolates is listed under `env` of its environment files, but for the variables below, which the platform and the deployer provide.
Compose reads `.env` for interpolation and nothing else, so a secret reaches a container through `env_file` and is never interpolated, and the environment's directory on the host stays usable with a plain `docker compose`.
What a service reads beyond that is recorded in its code or its image's documentation, and no file in between declares or validates the variables: whether an app checks its environment at startup is its interior.
A process that cannot start never turns healthy, and the deploy restores the previous files as for any other bad release (§ 7).

A repo declares its environments in its root marker (§ 1.4 PLX), each with the branch it promotes from ([§ 3 PLX-Delivery](../approaches/delivery.md)), and a stack has an environment by its file.
The declaration and the files meet in the two checks above: a file names a declared environment, and a declared environment has a file in some stack, while a stack may leave out an environment that another stack has.
An environment added to a repo that has stacks is declared in the root marker, which `plx apply` brings into the workflows ([§ 3 PLX-Delivery](../approaches/delivery.md)), and its file is written by hand in each stack that is deployed there, since the templates write a stack's files at its birth alone ([§ 3 PLX-Updates](../approaches/updates.md)).
Deleting a stack's file takes the environment out of every later deploy of that stack; what becomes of it on its host is [§ 3 PLX-Platform](../approaches/platform.md).

The reserved vocabulary is small, and each name has one provider:

| Variable | Provided by | When | How it reaches compose |
|---|---|---|---|
| `COMPOSE_PROJECT_NAME` | stack playbook, `<stack>-<environment>` (§ 6) | deploy | `.env`, read implicitly |
| `PLEXUS_LOOPBACK_PORT` | stack playbook, allocated on the host where the environment has a `hostname` (§ 4) | first deploy of the environment, kept after | `.env`, read implicitly |
| `PLEXUS_TAG` | the deployer, the commit it deploys | deploy | resolved with each app's image name to the image's digest, which the rendered file pins in its place |

The one asymmetry is ownership: the port has a file with an owner on the host, the tag does not; it is the commit being deployed, known only at deploy time.
Pinning the digest in place of the tag makes the file on the host the complete run shape: a human and the deploy both run a bare `docker compose up -d`, and compose finds everything it needs in the directory.

The deploy hands a container no version and no commit: an app's version, the commit its image was built from and the hash of its build are three variables its image carries, which the pipeline provides under the same reserved prefix ([§ 10 PLX-App](app.md)), and which an environment file could otherwise override.


## § 4 One HTTP port

> - `PLX-Stack/SinglePort`: A stack whose environments have a `hostname`, and a stack with no environment file, MUST serve plain HTTP on exactly one container port of one service, and a stack whose environments have no `hostname` MUST NOT bind `PLEXUS_LOOPBACK_PORT`.
> - `PLX-Stack/LoopbackPort`: The stack's compose file MUST publish that port as `127.0.0.1:${PLEXUS_LOOPBACK_PORT:?<message>}:<container-port>`, MUST publish any port of another service on `127.0.0.1` only, MUST NOT run a service in the host's network, and MUST NOT fix a host port of its own.
> - `PLX-Stack/HostnamePort`: The environment files of a stack MUST all set `hostname` or all leave it out.

`plx doctor` checks of `PLX-Stack/SinglePort` that a stack whose environments have a `hostname` binds `PLEXUS_LOOPBACK_PORT` in exactly one port mapping, a stack whose environments have none binds it in none, and a stack without environment files binds it in exactly one, not that the service speaks plain HTTP.
It checks `PLX-Stack/LoopbackPort` and `PLX-Stack/HostnamePort`.

An environment has one hostname and one loopback port, published by whichever service the compose file binds to `PLEXUS_LOOPBACK_PORT`.
A stack that serves nothing over HTTP, a worker or software that only talks outward, binds no port, and its environments name no hostname.
The host side of the binding is not the stack's to choose: the loopback port is state of the host, not of the repo, allocated by the stack playbook when it first lays the environment out and kept for good in the environment's `.env` ([§ 3 PLX-Platform](../approaches/platform.md)).
TLS and the route from the hostname to the port are likewise the platform's: the proxy the platform runs serves them, from a route the stack playbook writes for the environment ([PLX-Ingress](../approaches/ingress.md)).
The hostname is named in the environment's file and the port allocated on the host, never in the compose file, so the stack stays deployable under any hostname and next to any neighbour.
The binding reaches compose through `.env` in the environment's directory, which compose reads implicitly; no service needs to read it.
The `:?` makes compose refuse the file when the variable is unset or empty: without it compose only warns and publishes on a random loopback port, where the service turns healthy and the proxy finds nothing.
`${PLEXUS_LOOPBACK_PORT:?set by the deploy}` is the recommended spelling.
A data service may publish a port for a tool on the host, on loopback and on a port compose picks, so that the proxy stays the only way in from outside.
A service in the host's network (`network_mode: host`) publishes nothing and is reached on whatever address it listens on, which is why none runs there.
An environment has its hostname to itself on its host ([§ 1 PLX-Ingress](../approaches/ingress.md)), so a stack is served from the root of its hostname and never under a path prefix.
It takes the public URL it needs for links from its environment, as a value under `env`.


## § 5 Healthcheck

> - `PLX-Stack/Healthcheck`: The service that publishes the loopback port, and every other service that runs the image of one of the stack's apps, `migrate` excepted, MUST declare a `healthcheck` in the compose file that is cheap, free of side effects, and healthy only when the service can do its work, which for the service that publishes the port is serving real requests.

`plx doctor` checks of `PLX-Stack/Healthcheck` that each of those services declares a `healthcheck` with a test of its own that is not disabled.

The deploy's rollback decision rides on the healthchecks: after `up` it waits for every service that declares one to report `healthy`, and restores the previous files when one does not (§ 7).
Declared in the compose file, a healthcheck is part of the run shape and versions with the code.
It names no path the platform has to know, and an image the tenant does not build is checked the same way, with whatever command its image allows.

The deploy's wait is bounded, sixty seconds for the whole of it ([§ 6 PLX-Delivery](../approaches/delivery.md)), so a healthcheck's timing matters as much as its command.
Docker probes every five seconds inside the start period unless told otherwise, and every `interval` after it, so a service ready a moment after a fresh start can be seen healthy only many seconds later, or not before the wait runs out.
A `start_period` with a short `start_interval` such as `1s` brings the first probes within a second of a fresh start, and `interval` stays as long as the steady state wants.
The start period does not extend the deploy's wait: a service that needs longer than the wait to turn healthy fails the deploy.
`start_interval` needs Docker Engine `25.0` and Docker Compose `2.20.2` or later on the host.

What a healthcheck should cover follows from its meaning.
It includes the hard dependencies the service cannot work without, such as the stack's own database with a short bounded timeout, and leaves out soft or third-party dependencies it survives degraded.
A down database fails the deploy, correctly, since the new code cannot serve, while a slow mail provider does not.
Plexus deliberately does not split liveness from readiness: that distinction pays for itself only where a reconciler restarts processes on liveness.
The standard has no reconciler; one healthcheck, one meaning.
Transient dependency blips are the waiting deploy's problem, and handled there.


## § 6 The host

> - `PLX-Stack/HostDirectory`: The deployer MUST lay out each environment of a stack in a directory of its own, `/opt/stacks/<stack>-<environment>/` on the host the environment's file names, and MUST run the environment there as the Compose project `<stack>-<environment>`.
> - `PLX-Stack/ComposeDelivery`: The deployer MUST render the stack's compose file from the invoking checkout of the stack's source repo at deploy time, with the image of every app pinned by digest, and hand it to the stack playbook, which writes it into the environment's directory, and the platform playbook MUST NOT copy it.
> - `PLX-Stack/PreparedHost`: The platform MUST prepare every host a stack is deployed to with the deploy user, the directory `/opt/stacks` owned by that user, a directory of route fragments that the proxy imports and the deploy user may write, and one sudo rule that lets the deploy user reload the proxy and grants nothing else.

The environment is part of the name for every environment, so that one rule names every directory.
Since an environment's name holds no `-`, a directory's name splits into stack and environment at its last `-`.
Container, network and volume names derive from the Compose project name, and naming the project after the directory keeps them the same wherever compose is invoked from.
Neither the directory nor the project name carries the tenant's slug, since two tenants never share a host ([§ 4 PLX-Tenancy](tenancy.md)).

The platform prepares a host for any stack and knows none: what it owes a stack is the same for every stack, and it reads no environment ([§ 3 PLX-Platform](../approaches/platform.md)).
Everything on the host that belongs to one environment the stack playbook writes, as the deploy user, from the environment's file and the rendered compose file.

The directory holds `compose.yaml`, which `plx deploy` renders from the stack's source repo; `.env`, written from the file's `env` with `COMPOSE_PROJECT_NAME` and, where the environment has a `hostname`, `PLEXUS_LOOPBACK_PORT`; `.env.secret`, resolved from the tenant's vault where the environment has secrets ([PLX-Secrets](../approaches/secrets.md)); and the previous copy of each.
The stack playbook writes all of them, so each file has one writer.
The stack's directory in the repo and the environment's directory on the host meet there: the repo brings the run shape and the environment, the deploy resolves the secrets and allocates the port, and compose joins them by reading the directory.
Nothing on a host keeps state about stacks outside the directories under `/opt/stacks` and the route fragments: the directories are the host's memory of its environments.

The deploy runs from a checkout of the stack's source repo, a CI job or a person's machine, so it has the file.
`plx deploy` renders it with each app's image resolved to its digest, which means the compose file on the host always names exactly the images being deployed, and an image that did not change yields a line that did not change.


## § 7 The deploy

> - `PLX-Stack/Deploy`: The deployer MUST run a stack's `migrate` service, where its compose file declares one, before it brings the stack up with a compose file that differs from the compose file in the environment's directory, or where the directory has none, MUST wait for every service that declares a healthcheck to report healthy, and on failure MUST restore every file of the environment's directory it replaced to its previous content, together, and bring the stack up again.

The deploy, where the compose file changed, pulls and migrates, and brings the stack up, and Compose decides per container what to re-create: a container whose image digest and environment did not change keeps running.
The deploy runs no `migrate` where the compose file did not change.
A failure before `up`, a pull or a migrate, leaves the running containers as they were.
A first deploy has nothing to restore: when a service does not turn healthy it takes down what it started, keeps the volumes, and fails loudly.
How the deploy does each step, which files it restores and what it leaves, and what it prints, is [§ 6 PLX-Delivery](../approaches/delivery.md); that it removes no environment is [§ 3 PLX-Platform](../approaches/platform.md).

Restoring re-launches the previous images against a schema `migrate` may have changed, which is sound only under the stateful profile's discipline (§ 9.2).


## § 8 The stateless profile

> - `PLX-Stack/Stateless/NoState`: A stateless stack's compose file MUST declare no `migrate` service and no `plexus.backup` label.

`plx doctor` checks `PLX-Stack/Stateless/NoState`.

The stateless profile is for stacks holding no state of their own: static and marketing sites, stateless APIs.
Such a stack has no data services and needs no seed.
The deploy checks the compose file for a `migrate` service, finds none, and moves on: uniform handling, with no knowledge of the profile.
A stateless stack degrades gracefully by construction: its host is fully reconstructable from git plus the image registry, with no data to restore.


## § 9 The stateful profile

The stateful profile is for stacks backed by one or more data services of their own, the common case.
Its requirements are those of §§ 9.1 to 9.3, in addition to §§ 1 to 7.

### § 9.1 Data services

> - `PLX-Stack/Stateful/BackupLabel`: Once the `plexus.platform` collection ships per-service backups, a stateful stack's data services MUST carry the label `plexus.backup=<type>`, a type being valid exactly when the collection ships a backup handler for it.
> - `PLX-Stack/Stateful/OwnDatabase`: A stateful stack SHOULD default to one database container of its own.

`PLX-Stack/Stateful/BackupLabel` is not in force while no handler exists: the backup job that reads the labels is still a note ([backups per service](../approaches/backup.md)).
Once the handlers ship, the job discovers what to dump by reading the labels, so a newly deployed stack is covered with zero bookkeeping.
Extending the backup vocabulary means adding one handler upstream, after which every stack using that data-service type is covered.
A database container of the stack's own gives full isolation and dies with the stack.

A data service keeps its data in a named Docker volume, not in a bind-mounted directory under the environment's directory.
The first start of a bind mount has Docker create the directory as root, and an image whose process runs unprivileged (Postgres as its own user, an object store as uid 10001) cannot write it.
Every first start on a host would need a `chown` by hand that the platform playbook would otherwise have to know per image.
A named volume is created with the ownership of the image's mount point, and needs no directory and no chown.
Backups do not care: whole-machine backups take the volumes with the guest ([§ 3 PLX-Infrastructure](../approaches/infrastructure.md)), and the per-service backup dumps through the container, never from the directory.
A stack that keeps a data service in a bind directory moves it to a named volume once per host, with the stack stopped.
The move is: create the volume, copy the directory into it with ownership preserved, and bring the stack up on the new file.

### § 9.2 Migration

> - `PLX-Stack/Stateful/MigrateService`: A stateful stack's compose file MUST declare a one-shot `migrate` service that runs the migration command on the image of one of the stack's apps, under `profiles: ["migrate"]` so that a plain `up` never starts it.
> - `PLX-Stack/Stateful/MigrateIdempotent`: Running `migrate` against a fully migrated schema MUST be a no-op.
> - `PLX-Stack/Stateful/MigrateResumable`: A `migrate` that fails partway MUST leave the schema in a state from which re-running `migrate` completes.
> - `PLX-Stack/Stateful/MigrateConcurrent`: Concurrent `migrate` invocations MUST NOT corrupt the schema.
> - `PLX-Stack/Stateful/ExpandContract`: Every migration MUST be backward-compatible with the release the environment currently runs.
> - `PLX-Stack/Stateful/BreakingMigration`: Whoever deploys a migration that cannot be backward-compatible MUST deploy it as a deliberate act, with a fresh backup taken first.

`plx doctor` checks of `PLX-Stack/Stateful/MigrateService` that a `migrate` service under `profiles: ["migrate"]` runs the image of one of the stack's apps.

`migrate` is the one step the deploy invokes against an environment's data, hence the precision.
A stack has at most one, since it is named by its service name.
It runs as a container from the very image being deployed (`docker compose run --rm migrate`, § 7).
The image carries its own migration tooling, a developer runs the identical step with the identical command, and the host needs docker and nothing else.
Idempotence means already-applied steps are skipped, and resumability is easiest where each step is applied atomically, as far as the database supports it.
Concurrency is usually handled by a lock, which mainstream migration tools take out of the box, so that requirement is usually just *don't disable it*.

The deploy has no down-migration step, and its rollback re-launches the *previous* images against the *already-migrated* schema.
That is sound only if additive changes (new tables, nullable columns, backfills) ship first, and destructive ones (drops, renames, constraint tightening) only in a later release, once no deployed code depends on the old shape.
That is expand/contract, roll-forward only.
A migration that cannot honour that discipline is the exception `PLX-Stack/Stateful/BreakingMigration` names, and whoever deploys it knows that reverting means restoring, not re-upping the previous images.

An image the tenant does not build that migrates its own schema on startup and offers no separate migrate step does not fit § 9.2 as written.
A stack in that position lists `PLX-Stack/Stateful/MigrateService` under `deviations` in its marker until the profile settles how such an image fits.

### § 9.3 Seed

> - `PLX-Stack/Stateful/Seed`: A stateful stack MUST provide a `seed` entry point that loads development sample data, and the deploy verb MUST NOT run it.

`plx doctor` checks of `PLX-Stack/Stateful/Seed`, where the app whose image `migrate` runs is a JS app, that its `package.json` has a `seed` script.

The entry point belongs to the app whose image `migrate` runs.
The contract names no toolchain, so it names no file for the entry point; a JS app spells it as a `seed` script in its `package.json` ([PLX-JS](../approaches/js.md)).
The seed may assume a fresh database, right after `migrate`.
An environment's data arrives by restore or by real use, never by seed.


## Maintaining

The contract stays interior-blind; a requirement that names a database, a framework, or an ORM has wandered in from an approach and goes back there.
A profile holds what distinguishes its shape; anything true of every stack belongs in §§ 1 to 7.
The templates ship the arrangement that satisfies this page: a stack's directory with its marker, a compose file with the contract labels and healthchecks, and an environment file for each environment the repo declares.
When this page changes, the templates change in the same version.
The stateful profile is written against the one migration path the deploy has.
A change to how the stack playbook runs `migrate` ([§ 6 PLX-Delivery](../approaches/delivery.md)) is a change to § 9.2 here, in the same version.

Approaches on the platform's side: [PLX-Platform](../approaches/platform.md), [PLX-Ingress](../approaches/ingress.md), [PLX-Secrets](../approaches/secrets.md), [§ 6 PLX-Delivery](../approaches/delivery.md), [backups per service](../approaches/backup.md).
On the stack's side: [PLX-Delivery](../approaches/delivery.md) and the templates.
