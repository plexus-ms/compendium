---
title: PLX-Platform – the operations platform
short_title: PLX-Platform
description: A tenant's hosts as code — the plexus.host baseline and the plexus.platform roles, mounted as one tagged playbook the collection ships and the tenant's operations repo imports, which prepares a host for stacks and knows none; the stack playbook that lays out an environment and deploys it; and what a deploy key can do on its host.
code: PLX-Platform
maturity: standard
binds: host
depends: [PLX-Tenancy]
consumes: [PLX-Host, PLX-Stack]
order: 20
---

A CI/CD system needs state (what exists), events (something changed), and procedures (make it so).
Plexus puts state in git and in tools it does not author, takes events from systems someone else operates, and runs only stateless procedures.
The platform layer is the part of that model that touches hosts: the `plexus.host` and `plexus.platform` Ansible collections as the shared logic core, playbook included.
Each tenant's operations repo is the mount, holding only the binding: one line importing the collection's playbook, the inventory, group vars, the committed `op://`-pointer env files.
A tenant's playbook file is to the collection's playbook what a workflow wrapper is to a verb: a mount, not logic.

The platform starts on top of a host that exists ([PLX-Host](../contracts/host.md)).
How it comes to exist is the infrastructure layer's business ([PLX-Infrastructure](infrastructure.md) for tenants on hardware of their own), and this module is the same either way.
The playbooks, the host baseline, and the prepared host with the lifecycle of an environment on it are this module.
Ingress ([PLX-Ingress](ingress.md)) and secrets delivery ([PLX-Secrets](secrets.md)) are the two substitutable pieces on top of it, each a module of its own, and the stances on [scheduled jobs](scheduling.md) and [host lifecycle](host-lifecycle.md) are notes.


## § 1 The playbook

> - `PLX-Platform/OwnPlays`: A tenant's own plays MUST follow the import of the collection's playbook in the same file, tagged the same way, and MUST NOT re-run or reorder the collection's.

The operations template mounts the platform layer as the playbook the `plexus.platform` collection ships (`plexus.platform.playbook`), imported into a playbook file of the repo's own and run against the inventory group `platform`.
The playbook is re-runnable in whole at any time against any host of the group, and every play carries its layer as a tag and every role its own name, so that a part of it is run with `--tags` and `--limit`.

One playbook per layer: `plexus.platform.playbook` for the app hosts, and beside it `plexus.infrastructure.playbook` ([PLX-Infrastructure](infrastructure.md)) for a tenant that has that layer.
These two target fixed inventory groups, so that the playbook can be shipped rather than templated.
The CI layer's, `plexus.ci.playbook`, targets no group and takes no inventory: a runner host runs it on itself ([§ 8 PLX-Delivery](delivery.md)).
The platform playbook runs on the group `platform`, in this order:

- the host baseline (§ 2, tagged `host`);
- the platform roles (tagged `platform`: `deploy_user`, `caddy`, `ingress` and `backup`), which prepare the host for stacks (§ 3), run the proxy ([PLX-Ingress](ingress.md)) and back up the stacks' labelled data services ([PLX-Backup](backup.md));
- the lock-down roles that have to run after everything that opens a port (`firewall`, `sshd`, tagged `host`).

`--tags platform` is the layer without the baseline, `--limit <host>` one host; `--list-tags` prints the rest.
The tags give the selectivity of separate playbooks with one order of roles, and the order lives upstream.

The platform playbook is deliberately not a deploy.
Deploying is the act of `plx deploy` and the stack playbook it runs, keyed by images and by the environment's file, while the platform playbook prepares a host for any stack and knows none.
It runs when a host is set up or the operations repo takes a version, never because a stack or one of its environments changed.

