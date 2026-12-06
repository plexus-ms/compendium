---
title: PLX-Secrets – secrets delivery
short_title: PLX-Secrets
description: Git holds op:// pointers and never values; the deployer resolves an environment's pointers from the tenant's vault where it runs and writes .env.secret on the host; where the deploy's credentials live, and what they reach.
code: PLX-Secrets
maturity: standard
binds: host
depends: [PLX-Platform]
consumes: [PLX-Stack]
order: 22
---

The stack contract says the deployer hands a stack an environment, through `.env` for values and `.env.secret` for secrets ([§ 3 PLX-Stack](../contracts/stack.md)).
This module is how the secret half gets there: one pointer syntax, resolved by the deployer where the deploy runs.


## § 1 Where secrets live

> - `PLX-Secrets/VaultOnly`: Secret values MUST live only in the tenant's vault, git holding only references to them.
> - `PLX-Secrets/OnePassword`: The vault SHOULD be 1Password.

Secrets are resolved by the deployer.
`.env.secret` on the host is owned by the deploy user, mode 0600, never world-readable, and no secret appears in a run's output.
There are two flows:

- **Platform secrets** (registry credentials): the operations repo's committed `secrets.env` is a dotenv file of `op://` pointers; it holds no values, so it is safe in git.
  The playbook wrapper (`ansible-playbookw`) runs `op run -- ansible-playbook <playbook>`, which resolves the pointers into env vars the playbook reads.
- **Runtime secrets:** each entry under `secrets` of an environment's file is the same kind of `op://` pointer ([§ 3 PLX-Stack](../contracts/stack.md)).
  The stack playbook resolves it where it runs, a CI job or a person's machine, and writes the value to `.env.secret` in the environment's directory on the host; the stack's compose file loads it via `env_file`.
  In CI it reads the vault with the job's credential for the vault `<tenant>-ci` (§ 3); a person's run uses the person's own session of the vault's CLI.
  A pointer whose value is empty in the vault is refused, so that a secret never reaches a container as nothing; a read that takes more than thirty seconds by default, which is mostly an unlock prompt nobody answers, fails the deploy.
  `.env.secret` ends empty when the environment's last secret goes; the last values stay in `.env.secret.prev`, mode 0600, on the host until `.env.secret` changes again.

`plx deploy` reads no secret: it hands the environment's file to the stack playbook, which resolves the pointers.
One pointer syntax serves both flows, and every pointer lies in git beside what it serves: the platform's in the operations repo, a stack's in its environment files.
The environment's file stays free of lookup expressions, and an app host never holds a credential to the vault.

The stack playbook writes every file of the environment's directory ([§ 6 PLX-Stack](../contracts/stack.md)); this module's file is `.env.secret`.
The environment's directory is where the two halves of the seam meet.
The stack's source repo brings the run shape and the environment, the deploy resolves the secrets, and compose joins them by reading the directory.


## § 2 Rotation

Rotation is complete only when the running process holds the new value.
Environment is injected at container *creation*, so rewriting `.env.secret` on its own rotates a file, not a credential.
The full loop is: change the vault item, then deploy the environment again, by re-running its last deploy job or by `plx deploy` from a checkout.
The stack playbook resolves the pointers anew and writes `.env.secret` where a value changed, and compose re-creates exactly the services whose environment differs.
Compose reads `.env` implicitly and the image is pinned in the file, so there is no env-file wiring to encode twice.

