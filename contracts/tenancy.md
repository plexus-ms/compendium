---
title: PLX-Tenancy – trust domains and tenants
short_title: PLX-Tenancy
description: How an organisation becomes a Plexus tenant — one trust domain sharing methodology and never substance, a slug threaded through every layer, one operations repo and N app repos, and written arrangements between tenants that share hardware.
code: PLX-Tenancy
maturity: standard
binds: organisation
depends: []
order: 0
---

A **tenant** is one trust domain in the federation: its own forge org, repos, hosts, secrets vault, backups.
Nominally a distinct legal person or organisation, but the boundary that matters is *access*, not legal personality; `plexus` itself is a tenant without being a distinct legal person.
This module is the contract at the seam between a tenant and the federation: what the upstream's primitives assume of a tenant, with what the tenant may assume of the upstream stated in § 1.6 PLX.
It binds the organisation, and an organisation is bound by it by being a tenant.
The requirements bind the tenant, and none of them has a check: they are facts of an organisation, which no repo can test; the upstream's side stays prose in the map, since it binds the maintainers and not a consumer.

What spans the tenants is separate trust domains sharing a *methodology*, not a *runtime*: federation under a common standard, not multi-tenancy.
Nothing federates at runtime.
Tenants never talk to each other, no shared identity, no inter-instance protocol; what travels is versioned methodology from one upstream, hub-and-spoke (§ 1.6 PLX).


## § 1 Trust domain

> - `PLX-Tenancy/SharedMethodology`: All tenants MUST share the methodology: the modules of this standard and the primitives they ship.
> - `PLX-Tenancy/NoSharedSubstance`: Tenants MUST NOT share substance: hosts and root access, forge org and repo access, secrets vaults, databases, backups, domains.

Methodology is knowledge and code-shaped-as-knowledge; no tenant owns it.
Substance stays partitioned because the tenant is the trust boundary.


## § 2 Slug and labels

> - `PLX-Tenancy/Slug`: Every tenant MUST have a short slug (e.g. `acme`, `initech`, `plexus`).
> - `PLX-Tenancy/SlugEverywhere`: The slug SHOULD appear consistently in the tenant's forge org name, VM hostnames, and vault name.

One greppable name threads through every layer.
Every deployed service carries it as the label `plexus.tenant=<slug>`, which the stack contract requires (`PLX-Stack/TenantLabel`).
The label makes the boundary visible exactly where it otherwise blurs: staring at a host wondering whose service this is.
The inventory groups are not on the list.
The shipped playbooks target fixed group names (`platform`, `ci`, `proxmox`, `pbs`, `haproxy`, `guests`; [§ 1 PLX-Platform](../approaches/platform.md)), and a host runs one tenant's services, so the slug on a group would repeat what the repo already says.
The repo is not named `platform`, since `platform` names the layer alone, and the infrastructure layer and the tenant's CI sit beside it in the same repo.


## § 3 Forge layout

> - `PLX-Tenancy/SeparateOrgs`: Each tenant's repos SHOULD sit in a forge org of the tenant's own.
> - `PLX-Tenancy/OperationsRepo`: A tenant MUST hold its ops side (inventory, host definitions, playbooks, deployment configs) in exactly one repo, the operations repo.
> - `PLX-Tenancy/NoAppSourceInOperations`: The operations repo MUST NOT hold the source of an app the tenant builds itself.
> - `PLX-Tenancy/RepoNames`: The operations repo SHOULD be named `operations` and the default web monorepo `web`.

Every tenant repo other than the operations repo is an app repo, and further app repos are named after their product.
The operations repo holds the stacks of the software the tenant runs without building it, in the layout every stack has ([§ 2 PLX-Stack](stack.md)), and the tools know it as the repo generated from the operations template.
Org membership governs code access; a person in tenant A's org is simply not in tenant B's.
Inside the org, the layout follows three cardinalities: one trust domain, N release cycles, one operations repo.
A **repo** is one release cycle and one toolchain contract ([PLX-Repo](../contracts/repo.md)) inside a tenant.
The ops side gets a repo of its own because everything about it is repo-level and unlike an app's:

- it has no release cycle ([§ 3 PLX-Delivery](../approaches/delivery.md));
- it is applied by playbook runs on its own occasions ([PLX-Platform](../approaches/platform.md));
- its dependency bumps are human-reviewed because they run as root ([PLX-Updates](../approaches/updates.md));
- it holds the root playbooks and the vault pointers, so its access list is naturally the shortest in the org.

Co-locating it in one arbitrary app repo would be an asymmetry every second reader has to be told about.

Within an app repo, the monorepo's benefits remain direct: apps and the packages they share version together, cross-cutting changes land as one atomic commit, and it is safe because a repo is one access boundary.
With several stacks in one repo, deploys are per stack and promotion is repo-wide; a product that persistently needs its own release cadence is the one reason to give it its own repo within the tenant's org.
Adding a stack to the tenant touches its source repo alone: the stack, its compose file and an environment file per environment land there together, each file naming the host it deploys to ([§ 3 PLX-Stack](stack.md)).
The host was prepared once for any stack by the operations repo's playbook ([PLX-Platform](../approaches/platform.md)), so binding a stack to a host is a line of the environment's file, reviewed with the stack's code.


## § 4 Arrangements between tenants

> - `PLX-Tenancy/HypervisorSeparation`: Tenants sharing physical hardware MUST be separated by hypervisor virtualization, never co-mingled inside one VM.
> - `PLX-Tenancy/PerTenantPlatform`: Platform concerns (ingress, secrets, backups, monitoring) SHOULD be kept per tenant as well.
> - `PLX-Tenancy/WrittenArrangement`: Distinct legal persons sharing platform root access or further platform concerns MUST write the arrangement down.

The written arrangement can be a one-page document defining the relationship, plus a data-processing agreement where applicable.
At small scale, pooling workloads on one physical host is the correct economics, and virtualization draws the boundary.
The common form is one tenant obtaining its infrastructure from another: the second tenant runs the hypervisor ([PLX-Infrastructure](../approaches/infrastructure.md)), and the first tenant's VM is one of its guests.
Be clear about what that buys and what it does not: virtualization solves performance and fault isolation, but it *centralizes* access rather than partitioning it.
The hypervisor side sees everything, a hypervisor has unrestricted control over every VM, so the host is a critical attack vector, and it does nothing for legal controllership; hence the written arrangement.
The guest's backups may ride along on the hypervisor's backup path, or its local mail go through the relay of the tenant that runs the hypervisor.
Then the guest tenant's operations repo lists `PLX-Tenancy/PerTenantPlatform` under `deviations` in its marker and gives the reason in the marker's body.
Sharing ingress, networking, or secrets across tenants beyond that is a red flag: if the economics seem to force it, file an issue against the standard rather than normalizing the exception.


## Maintaining

The module introduces no role for the providing side of an arrangement; "the tenant that runs the hypervisor" is said in those words.
A term like "operator" would name a relationship the standard has exactly one instance of, and the instance is covered by § 4 as written.
The ambition of customer-1001 economics is measured here: whenever onboarding a tenant seems to force two tenants to share substance, that is a bug to file against this module, not an exception to normalize.

Approaches on the tenant's side: [PLX-Platform](../approaches/platform.md), [PLX-Infrastructure](../approaches/infrastructure.md).
On the upstream's side: the templates, `ship`, and the guarantees of § 1.6 PLX.
