# tag-release-template

GitHub Actions template that deploys a project when you push a version tag (`vX.Y.Z`). Before the new version goes live, it backs up the database and tries the migrations on a copy of the production data. After the deploy, it checks that the services respond.

```mermaid
flowchart LR
    tag([push tag vX.Y.Z]) --> resolve --> verify --> backup --> dryrun[migration-dryrun] --> deploy --> smoke
```

| Step | What it does |
|---|---|
| `resolve` | Checks that the tag follows `vX.Y.Z`, exists and is annotated |
| `verify` | Build, type check and tests for `api` and `web`, plus a Prisma migration drift check |
| `backup` | Runs the database and `.env` backup scripts on the server |
| `migration-dryrun` | Restores the newest dump into a disposable database and applies the pending migrations there |
| `deploy` | Checks out the tag on the server, builds, migrates and restarts the PM2 processes |
| `smoke` | Calls the API and the web app on the server and fails if a PM2 process is in error |

If a step fails, the ones after it do not run.

## Is it for you?

The workflows assume this stack:

- a repository with `api/` and `web/`, both using pnpm
- MySQL and Prisma, and Vitest in `api/`
- one server (VPS) reached over SSH, with nvm and PM2

Hosts, paths, process names and ports come from repository variables and secrets. For another stack you need to edit the workflows.

## Quick start

1. Click **Use this template** and add your `api/` and `web/`.
2. Prepare the server and set the variables and secrets listed in [docs/setup.md](docs/setup.md).
3. Create an **annotated** tag and push it:

   ```bash
   git tag -a v1.2.0 -m "Release v1.2.0"
   git push origin v1.2.0
   ```

To roll back, open Actions → `Release` → **Run workflow** and choose an earlier tag. See [Rollback](docs/setup.md#rollback-and-manual-deploy).

## Workflows

- **`release.yml`**: the pipeline above. Starts on a version tag or by hand.
- **`verify.yml`**: runs on every pull request and inside the release.
- **`backup.yml`**: backup every day at 06:00 UTC, or by hand. The daily run is skipped until `SSH_TARGET` is set. See [Daily backup](docs/setup.md#daily-backup).
- **`_backup.yml`**: the backup steps, shared by `backup.yml` and `release.yml`.
- **`lint-workflows.yml`**: runs `actionlint` when a workflow changes.

## Good to know

- Migrations must follow the [expand/contract policy](docs/setup.md#migration-policy-expandcontract). Without it, going back to an earlier tag is not safe.
- A failed `smoke` does not roll back by itself.
- Read the [known limitations](docs/setup.md#known-limitations) before using it in production.
- This repository has no `api/` or `web/`, so `verify` is skipped here and the pipeline is not tested by its own CI. Only `actionlint` runs.

## License

[MIT](LICENSE)
