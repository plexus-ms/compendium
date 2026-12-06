---
title: PLX-App – the app contract
short_title: PLX-App
description: What Plexus asks of every app, a package that runs — a marker, one Dockerfile at apps/<app>/Dockerfile, one image named by its commit and carrying its version, its build commit and its build hash, logs on stdout, and a pipeline through the verbs.
code: PLX-App
maturity: standard
binds: app
depends: [PLX-Repo]
order: 2
---

The app contract is the seam between an app and what makes and runs its image: the pipeline that publishes the image, and the stack that names it.
An **app** is a package that runs: it lives under `apps/<app>/` in its repo, has exactly one Dockerfile at `apps/<app>/Dockerfile`, and builds exactly one image.
"App" always means software the tenant builds; software it runs without building has no app, only a stack that pins its images ([PLX-Stack](stack.md)).
An app belongs to the stack whose compose file names its image (`PLX-Stack/AppInStack`), and everything about how it runs, the compose file, its environment, its port, its healthcheck and its profile, is that stack's.
Each requirement says which side it binds: most bind the app, the dev side.
Where the pipeline or the deployer owes the app something in return, the line names them.

What the contract deliberately does **not** mention: databases, ORMs, frameworks, or anything interior.
The repo answers [PLX-Repo](repo.md); the verbs the pipeline calls on an app are that contract's.


## § 1 The marker

> - `PLX-App/Marker`: Every app MUST carry a `PLEXUS.md` marker at its root, `apps/<app-name>/PLEXUS.md` in its repo, whose YAML frontmatter parses.

`plx doctor` checks `PLX-App/Marker`.

The marker's format is the one every marker has (§ 1.4 PLX): it lists the templates the app is generated from and holds their answers for the app.
The profile, `stateless` or `stateful`, is stated in the marker of the app's stack ([§ 1 PLX-Stack](stack.md)).
An app that does not meet a requirement of this page lists the requirement's name under `deviations` in its marker and gives the reason in the marker's body.


## § 2 The compose file

An app has no compose file of its own: it runs in the compose file of its stack, which names its image ([§ 2 PLX-Stack](stack.md)).


## § 3 The environment

An app is handed its environment by its stack, through the two files the platform writes for each environment of the stack ([§ 3 PLX-Stack](stack.md)).


## § 4 One HTTP port

The one HTTP port on loopback is the stack's, published by whichever of its services serves it ([§ 4 PLX-Stack](stack.md)).


## § 5 Healthcheck

Every service of a stack that runs an app's image declares a healthcheck in the stack's compose file ([§ 5 PLX-Stack](stack.md)).


## § 6 Logs

> - `PLX-App/Logs`: The app MUST write its logs to stdout and stderr and MUST NOT manage log files of its own.

Shipping and retention are the platform's job.


## § 7 Pipeline and image

> - `PLX-App/Pipeline`: The app's pipeline MUST pass `test`, `build` and the app's `e2e`, then publish the app's image, then deploy it, reaching the app only through its repo's standard verbs and the deploy verb.
> - `PLX-App/ImageName`: An app's pipeline MUST publish the app's image for a commit as `<registry>/<owner>/<app>:<commit>`, where `<registry>/<owner>`, written in lower case, is the forge's registry under the tenant's organisation unless the tenant names another, `<app>` the app's directory name, and `<commit>` the full hash of the commit it is published for.
> - `PLX-App/DeployedImage`: The deployer of an app's pipeline MUST deploy the app at a commit as the image `PLX-App/ImageName` names for that commit, and MUST NOT take the image's reference from another job.
> - `PLX-App/Dockerfile`: An app MUST provide an `apps/<app>/Dockerfile` that does not build the app: what the image holds of the app, it copies from its build context, the directory `apps/<app>/` as the app's `build` left it; whoever builds an image by hand MUST run `build` first, on the platform the image is published for.
> - `PLX-App/WorkspacePackage`: An app MUST be a workspace package, `apps/<app>/package.json` with a name and a `build` script, whose build output git ignores.

`plx doctor` checks of `PLX-App/Dockerfile` that every app has the file.