Beside the platform playbook, the collection `plexus.platform` ships the **stack playbook**, which lays out and deploys one environment of one stack (§ 3, [§ 6 PLX-Delivery](delivery.md)).
`plx deploy` renders the stack's compose file and hands it, with the environment's file, to the stack playbook, which it runs from wherever `plx deploy` runs, a CI job or a person's machine, against the one host the environment's file names; the stack playbook is never installed on a host.
It acts as the deploy user, with no privilege escalation but the one sudo rule that reloads the proxy (`PLX-Stack/PreparedHost`), and writes the environment's directory, the environment's route fragment and the lock under `/opt/stacks`, and nothing else.
It targets no inventory group and is not part of the platform playbook or any of its tags: it takes its one host from the `host` of the environment's file and no inventory, and takes no `--limit` or tags, which its header states.
A fresh host is reached as root once (`mise platform -- -u root --limit <host>`), which creates the admins; every later run connects as an admin, and the first of those closes root logins.
Ops changes are applied by `mise platform` in the tenant's operations repo, dry-run first with `-- --check --diff`.
No playbook of a layer is mounted on CI: those act as root on every host, so an operator applies them, and a runner host its own.
The stack playbook is no playbook of a layer: it acts as the deploy user on one host, which is why CI runs it, under the trade-off of § 3.
A dry run shows neither the registry login nor the stack playbook's pull, migrate and up.
The opt-in roles of the baseline (`hostname`, `netbird`, `alloy`) run where the inventory sets `<role>_enabled`, `mail` where `mail_smtp` is set, and `backup` where `backup_repository` is.
The shipped playbook therefore lists them unconditionally and the tenant decides per group or host.


## § 2 The host baseline

Every host the collections touch gets the same baseline from the `plexus.host` collection, whichever layer's playbook mounts it:

- packages and a local record of system activity (`base`);
- personal admin accounts with key-only SSH and passwordless sudo (`iam`);
- unattended security upgrades (`upgrades`);
- a default-drop firewall assembled from fragments the other roles hand it (`firewall`);
- sshd closed to root and passwords once an admin has logged in (`sshd`).

The opt-in roles add a hostname (`hostname`), an overlay network (`netbird`), local mail to a mailbox (`mail`), the container engine (`docker`) and an observability agent (`alloy`).
`hostname` names the host after `hostname_fqdn`, the FQDN the host reports unless the inventory sets it; where the role is off, a provider-named host keeps the name its image gave it.
`netbird` joins a host to the overlay with a setup key from the playbook's environment (`NETBIRD_SETUP_KEY`), needed only on the run that joins it.
An app host adds the deploy user and the container engine (`plexus.platform.deploy_user`, `plexus.host.docker`); the proxy is [PLX-Ingress](ingress.md)'s.
Every deploy that changes a stack's compose file pulls images and none removes one, so `docker` removes them daily: an image goes once no container has used it at two consecutive daily runs.
The image a deploy has just replaced therefore stays for a day at least, in the host's cache for the deploy's rollback ([§ 6 PLX-Delivery](delivery.md)) and for one by hand; volumes and the build cache are left alone.
On a CI runner host the role's removal is off, since the runners' housekeeping owns the images there.
A host that runs the tenant's own CI runners instead of stacks takes the baseline, the container engine, `plexus.ci.turbo_cache` and `plexus.ci.actions_runners`, through the CI playbook ([§ 8 PLX-Delivery](delivery.md)).
`plexus.host` has no playbook of its own: it is the layer every other layer stands on, and each layer's playbook lists its roles in the order that layer needs.
The roles are the one encoding of how a host is set up; nothing is done by hand before the first run, and a machine image carries only what has to exist before the first SSH login.

Runtime truth is the host, never a file: what runs is what `docker ps` says, and a `.env` on the host can be stale.


## § 3 The prepared host and the lifecycle of an environment

> - `PLX-Platform/UniqueStackName`: Stack names MUST be unique per tenant and environment, across all of its repos.

The platform playbook prepares a host for stacks and knows none (`PLX-Stack/PreparedHost`).
It makes the deploy user and the directory `/opt/stacks`, owned by that user; a directory of route fragments that the proxy's root configuration imports and the deploy user may write ([PLX-Ingress](ingress.md)); and one sudo rule that lets the deploy user reload the proxy and nothing else.
It also logs the deploy user in to the registry where the operations repo gives it credentials, since the stack playbook pulls as that user.
It reads no stack, no environment and no record of either, and it writes nothing under `/opt/stacks`.
The backup it installs finds the data services to back up by their label when it runs, so it needs no record either ([PLX-Backup](backup.md)).
A host whose inventory sets `plexus_apps`, or a `plexus_deploy_root` other than `/opt/stacks`, is told that neither is read, and the run goes on.
A proxy configuration that Caddy refuses fails the host at the end of the run, after the lock-down roles, so that a broken route never keeps a host from its firewall and sshd settings.

