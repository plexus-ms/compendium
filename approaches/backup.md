---
title: PLX-Backup – backups per service
short_title: PLX-Backup
description: The backup of plexus.platform — a timer on each host dumps every data service that carries a plexus.backup label, reads the dump back, backs it up to a restic repository of the environment's own and keeps copies on the host; restoring by hand; and what it does not cover yet.
code: PLX-Backup
maturity: candidate
binds: host
depends: [PLX-Platform]
consumes: [PLX-Stack]
order: 23
---

A stack's data outlives a release, a container and, with a copy off the host, the host.
This module is the backup the platform takes of every data service a stack labels ([`PLX-Stack/Stateful/BackupLabel`](../contracts/stack.md)), without the stack or the operations repo listing it anywhere.
It is an approach at candidate maturity: one tenant runs it, which is one short of the bar for requirements.


## § 1 The backup

The `backup` role of `plexus.platform` is part of the platform playbook ([§ 1 PLX-Platform](platform.md)) and runs on the hosts whose inventory sets `backup_repository`.
It installs a script and a systemd timer that runs it three times a day.
The script finds its work on the host: every running container that carries the label `plexus.backup=<type>`.
A newly deployed stack is therefore backed up at the next run, and a stack that is gone is backed up no more, with no record to keep.
The platform playbook still knows no stack.

For each labelled service the script does four things, in this order:

- The handler of the service's type dumps it from inside its own container, so the client is the server's own version; the `postgres` handler runs `pg_dump` in custom format.
- The handler reads the dump back, and a dump that cannot be read ends the service's backup there.
- restic backs the dump up to a repository of the environment's own, `<backup_repository>/<stack>-<environment>`, which the first run creates, and forgets what the retention drops.
- A compressed copy stays on the host under `/var/backups/stacks/<stack>-<environment>/` for a week, whether or not the repository was reached.

A service that fails does not stop the others, and a run in which any failed fails its unit, which the host mails like any failed unit ([§ 2 PLX-Platform](platform.md)).
The dump is written uncompressed, so that restic finds the unchanged parts of the previous one again; restic compresses and encrypts what it stores.

A `plexus.backup` value is valid exactly when the script has a handler for it, and `postgres` is the one it has.
Extending the vocabulary is one dump function and one read-back function upstream, after which every stack with a data service of that type is covered.

Schedule, retention and the repository are the tenant's, set in the inventory of its operations repo; the role's defaults document each variable.
The repositories of a tenant share one password, generated once and kept in the vault alone: without it no backup can be read.
The password and the repository's credentials reach the playbook as pointers in the operations repo's `secrets.env` ([PLX-Secrets](secrets.md)).

An environment keeps its history when it moves to another host, since the repository is named after the environment and not the machine.
An environment that is renamed starts a new history: the repository and the local copies under its old name stay as they are, nothing prunes them any more, and removing them is a person's act.


## § 2 Whole machines beside it

A tenant whose infrastructure layer backs up whole VMs ([§ 3 PLX-Infrastructure](infrastructure.md)) has two paths, and they are complements.
A VM backup restores a host; a per-service dump restores one environment's data onto any host.

The per-service backup covers databases only.
A stack's volumes of files, uploads in an object store or a media directory, are in no dump, so a restored database can point at files that are not there.
Until the script backs up volumes, they rest on the whole-machine backup, and a stack whose files matter says so in its marker's body.
A stack whose state is not a separate data service, an SQLite file inside an app's volume, is outside the label vocabulary either way and records its own arrangement there too.


## § 3 Restoring

A restore is done by hand, as root on a host that has the role, and the header of the script holds the commands.
The settings in `/etc/plexus-backup.env` point restic at the tenant's repositories; a snapshot is listed, and its dump is piped into the handler's restore command in the container of an empty database.
Without the repository, the compressed copy on the host is piped the same way.
The job can be done from those artifacts with restic and the container engine alone.

A command that only inspects a repository takes restic's `--no-lock`.
A restore that is cut off leaves a lock behind, which the next backup run removes.

Untested backups are not backups.
A new backup path passes one restore into a scratch database, compared with the live one, before it is relied upon, and again after a material change to it.
A `restore` command of `plx` ([PLX-CLI](cli.md)) and a scheduled restore test that raises its own missed-job alert are not shipped; until they are, the drill is a person's.


## § 4 What it does not cover

- The copy off the host is one repository.
  A second one at another provider is the tenant's to add by hand.
- The credentials on a host can delete that host's repositories, so a compromised host can erase its own backups.
- A run that fails is mailed; a timer that never fires is noticed by nothing ([the scheduling note](scheduling.md)).
- Three dumps a day bound the loss to about eight hours.
  Point-in-time recovery would be WAL archiving and is not part of this module.
- A host that already runs a backup of its own for a labelled service gets a second path once it has the role.
  The two do not disturb each other, and which one stays is the tenant's to decide.


## Maintaining

The role is `backup` of `plexus.platform` in `plexus-ms/tooling`; its defaults document the variables and the header of its script, `plexus-backup`, the steps, the handlers and the commands of a restore.
A new handler is one `dump_<type>` and one `verify_<type>` in the script and the type's name in the list `plx doctor` checks labels against; a test holds the two together.
The script is tested against stand-ins for the container engine and restic, and the role's first run against a new kind of repository is followed by a restore.
The names a host holds are kept: the repository path, the local path, the unit and the files under `/etc`, since the role removes nothing and a rename would leave the old timer running beside the new one.
The module is promoted to standard when a second tenant runs it, and its requirements are then written from what both rely on.
