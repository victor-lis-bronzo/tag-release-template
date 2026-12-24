# Setup and operation

How to configure a repository created from this template, and how to run releases, backups and rollbacks. For an overview, see the [README](../README.md).

## Requirements

### In your repository

- `.nvmrc` at the root (used by `verify.yml`).
- `api/` and `web/`, each with its own `pnpm-lock.yaml`. Dependencies are installed with `--frozen-lockfile`.
- `api/prisma/schema/` as a folder (schema split into files), with the migrations in `api/prisma/schema/migrations/`.
- A working `pnpm run build` in `api/` and in `web/`.
- Vitest tests in `api/`.

### On the server

- `nvm`, with the version set in `NODE_VERSION`.
- PM2 running the processes named in `PM2_API_PROCESS` and `PM2_WEB_PROCESS`.
- `API_DEPLOY_PATH` and `WEB_DEPLOY_PATH` as valid git clones, and the `SCRIPTS_DIR` folder.
- The backup scripts, at the paths in `BACKUP_DB_SCRIPT_PATH` and `BACKUP_ENVS_SCRIPT_PATH`.
- The database backup script must write its dump to `BACKUP_DUMP_DIR` as `BACKUP_DUMP_PREFIX-*.sql.gz`. `migration-dryrun` uses the newest one.

## Secrets and variables

Set them in **Settings → Secrets and variables → Actions**, at the **repository** level. Do not put them in the `production` environment: only the `deploy` job uses that environment, so `backup`, `migration-dryrun` and `smoke` would not see them.

### Secrets

| Secret | Description |
|---|---|
| `SSH_PRIVATE_KEY` | Private key to reach the server over SSH |
| `SSH_KNOWN_HOSTS` | `known_hosts` entry of the server |
| `BACKUP_PASSWORD` | Password used by the `.env` backup script |
| `DB_ROOT_PASSWORD` | MySQL root password, used by the migration dry run |

### Variables

| Variable | Example | Use |
|---|---|---|
| `SSH_TARGET` | `deploy@203.0.113.10` | SSH user and host. Also enables the daily backup |
| `NODE_VERSION` | `20` | Node version for `nvm use` |
| `SCRIPTS_DIR` | `/home/scripts` | Folder of the backup scripts and of the last-release markers |
| `BACKUP_DB_SCRIPT_PATH` | `/home/scripts/project-database-backup.sh` | Database backup script on the server |
| `BACKUP_ENVS_SCRIPT_PATH` | `/home/scripts/project-envs-backup.sh` | `.env` backup script on the server |
| `BACKUP_DUMP_DIR` | `/home/backups` | Folder where the `.sql.gz` dumps are written |
| `BACKUP_DUMP_PREFIX` | `myproject` | Prefix of the dump file (`prefix-*.sql.gz`) |
| `MIGRATION_DRYRUN_DB` | `migration_dryrun` | Name of the disposable database |
| `API_DEPLOY_PATH` | `/home/app/htdocs/project/api` | API folder on the server |
| `WEB_DEPLOY_PATH` | `/home/app/htdocs/project/web` | Web folder on the server |
| `DEPLOY_GIT_REMOTE` | `git@github.com:org/project.git` | Git remote used on the server |
| `PM2_API_PROCESS` | `app` | PM2 process of the API |
| `PM2_WEB_PROCESS` | `web` | PM2 process of the web app |
| `API_HEALTHCHECK_PORT` | `3333` | Local port checked by the API smoke test |
| `WEB_HEALTHCHECK_PORT` | `3000` | Local port checked by the web smoke test |

`verify.yml` has the `api` and `web` folders in its matrix. If your repository is organized in another way, edit the matrix and each `working-directory`.

## Daily backup

The pipeline only backs up when there is a release, so `backup.yml` also runs every day at 06:00 UTC.

**To enable it**, set the `SSH_TARGET` variable, `BACKUP_DB_SCRIPT_PATH`, `BACKUP_ENVS_SCRIPT_PATH` and the secrets `SSH_PRIVATE_KEY`, `SSH_KNOWN_HOSTS` and `BACKUP_PASSWORD`. Then run it once by hand (Actions → `Backup` → **Run workflow**) to check it.

- While `SSH_TARGET` is empty, the scheduled run is skipped. A manual run is not skipped, so it fails if the configuration is missing.
- The backup inside a release always runs and blocks the deploy if it fails.
- To change the time, edit the `cron` value in `backup.yml`. GitHub does not accept variables there.

## Creating a release

The tag must be annotated (`-a`) and follow `vX.Y.Z` with numbers only. `v1.2.0-beta` is rejected, and so is a lightweight tag.

```bash
git tag -a v1.2.0 -m "Release v1.2.0"
git push origin v1.2.0
```

If you made a mistake in the tag, do not move it. Delete it and create it again:

```bash
git tag -d v1.2.0
git push origin :refs/tags/v1.2.0
git tag -a v1.2.0 -m "Release v1.2.0"
git push origin v1.2.0
```

## Rollback and manual deploy

Open Actions → `Release` → **Run workflow** and fill in:

- `tag`: the tag to deploy
- `confirm`: `yes`
- `skip_migrations`: for a rollback
- `skip_verify`: only for an emergency rollback

`confirm` only prevents an accidental click. To require a person's approval, add required reviewers in Settings → Environments → `production`.

## The `migration-dryrun` job

This job applies the pending migrations to a **copy of the production data**, in a disposable database, before the deploy. `migration-check` in `verify.yml` does the same against an empty MySQL on every pull request, but an empty database does not show problems that depend on the data: `NOT NULL` without a default on a column that has rows, a constraint broken by an existing value, or a migration that locks a large table.

The cost is that the template depends on MySQL, Prisma and a backup already on the server. The job stays because it protects production from a bad migration. With another database or ORM, remove or rewrite it.

## Migration policy (expand/contract)

Prisma has no down migrations. A rollback here means deploying an earlier tag, and that is only safe if the current database still works with the code of that tag.

So a change that removes or restricts something the current code uses (`DROP COLUMN`, `DROP TABLE`, `RENAME`, `NOT NULL` without a default) takes two releases:

1. **Expand**: add the new column or table and keep the old one, or make the column optional.
2. **Contract**: in a later release, when no code in production uses the old structure, remove it.

Never put the destructive migration and the code that needs it in the same release.

The pipeline cannot check this. `migration-check` and `migration-dryrun` only confirm that the migration applies without errors or drift.

There is also a short window inside `deploy`: the API migrations run before the web app is built. If the web build fails, the database already has the new schema while the old web app is still running.

## Known limitations

- **Passwords in the process arguments.** `migration-dryrun` and `_backup.yml` pass `DB_ROOT_PASSWORD` and `BACKUP_PASSWORD` as arguments to the remote shell. While it runs, any local user of the server can read them with `ps aux`. This is only acceptable on a server with no untrusted local users. Two ways to reduce it: send the password in a `chmod 600` file with `scp`, or mount `/proc` with `hidepid=2`.
- **A failed `smoke` does not roll back.** The deploy writes the previous tag or commit to `$SCRIPTS_DIR/last-release-<project>.txt`, but no workflow reads it. Check that file and start the rollback by hand.
- **This repository does not test its own pipeline.** `verify` and `migration-check` are skipped in `victor-lis-bronzo/tag-release-template`, because it has no `api/` or `web/`. A dependency update that changes behavior only shows up in the first project that runs the pipeline.
