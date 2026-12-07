---
title: "Database migrations"
sidebar_position: 10.5
description: How Datagrok updates its database when a new version starts, how to preview and follow the migrations, and what happens when one fails.
keywords:
  - database migration
  - schema migration
  - upgrade datagrok
  - migration failed
  - dry run
  - db_ups
  - GROK_MODE migrate
---

Every Datagrok version expects its own database structure. A migration is one step that brings
the database from the structure of an older version to the newer one: it adds a table, a column,
or an index, or it converts existing data. Migrations ship inside the Datagrok server image, and
the server applies the ones the database is missing. You don't run them by hand.

:::caution Back up before a migration

Migrations only go forward. Before you start a new Datagrok version, back up the database
together with the file storage and the server keys: a backup is the only way back to the
previous version. See [Back up and restore](complete-setup/backup.md), or, with Docker Compose,
[`datagrok-install-local backup`](docker-compose/docker-compose.mdx#back-up-and-restore).

:::

This page explains when migrations run, how to follow and preview them, and what happens when
one fails. To plan the upgrade itself, see [Upgrade and roll back](upgrade.md).

## How migrations work

| Kind | What it is | Order |
|------|------------|-------|
| SQL migration | A SQL script with a dated name, such as `20261126_0_event_parameter_values_user_idx.sql` | First, by name |
| Code migration | A step that needs the server's own logic, such as moving settings or re-encrypting credentials | After the SQL migrations |

The database keeps the history in the `db_ups` table: one row per migration, with its name, the
time, the result (`success`, `skipped`, `started`, or `error`), and the error text. A migration
that isn't recorded as done is pending.

* **The server migrates on every start**, in every [startup mode](configuration.md#datlas-startup-mode),
  before it serves anything. A start with nothing pending takes no extra time.
* **Only one server migrates at a time.** Other instances wait for it.
* **Migrations only go forward.** There are no scripts that take a database back to an older
  version. The way back is a [backup](complete-setup/backup.md), so take one before every upgrade.
* **Some migrations stop the other server instances first**, so plan a maintenance window rather
  than a rolling upgrade across versions.

## Follow a migration

The server prints every step to its log as a `[migration]` line. A migration on a large table can
run for many minutes. Don't restart the server meanwhile.

```text
[migration] Checking the database datagrok on db.example.com
[migration] Taking the migration lock (waits while another server instance migrates)
[migration] 2 SQL migration(s) to apply, all in one transaction
[migration] 1/2 20261120_0_event_types_idx.sql: start
[migration] 1/2 20261120_0_event_types_idx.sql: done in 12.4 s
[migration] 2/2 20261126_0_event_parameter_values_user_idx.sql: start
[migration] 2/2 20261126_0_event_parameter_values_user_idx.sql: done in 310.2 s
[migration] Committing 2 SQL migration(s)
[migration] SQL migrations: 2 applied in 322.9 s
[migration] 1 code migration(s) to run
[migration] 1/1 ServiceConnectionsMigration: start
[migration] 1/1 ServiceConnectionsMigration: done in 4.4 s
```

| Deployment     | Where the log is |
|----------------|------------------|
| Docker Compose | `datagrok-install-local logs -f` |
| Helm           | `kubectl -n <namespace> logs -l app.kubernetes.io/component=datagrok -f` |
| ArgoCD         | The log of the `datagrok-migrate` hook of the `datagrok-<env>` Application, or `kubectl -n datagrok-<env> logs job/datagrok-migrate -f` |

## Preview the migrations

A dry run shows what an upgrade does to the database before you run it. The new version's image
starts once in the `migrate-dry-run` mode, prints every pending migration, with the script of each
SQL migration and the error of an earlier failed attempt, and exits. Nothing is changed, and the
running server isn't affected.

```text
[migration] Dry run: nothing is applied to the database datagrok on db.example.com
[migration] 1 SQL migration(s) to apply, all in one transaction
[migration] 1/1 20261126_0_event_parameter_values_user_idx.sql
----- 20261126_0_event_parameter_values_user_idx.sql -----
create index if not exists event_parameter_values_user_idx on event_parameter_values (user_id);
----- end of 20261126_0_event_parameter_values_user_idx.sql -----
[migration] 1 code migration(s) to run
[migration] 1/1 ServiceConnectionsMigration: runs on every start, without a transaction
[migration] Dry run complete: nothing was applied
```

| Deployment     | How to run it |
|----------------|---------------|
| Docker Compose | `datagrok-install-local update --dry-run`, with `DATAGROK_VERSION` set to the new version. See [Update Datagrok](docker-compose/docker-compose.mdx#update-datagrok) |
| ArgoCD         | `migration.dryRun: true` in the environment file, together with the new version. The `datagrok-migrate` hook prints the migrations and holds the release until you set it back. See [Startup errors](k8s/deploy-argocd-crossplane.md#startup-errors) |
| Helm, anything else | Run the new image once with `GROK_MODE=migrate-dry-run` and the server's configuration, for example as a one-off pod made from the Datagrok Deployment's pod template, and read its log |

A code migration has no script. The dry run lists its name.

## Where migrations run

| Deployment     | Where | A failure rolls back |
|----------------|-------|----------------------|
| Docker Compose | In the server container, before the server starts. `datagrok-install-local update` offers a backup first and waits for the result | The whole upgrade, in one transaction |
| ArgoCD         | In a step of their own, before the Datagrok chart is synced: one pod with the new image runs in the `migrate` mode. The running version keeps serving, and no probe limits how long the step takes | The whole upgrade, in one transaction |
| Helm, anything else | In the server container, before the server starts | The failed migration, one transaction each |

The settings behind this table:

| Setting | Default | What it does |
|---------|---------|--------------|
| `migrationsInTransaction` in [`GROK_PARAMETERS`](configuration.md#datlas-configuration) | `false`. The Compose file and the ArgoCD migration step set `true` | Runs all pending SQL migrations of a start in one transaction, so a failed upgrade leaves the database as the previous version left it. With `false`, each SQL migration has its own transaction |
| `GROK_MODE=migrate` | | An additional [startup mode](configuration.md#datlas-startup-mode): applies the pending migrations and exits without serving anything. Exits with 0 on success and with 3 when a migration failed. Use it to migrate in a step of your own before the new version starts |
| `GROK_MODE=migrate-dry-run` | | Prints the pending migrations and exits. Changes nothing |
| `GROK_MIGRATION_RETRY_DELAY` | `300` | Seconds a container waits before it exits after a failed migration, so that a restart policy doesn't repeat the migration right away |

Code migrations run one at a time. Most of them work through server services and can't run in
one transaction, so a failed code migration isn't always rolled back. The error line says whether
it was. A code migration that runs on every start, such as the one that sets up system
connections, doesn't stop the server when it fails: the log has the error, and the next start runs
it again.

## When a migration fails

A migration applies completely or not at all:

1. **A failed SQL migration is rolled back.** With `migrationsInTransaction`, so are the SQL
   migrations applied before it in the same start.
1. **The server prints the reason, and the script of the failed SQL migration:**

   ```text
   [migration] 2/2 20261126_0_event_parameter_values_user_idx.sql: FAILED after 310.2 s: ERROR 53100 could not extend file: No space left on device
   [migration] Rolled back 20261126_0_event_parameter_values_user_idx.sql and the 1 migration(s) applied before it in this run
   [migration] Text of the failed migration:
   ----- 20261126_0_event_parameter_values_user_idx.sql -----
   create index if not exists event_parameter_values_user_idx on event_parameter_values (user_id);
   ----- end of 20261126_0_event_parameter_values_user_idx.sql -----
   Datlas failed to start: Migration 20261126_0_event_parameter_values_user_idx.sql failed: ERROR 53100 could not extend file: No space left on device. It and the 1 migration(s) applied before it in this run were rolled back
   ```

1. **Datagrok doesn't start.** The server process exits with code 3. It never serves a
   half-migrated database.
1. **The error is kept** in the `error` column of the `db_ups` table.
1. **The container doesn't restart right away.** It waits `GROK_MIGRATION_RETRY_DELAY` seconds
   before it exits.
1. **The next start runs the migration again**, and so does every start after it, until the
   migration succeeds.

### Find the error

| Deployment     | Where to look |
|----------------|---------------|
| Docker Compose | `datagrok-install-local update` and `start` print the error and the failed script, and exit with code 3. `datagrok-install-local status` lists the failed migrations. See [Check the installation](docker-compose/docker-compose.mdx#check-the-installation) |
| Helm           | The Datagrok pod restarts with `CrashLoopBackOff`. `kubectl -n <namespace> logs -l app.kubernetes.io/component=datagrok --tail 200` shows the `[migration]` lines and the error. See [Startup errors](k8s/install-helm-chart.md#startup-errors) |
| ArgoCD         | The sync of the `datagrok-<env>` Application fails on the `datagrok-migrate` hook, and the hook's log has the error. The running version isn't affected. See [Startup errors](k8s/deploy-argocd-crossplane.md#startup-errors) |
| Any            | The migration history in the Datagrok database, below |

```sql
select name, date, result, error
from db_ups
where result in ('error', 'started')
order by date;
```

A row with `started` is a migration that was interrupted, for example by a restart. It runs again
on the next start, like a failed one. A row with `skipped` and an error that starts with
`Failed before retries were introduced` is a code migration that failed on an older version, which
didn't retry. It stays skipped.

### Recover

* **Fix the cause and start again.** The usual causes are a missing database privilege, a full
  disk, a lock held by another session, and data the migration doesn't expect. The server retries
  on its own.
* **Go back to the previous version.** When the failure was rolled back, the database is as the
  previous version left it, so deploy that version with its own configuration. When a code
  migration that runs without a transaction failed, or earlier migrations of the upgrade were
  already committed, restore the backup instead, as in [Roll back](upgrade.md#roll-back).
* **Send the error to Datagrok support**, with the output of the `db_ups` query and the
  `[migration]` lines of the server log.

Don't edit `db_ups` or apply a migration script by hand unless Datagrok support asks you to: the
server then no longer knows what the database contains.

## See also

* [Upgrade and roll back](upgrade.md)
* [Back up and restore](complete-setup/backup.md)
* [Server configuration](configuration.md)
* [Docker Compose](docker-compose/docker-compose.mdx)
* [Install Datagrok with Helm](k8s/install-helm-chart.md)
* [GitOps with ArgoCD and Crossplane](k8s/deploy-argocd-crossplane.md)
