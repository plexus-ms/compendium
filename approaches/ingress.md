---
title: PLX-Ingress – ingress
short_title: PLX-Ingress
description: The proxy on each host terminates TLS and routes each environment's hostname to its loopback port, through a route fragment the stack playbook writes per environment; the platform playbook runs the proxy and knows no route.
code: PLX-Ingress
maturity: standard
binds: host
depends: [PLX-Platform]
consumes: [PLX-Stack]
order: 21
---

A reverse proxy per VM terminates TLS and maps hostnames to the stacks' loopback ports.
This module is how the hostname an environment's file names reaches the proxy, and how the port the host allocated reaches both the proxy and the stack's compose interpolation ([§ 4 PLX-Stack](../contracts/stack.md)) without being stated twice.


## § 1 What the proxy reads

> - `PLX-Ingress/OneEnvironmentPerHostname`: A hostname MUST belong to the first environment that claims it on a host, and the deployer MUST refuse a second claim.

A route is a fragment of the proxy's configuration, one per environment that has a `hostname`, written by the stack playbook when it deploys the environment ([§ 3 PLX-Platform](platform.md)).
It joins the environment's hostname to its loopback port on the same host, and the stack playbook writes it into the host's directory of route fragments (`PLX-Stack/PreparedHost`) and reloads the proxy through the deploy user's one sudo rule, only when the fragment changed.
The hostname is stated once, in the environment's file ([§ 3 PLX-Stack](../contracts/stack.md)), and the port once, in the environment's `.env` on the host; the fragment is where the two meet, and the same `.env` is what compose interpolates.
Each fragment has one writer, the deploy of its environment, so no deploy touches the route of another.

The stack playbook refuses an environment whose hostname the route of another directory already serves, and it claims the hostname under the lock it takes for the port ([§ 3 PLX-Platform](platform.md)).
An environment has its hostname to itself, so no path prefix routes two stacks under one name, and a stack is served from the root of its hostname.
A fragment the proxy refuses fails its reload while the proxy goes on serving what it served, and the stack playbook puts the previous fragment back; a refused configuration that stays fails every later reload, and the platform playbook reports the host.
What becomes of the route when a deploy fails is [§ 6 PLX-Delivery](delivery.md), and when its environment's file is deleted [§ 3 PLX-Platform](platform.md).


## § 2 The proxy

The reverse proxy is Caddy.
The platform playbook installs it (the role `caddy`) and writes its root configuration (the role `ingress`), which imports every fragment of the fragment directory and defines the snippet `stack`, the one shape of a route; the stack playbook writes the fragments, each of which imports the snippet.
A host runs one tenant's stacks and nothing else ([§ 4 PLX-Tenancy](../contracts/tenancy.md)), so no fragment of another tenant needs keeping apart.
What sits in front of the VM is a host-level fact, set once in the root config.
A layer-4 ingress that routes by SNI may announce the real peer with the PROXY protocol, and a CDN's forwarded client address is believed only from that CDN's published ranges.
A stack thus sees the actual client, and nothing bypassing the proxy can forge it.

The proxy also refuses `/healthz` from outside, for every route, and the fence is the same everywhere: it is set in the snippet of the root configuration that every fragment the stack playbook writes imports, and an environment's file has no key for it and no per-stack exception.
A fragment configures the proxy whole, as the proxy's user, so the fence holds for the fragments of that one shape and for no other: whoever can write a fragment is as trusted as the deploy key ([§ 3 PLX-Platform](platform.md)).
It is defence in depth: many services answer their healthcheck on that conventional path, and such a route often probes a database, which is nothing to expose.
The deploy does not depend on the fence: the stack contract fixes no health path, and the deploy waits for the containers' health as Docker reports it ([§ 5 PLX-Stack](../contracts/stack.md)).


## Maintaining

The platform playbook's roles carry the proxy and its root configuration, and the stack playbook carries the fragment of an environment; both ship in `plexus.platform`.
The host-level facts (`ingress_proxy_protocol_from`, `ingress_trusted_proxies`) describe what sits in front of the host and are set per host, not per stack.
Caddy is a suggested default, not part of the module's mechanics: a tenant substituting another proxy replaces the roles `caddy` and `ingress` and the step of the stack role that writes a fragment, and says so in the body of its operations repo's marker.