The stack playbook lays an environment out the first time it deploys it, and every later deploy writes the same files again.
It creates the environment's directory, `/opt/stacks/<stack>-<environment>/`, `/opt/stacks/shop-production` and `/opt/stacks/shop-staging` for the stack `shop`, and the compose project is named the same (`PLX-Stack/HostDirectory`).
It writes `.env` from the values under `env` of the environment's file, with the project name and, where the environment has a `hostname`, its loopback port; `.env.secret` from the pointers under `secrets` ([PLX-Secrets](secrets.md)); the environment's route ([PLX-Ingress](ingress.md)); and the compose file `plx deploy` rendered ([§ 6 PLX-Delivery](delivery.md)).
It keeps the previous copy of each file of the directory before it changes any, and a run in which nothing changed changes no file, reloads nothing and re-creates no container.
Because the stack's compose file lists `.env` under `env_file`, the project name and the port also appear inside the containers, harmless by construction since the prefix `PLEXUS_` is reserved.

The loopback port is state of the host, not of the repo.
The stack playbook allocates it when it first lays out an environment that has a `hostname`: the lowest port of the range 20000 to 20999, the default of the stack role, that no other directory under `/opt/stacks` holds in its `.env`, no other environment's route names, and nothing on the host listens on.
It keeps the port in the environment's `.env`, and an environment that has a port keeps it for good.
The port, the hostname's claim ([§ 1 PLX-Ingress](ingress.md)) and the route are written under one lock file, `/opt/stacks/.lock`, so that two first deploys started at once end with different ports; a run that finds the lock held waits for it for five minutes and then fails.
Nothing on the host keeps state about stacks outside the directories under `/opt/stacks` and the route fragments: no registry and no state file, the directories are the memory.

An environment whose file was deleted, or whose stack left its repo, keeps running on its host.
Removing it, its directory, its containers and its route, is a manual act: no tool does it, and no deploy removes an environment.

Stack names are unique per tenant and environment because the environment's directory and its compose project key on `<stack>-<environment>`.
Two repos with a stack of the same name, deploying the same environment to one host, would write into one directory, and nothing on the host could tell them apart.

**A deploy key is root on its host.**
Whoever hands a compose file to a rootful Docker daemon is root on that host, since a compose file can mount the host's filesystem and run a privileged container.
The key that reaches a host as the deploy user is therefore root there, whatever the deploy user's own rights, and so is whoever holds it ([§ 4 PLX-Secrets](secrets.md) for who that is).
The trade-off is accepted in writing.

Deferred: rootless Docker, under which a deploy key would reach only the containers of its own user.
Revisited when a host is shared by stacks whose repos different people may write to.


## Maintaining

The platform roles of `plexus.platform` carry the preparation of § 3, and the header of the `ingress` role's tasks names the fragment directory and the reload rule.
The stack playbook ships in the same collection and is the one implementation of the deploy's work on a host, the environment's files, its port and its route among it; its header states what it writes, in order, and what it expects from the platform.
Roles are nouns, the thing a host has (`sshd`, `docker`, `firewall`), never verb-object, since every role's verb is the same: make the host match the inventory.
Each role's variables carry the role's name as prefix (`iam_admins`, `guests_list`, `actions_runners_slots`), which is why role names are unique across the four collections.
`plexus_*` is kept for the facts several roles share (deploy user, deploy root).
A role that needs something from another role's territory asks that role: a role that opens a port hands a fragment to `plexus.host.firewall` instead of writing firewall files itself.
A role belongs to the layer whose playbook needs it, and a role two layers need is `plexus.host`'s.

`plexus-ms/tooling` carries the four collections under `ansible/<collection>/`, each with its `galaxy.yml` whose version mirrors the version tag exactly.
It has to, because SCM installs record that version, and a re-pointed tag alone would not reinstall; the collections are installed from the one repo at one tag, so there are no dependencies between them for galaxy to resolve.
Tenants pin all four by tag in `requirements.yml`, and the pull request that takes a version moves the pins, a PR a human reads before anything new runs as root ([PLX-Updates](updates.md)).
The `check-ops` task of `tooling` lints the roles, syntax-checks the shipped playbooks against a fixture inventory of the standard groups, and syntax-checks a playbook that lists every role.
It runs under a project-local collections path, so that a tenant's installed pin never shadows the checkout.
Ansible and the vault CLI want a terminal-free invocation in automation: stdin from `/dev/null`, output to a file.
The operations repo has mise build Ansible through uv, which needs `python` pinned beside `uv`, since mise's Python keeps the uv tools' environments inside its cached data directory.
Whoever picks that pin owes that the pinned Python satisfies Ansible's Python requirement, and follows a change to it by reinstalling the uv tools (`mise install -f <tool>`).
