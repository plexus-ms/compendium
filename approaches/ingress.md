---
title: PLX-Ingress – ingress
short_title: PLX-Ingress
description: One inventory record per stack and environment binds host, loopback port, and non-secret values; the platform playbook renders the proxy's routes and the environment's .env from it.
code: PLX-Ingress
maturity: standard
binds: host
depends: [PLX-Platform]
consumes: [PLX-Stack]
order: 21
---

A reverse proxy per VM terminates TLS and maps domains to the stacks' loopback ports.
This module is how a tenant tells the platform which stack answers under which name, and how that one fact reaches both the proxy and the stack's compose interpolation ([§ 4 PLX-Stack](../contracts/stack.md)) without being stated twice.


## § 1 What the proxy reads

> - `PLX-Ingress/PrefixInRecord`: A stack's path prefix, where it has one (`PLX-Stack/PathPrefix`), MUST be bound in its record (`apps[].path`).
> - `PLX-Ingress/OneStackPerPrefix`: A host MUST serve at most one stack per prefix and at most one at its root.

The proxy routes each environment's public host (`apps[].host`) to its loopback port (`apps[].loopback_port`) on the same VM, both read from the stack's record ([§ 3 PLX-Platform](platform.md)) and stated nowhere else.
The playbook fails on a duplicate loopback port per VM.
Because host→port→stack is one line in the operations repo's inventory, per-VM port uniqueness is checkable in a single file instead of being coordination state scattered across app repos.
The platform playbook renders the proxy's routes from that record, and the same record puts the port into the environment's `.env` (§ 3 PLX-Platform), which is how one fact reaches both the proxy and the stack's compose interpolation without being stated twice.

Stacks sharing a host are told apart by path prefix, and stripping it on the way in is what the stack contract promises the stack (`PLX-Stack/PathPrefix`).
The proxy config rendered from the record is where the promise is kept, and the public URL the stack needs for links reaches it through `apps[].env`.


## § 2 The proxy

The reverse proxy is Caddy, and the platform playbook writes the host's routes into one file imported by the proxy's root config, rendered from every record of the host.
A host runs one tenant's stacks and nothing else ([§ 4 PLX-Tenancy](../contracts/tenancy.md)), so there is no second writer to keep apart.
What sits in front of the VM is a host-level fact, set once in the root config.
A layer-4 ingress that routes by SNI may announce the real peer with the PROXY protocol, and a CDN's forwarded client address is believed only from that CDN's published ranges.
A stack thus sees the actual client, and nothing bypassing the proxy can forge it.

The proxy also refuses `/healthz` from outside, for every stack, and the fence is the same everywhere: the inventory has no record field for it and no per-stack exception.
It is defence in depth: many services answer their healthcheck on that conventional path, and such a route often probes a database, which is nothing to expose.
The deploy does not depend on the fence: the stack contract fixes no health path, and the deploy waits for the containers' health as Docker reports it ([§ 5 PLX-Stack](../contracts/stack.md)).


## Maintaining

Two roles of `plexus.platform` carry this module: `caddy` installs and enables the server, `ingress` renders the routes after it in the platform playbook (`--tags ingress` for the routes alone).
The host-level facts (`ingress_proxy_protocol_from`, `ingress_trusted_proxies`) describe what sits in front of the host and are set per host, not per stack.
Caddy is a suggested default, not part of the module's mechanics: a tenant substituting another proxy keeps the inventory record and rewrites the one role that renders routes from it, and says so in the body of its operations repo's marker.