In practice the pipeline is the generated `on_push` workflow: one job runs the verbs in one checkout, `publish` last, and a second deploys the app's stack ([§ 2 PLX-Delivery](../approaches/delivery.md)).
`PLX-App/ImageName` binds the app's side and `PLX-App/DeployedImage` the deployer's: the image's name is the whole contract between the two jobs.
The deployer resolves that image to its digest and pins the digest in the stack's compose file it renders for the host ([§ 6 PLX-Stack](stack.md)); a deploy by hand names its commit itself ([§ 6 PLX-Delivery](../approaches/delivery.md)).
Beside the commit, `publish` keeps every image under the hash of the app's `build` and the version it carries, by which it finds an image that content already has ([§ 4 PLX-Delivery](../approaches/delivery.md)).
`<registry>/<owner>` is `ghcr.io/<owner>` on GitHub.
The Dockerfile is the app's one file about its image, in the app's directory beside its `package.json`.

The image is what `build` left, and the three variables of § 10: the app is built by the verb, and `publish` makes the image from the output after `e2e` has tested the build ([§ 4 PLX-Delivery](../approaches/delivery.md)).
Every app's image is made one way, whatever its toolchain, which is why every app is a workspace package: the image's key is Turbo's hash of the app's `build` task, and a directory with no `package.json` has no such task.
Git ignores the build output so that the output is no input of the hash the image is keyed by.
A Dockerfile that does not build keeps what *build* means in one place, the task graph, and leaves the image nothing to decide; installing what the image needs at run time, such as a system library, is allowed.
Its `build` leaves one directory that runs as it is, the server with everything the image runs in place, the files the one-shot services such as `migrate` need among them.
Because the build runs outside Docker, its output carries the native modules of the machine that built it, so an image is made only from an output built on the platform the image is published for.
By hand that is `build`, then `docker build` with the app's directory as its context, on a Linux x64 machine for the deploy hosts' amd64, or `publish`, which does both.
`publish` builds for the deploy hosts' platform (amd64); multi-arch publishing is a deferred decision (§ 6.7 PLX).


## § 8 The stateless profile

The profiles are a stack's: the stateless profile is [§ 8 PLX-Stack](stack.md).


## § 9 The stateful profile

The stateful profile, with its data services, its migration and its seed, is [§ 9 PLX-Stack](stack.md).

### § 9.1 Data services

A stateful stack's data services are [§ 9.1 PLX-Stack](stack.md).

### § 9.2 Migration

The `migrate` service, which runs on the image of one of the stack's apps, is [§ 9.2 PLX-Stack](stack.md).

### § 9.3 Seed

The `seed` entry point, which the app whose image `migrate` runs provides, is [§ 9.3 PLX-Stack](stack.md).


## § 10 Version

> - `PLX-App/ImageVariables`: The pipeline MUST bake into every image of an app, as environment variables, `PLEXUS_BUILD_COMMIT_HASH` and `PLEXUS_TURBO_BUILD_HASH`, the commit and the hash of the build whose output the image was first made from, and `PLEXUS_SEMANTIC_VERSION`, the version of the commit the image is published for.

An app may read the three variables, and nothing else tells it its version: no file of its repo holds the version, which is the repo's tags ([§ 9 PLX-Delivery](../approaches/delivery.md)), and the deploy hands a container no version and no commit.
What a container knows of them is what its image holds, in every environment alike.
None of the three is an input of the app's `build`, so a new version or a new commit rebuilds nothing: an image of the same build under a new version is the old one with the version added, and keeps the build commit and the build hash it was first made with.
`PLEXUS_BUILD_COMMIT_HASH` is therefore the commit whose content the image holds, which may be older than the commit the image is published for.


## Maintaining

The contract stays interior-blind; a requirement that names a database, a framework, or an ORM has wandered in from an approach and goes back there.
A requirement about how an app runs beside other services belongs to the stack contract, and this page keeps what concerns the app's source and its image.
The template `app-nextjs` ships the arrangement that satisfies this page for a Next.js app: the marker, the Dockerfile, and the scripts behind the verbs.
When this page changes, the template changes in the same version.

On the pipeline's side: [PLX-Delivery](../approaches/delivery.md), and [PLX-Stack](stack.md) for the stack that runs the image.
On the app's side: [PLX-JS](../approaches/js.md) and the template.
