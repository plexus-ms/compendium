---
title: PLX Contracts
description: Contracts are essential modules that glue two sides of a seam together. Like a shared interface, they define the expectations and guarantees of both sides.
order: 2
---

A contract is the module written at a seam, the place where two sides owned by different people or tools meet ([§ 1.3 PLX](../essentials/standard.md)).

| Seam and Contract | Below, providing | Above, consuming |
|---|---|---|
| Tenant to federation: [PLX-Tenancy](tenancy.md) | the tenant: [PLX-Platform](../approaches/platform.md), [PLX-Infrastructure](../approaches/infrastructure.md) | the Plexus upstream and all of its primitives |
| Repo to its operators: [PLX-Repo](repo.md) | the authors: [PLX-JS](../approaches/js.md), [§§ 4 and 5 PLX-Delivery](../approaches/delivery.md), [PLX-Updates](../approaches/updates.md) | [PLX-Delivery](../approaches/delivery.md), the hooks, `plx doctor` (§ 13.4 PLX) |
| Platform to app: [PLX-App](app.md) | [PLX-Platform](../approaches/platform.md), [PLX-Ingress](../approaches/ingress.md), [PLX-Secrets](../approaches/secrets.md), [§ 6 PLX-Delivery](../approaches/delivery.md), [backups per service](../approaches/backup.md) | [PLX-Delivery](../approaches/delivery.md), the app template |
| Platform to stack: [PLX-Stack](stack.md) | [PLX-Platform](../approaches/platform.md), [PLX-Ingress](../approaches/ingress.md), [PLX-Secrets](../approaches/secrets.md), [§ 6 PLX-Delivery](../approaches/delivery.md), [backups per service](../approaches/backup.md) | [PLX-Delivery](../approaches/delivery.md), the templates |
| Deployer to platform: [PLX-Environment](environment.md) | [PLX-Platform](../approaches/platform.md), the inventory record | [PLX-Delivery](../approaches/delivery.md), the deploy mount; [PLX-App](app.md) for the environment it is handed |
| Infrastructure to platform: [PLX-Host](host.md) | [PLX-Infrastructure](../approaches/infrastructure.md), a provider's cloud, or another tenant's hypervisor ([§ 4 PLX-Tenancy](tenancy.md)) | [PLX-Platform](../approaches/platform.md), [§ 6 PLX-Delivery](../approaches/delivery.md) |