Some images read a credential only when they initialise their data (a database's superuser password).
Rotating such a value is a two-step act, the running service told first, the vault and a deploy second, and the stack's marker is where that procedure is written down.


## § 3 Vaults per reader

1Password grants access per vault, so the vaults are cut by who reads them, not by app.
`<tenant>-ci` is read by CI's jobs, with its service account or through a runner's Connect server, and holds CI's own credentials by service, one item per app repo for its build-time secrets, `repo_<repo>`, and the runtime secrets a deploy resolves.
The item `repo_<repo>` has no environment dimension, because an image is built once and promoted ([§ 4 PLX-Delivery](delivery.md)); which items exist, and which job reads each, is [§ 8 PLX-Delivery](delivery.md).
The runtime secrets have one item per stack with one section per environment (`op://<tenant>-ci/<stack>/<environment>/<field>`, as in `op://acme-ci/shop/production/database-password`), and one item per shared service or host thing.
A deploy job reads them with the credential it reads the rest of the vault with, and a person deploying by hand reads the same vault with the person's own session.
`<tenant>` is read by an operator, with the operator's own session, for the secrets of the operations repo's playbooks and its Terraform root (`secrets.env` and `ci/secrets.env`); no CI job and no deploy reads it.
`<tenant>-ci-host` is read by the tenant's runner hosts alone, when they are set up, and reaches no job.

A repo whose jobs read `<tenant>-ci` with its service account holds that token, and none where they read it through a Connect server alone.
A repo that deploys holds no secret beyond that: the private key its deploy reaches the hosts with is the item `deploy-ssh` of `<tenant>-ci`, which `plx-ci setup` reads, and the workflow hands the same token to the step that runs `plx deploy`, with which the stack playbook resolves the environment files' pointers; where the runner carries a Connect server, that server is used and the token is not.
In CI a deploy whose environment files list secrets and that has neither that token nor a Connect server is refused before any host is reached, and a deploy job without a credential, or whose vault lacks the item, fails before any host is reached.
Every other credential a job needs it loads from the vault by pointer, so rotating it is a change in the vault and nothing in the repo.
The one exception is the key of the tenant's GitHub App, which a repo that reads nothing else from the vault may hold on the forge instead, for the jobs that only push ([§ 8 PLX-Delivery](delivery.md)).
Hosts and other non-secret facts never go into a vault: an environment's host, hostname and values are in its file ([§ 3 PLX-Stack](../contracts/stack.md)), and sensitivity is the one property that forces a value out of git.
A vault's environment feature is a developer's convenience for a local `.env`, never a system of record.

This section is prose; it becomes requirements when a second tenant holds the two vaults.


## § 4 What the deploy's credentials reach

Two trade-offs are accepted in writing.

**One token reads the whole vault.**
The service account token a repo holds for CI reads all of `<tenant>-ci`, the deploy key among its items: the secrets of every stack and every environment, not only those of the repo's own stacks.
On the forge's runners the token is held by the step of `plx-ci setup` of each job that is handed it, and by the step of `plx deploy`, and by no other step: the job `repo` of an app repo, `deploy` and an environment's promotion where the repo answers `ci_service_account` yes, and `changeset` and `update`, which are handed it whatever the repo answers.
The step of `plx-ci setup` runs before the repo's code is built or tested, but in every job except `deploy` under the checkout's own mise configuration, its tool pins and its environment, so whoever can change that configuration on a branch can reach the token.
On a slot of a runner host that runs a Connect server, every step holds the server's token, which reads the same vault, so the repo's own code in a job `repo` can read the deploy key.

**Whoever can push a branch to a repo can read its token, and with it the deploy key.**
A workflow that runs on a pushed branch can be handed the repository's secrets, so whoever may push to a repo may read every secret the token reads, which includes the deploy key ([§ 3 PLX-Platform](platform.md) says what that key can do).

Deferred: a vault per product, read by the deploys of that product's repos alone, and GitHub environments restricted to one branch each, which would hand a deploy's credentials only to a run on that branch.
Revisited when a host is shared by stacks whose repos different people may write to, or when the methodology has settled.


## Maintaining

The stack playbook resolves the runtime secrets and writes `.env.secret` ([§ 3 PLX-Platform](platform.md)); the playbook wrapper resolves the platform secrets for the platform playbook.
1Password is a suggested default behind a thin adapter: `secrets.env` and the `secrets` of an environment's file are plain pointers any vault CLI could resolve.
Leaving it means replacing `op run` in the wrapper and the step of the stack playbook that resolves a pointer, not rewriting logic, and listing `PLX-Secrets/OnePassword` under `deviations` in the operations repo's marker.
A 1Password authorization timeout in automation most likely means an unlock prompt went unanswered; retry.
