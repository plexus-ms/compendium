---
title: PLX-Environment – the environment record
short_title: PLX-Environment
description: The record of one stack in one environment, written by the platform's operator in the tenant's inventory, that tells the platform what to provide and the deployer where to deploy; the contract at the seam between the deployer and the platform.
code: PLX-Environment
maturity: candidate
binds: organisation
depends: [PLX-Tenancy]
order: 6
---

The environment record sits at the seam between the deployer and the platform.
On one side, the platform's operator writes the record into the tenant's platform inventory and the platform playbook renders the stack's environment from it ([§ 3 PLX-Platform](../approaches/platform.md)).
On the other side, a deploy, run by a repo's pipeline or by hand, reads the record to learn where a stack's environment lives ([§ 3 PLX-Delivery](../approaches/delivery.md)).
The stack itself never learns where it runs; what it is handed is the subject of [PLX-Stack](stack.md).
This is why the record is not PLX-Stack: the two contracts have different pairs of sides, and the deployer needs exactly what the stack never sees, the host, the user, and which environment a branch maps to.

The contract is written informatively for now: it has one deployer and one platform, and no requirement has had to be argued yet.
The maturity rule (§ 1.3 PLX) promotes it when a second tenant uses it.


## § 1 The record

A record describes one deployment: one stack in one environment.
It names the stack, the stack's source repo, the environment, the public host the deployment answers on, and the loopback port it publishes.
It carries the non-secret values the deployment is given, and the secrets as `op://` pointers into the tenant's vault, never as values ([PLX-Secrets](../approaches/secrets.md)).
It lives in the inventory file of the VM that runs the deployment, and that file names where a deploy reaches the VM, `plexus_deploy_target`, as `ssh://<deploy user>@<address>[:<port>]`.
The reader binds a record to the target of its own file and resolves no inheritance of Ansible's.
A record in a group's file whose target is in the host's file is a record without a target, and the deployer deploys nothing for it.
A deploy of a whole repo counts such a record of a stack it holds as a failure, instead of leaving the stack out ([§ 6 PLX-Delivery](../approaches/delivery.md)).

One stack has at most one record per environment, and as many records as it has environments.
The environment names are those the pipeline asks for, `production` and `staging`; a further name, such as a preview, is a further record.
The environment's directory on the host is `/opt/stacks/<stack>-<environment>/`, for every environment ([§ 6 PLX-Stack](stack.md)).

The principle behind the record is one index in git, each value where it can live.
Sensitivity is the one property that forces a value out of git.
Every other fact of an environment, host, port, domain, values, is better held in the record, diffed, greppable, propagated with a version, and readable when the vault is not.
The vault holds only what git cannot, and the record points at it.


## § 2 What each side owes

The platform's operator owes a record for every deployment the tenant runs, kept current, and a `plexus_deploy_target` on every file that holds records.
The platform playbook renders exactly what the record says, nothing more, and re-creates the containers whose environment changed.

The deployer owes to read the record and nothing else for its target.
`plx deploy --environment <name> --inventory <path>` reads the records of the tenant's operations repo from the inventory directory `--inventory` names, in every repo, the operations repo's own among them; [PLX-Tenancy](tenancy.md) fixes that repo as the one operations repo of the organisation.
A stack without a record there has no deployment there, and the deployer deploys nothing for it rather than inventing a target.
The deployer never writes to the record, never holds a copy of it, and never carries a target of its own once it reads the record.


## Maintaining

`plexus.platform.apps`, `plexus.platform.secrets` and `plexus.platform.ingress` provide the platform's side and `plx deploy` the deployer's; all ship from `plexus-ms/tooling` at the Plexus version.
The record's shape is the one § 3 PLX-Platform requires; this page owns the seam and names the sides, and a guarantee one side relies on from the other moves here when it is argued.
A vault's own environment store is no home for the record: it would be a second database of intent beside the inventory and fail the degradation test.
Promotion to standard, with the requirements of §§ 1 and 2 as blockquotes, waits for the second tenant, which is also the trigger of the deferral on branch and environment names in § 6.1 PLX.
