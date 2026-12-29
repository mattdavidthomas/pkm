# Backups
`samba/`, `docker/` and `backups/staging` (with copies of container databases)

> [!info] > The below information was AI-generated.
# Homeserver database exports

This directory contains the host-side database export workflow for the Ubuntu homeserver. It prepares consistent, application-aware database copies for Backrest/Restic to archive. **An export is not itself an off-host backup**: Backrest must successfully capture the staged files, and restores must be tested.

## Scope

| Service       | Source                                                           | Export                                                                                                                       |
| ------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `ubuntu-dev`  | PostgreSQL 16 cluster `main`                                     | `pg_dumpall --globals-only` and `pg_dump -Fc` for each non-template connectable database (currently `custos_db`, `postgres`) |
| `yourls-db`   | MariaDB 11                                                       | `mariadb-dump --all-databases` with transaction, routines, events, triggers and binary-safe options                          |
| `uptime-kuma` | SQLite `kuma.db` in Docker volume `uptime-kuma_uptime-kuma-data` | SQLite online backup and integrity check                                                                                     |
| `vikunja`     | SQLite `/home/matt/docker/vikunja/db/vikunja.db`                 | SQLite online backup and integrity check                                                                                     |
| `forgejo`     | SQLite `/home/matt/docker/forgejo/forgejo/gitea/gitea.db`        | SQLite online backup and integrity check                                                                                     |

The SQLite backup API includes committed transactions from WAL-mode databases without copying the live `.db-wal` and `.db-shm` files independently. Each database is backed up consistently **on its own**; there is no cross-database atomic snapshot.

## Files and responsibilities

```text
/home/matt/backups/
├── .env.tpl                     # 1Password secret references, not plaintext secrets
├── scripts/
│   ├── run-preparation.sh       # Reads service-account token and invokes op run
│   ├── prepare-backups.sh       # Coordinates exports, lock and staging publication
│   ├── backup-postgres.sh       # PostgreSQL dumps and globals
│   ├── backup-mariadb.sh        # MariaDB dump
│   └── backup-sqlite.py         # Three SQLite online backups + integrity checks
└── staging/
    └── runs/
        └── YYYY-MM-DD_HHMMSS/
            ├── postgresql/
            │   ├── globals.sql
            │   ├── custos_db.dump
            │   └── postgres.dump
            ├── mariadb/
            │   └── mariadb.sql
            ├── sqlite/
            │   ├── uptime-kuma.db
            │   ├── vikunja.db
            │   ├── forgejo.db
            │   └── manifest.json
            └── completed.txt
```

Database names discovered by PostgreSQL may change. The listing above reflects the tested configuration, not a hardcoded guarantee.

`prepare-backups.sh` creates a private `.pending-*` directory under `staging/runs`, runs the exporters, and renames the directory to a timestamped completed run only after all exporters succeed. It uses `flock` to prevent concurrent preparation runs. A failed run is not published. `completed.txt` is a completion marker, **not** proof that Restic backed up the files.

Older exports created before consolidation may still exist under `/home/matt/backups/staging/sqlite/`; the current plan should use `/staging/runs`.

## Credentials and permissions

- The systemd preparation service runs as `root` because it accesses Docker and protected volume paths.
- `/etc/1password/service-account.env` holds the raw `OP_SERVICE_ACCOUNT_TOKEN` and must remain restricted. `run-preparation.sh` reads it and runs `op run --env-file=.env.tpl -- /home/matt/backups/scripts/prepare-backups.sh`.
- `.env.tpl` references the MariaDB backup credential using `MARIADB_BACKUP_PASSWORD=op://...`; it should not contain the plaintext password.
- `backup-mariadb.sh` passes the resolved credential to `mariadb-dump` in `yourls-db` using `docker exec -e MYSQL_PWD=...`. Docker administrators can access container secrets; treat Docker privileges as highly sensitive.
- The Backrest container reads staging via `/home/matt/backups/staging:/staging:ro` and stores encrypted Restic snapshots in `/repos`, mounted from `/mnt/expansion/backups/restic`.
- Preserve the Restic repository password separately in 1Password and in an offline recovery method.

Do not print credentials, enable shell tracing (`set -x`) in secret-handling scripts, or commit secret files to Git.

## Run and monitor

Manual preparation:

```bash
sudo systemctl start homeserver-backup-prep.service
sudo systemctl status homeserver-backup-prep.service
sudo journalctl -u homeserver-backup-prep.service -n 80 --no-pager
```

Inspect completed runs:

```bash
sudo ls -lah /home/matt/backups/staging/runs/
sudo find /home/matt/backups/staging/runs -name completed.txt -print
```

The unit is `/etc/systemd/system/homeserver-backup-prep.service`; its `ExecStart` points to `/home/matt/backups/scripts/run-preparation.sh`. The companion timer is `/etc/systemd/system/homeserver-backup-prep.timer`, intended for **02:30 daily** (systemd host local time unless explicitly configured otherwise).

Enable and inspect the timer when ready:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now homeserver-backup-prep.timer
systemctl list-timers --all | grep homeserver-backup
```

A successful test on 29 December 2026 at 00:28 UTC exported PostgreSQL, MariaDB and all three SQLite databases. That does not establish future scheduled success.

## Backrest plans

Use one encrypted repository, `homeserver-local`, with separate plans:

| Plan | Container path | Proposed daily schedule (Australia/Sydney) |
| --- | --- | --- |
| `docker-services` | `/docker` | 03:00 |
| `database-exports` | `/staging/runs` | 03:15 |
| `samba-files` | `/samba` | 03:30 |

The database-exports plan should include completed runs and exclude `.pending-*` directories. Run **Backup Now** and inspect the snapshot before relying on scheduling. Repository maintenance and retention are managed in Backrest; example retention is 7 daily, 4 weekly, 12 monthly and 2 yearly snapshots, with 0 hourly for daily plans.

**Scheduling limitation:** the current workflow uses independent systemd and Backrest schedules. It does not block Backrest if preparation fails or runs late. Backrest could archive stale exports. Monitor preparation failures and add a freshness/failure hook or explicit dependency before treating this as fully unattended. The staging area also grows without automatic cleanup; do not delete staged runs until the corresponding Restic snapshot has been verified.

## Recovery outline

1. Restore the desired `/staging/runs/<timestamp>/` snapshot from Backrest to a separate test directory.
2. Confirm `completed.txt` and expected export files are present.
3. PostgreSQL: restore `globals.sql` to an isolated PostgreSQL 16 instance with appropriate care for roles; create target databases and use `pg_restore` on the `.dump` files.
4. MariaDB: import `mariadb.sql` into an isolated compatible MariaDB instance. Be cautious: `--all-databases` can include system accounts and configuration.
5. SQLite: open each exported `.db` with SQLite and run `PRAGMA integrity_check;`, then test the application with a **copy** in an isolated environment.
6. Restore associated application files, repositories, uploads, secrets and configuration separately before declaring a service recoverable.

Do not restore over running production databases. Test recovery regularly.

## Known gaps and follow-up work

- The `/docker` bind mount does **not** include all Docker named volumes. In particular, development home/SSH volumes, Uptime Kuma non-database files, MariaDB physical volume, certificate volume and Postfix volumes need a complete restore strategy.
- Forgejo Git repositories, attachments and LFS objects must accompany its SQLite database.
- `/home/matt/.dkim` is outside the `/docker` and `/samba` mounts.
- Some live bind-mounted application data may require quiescing or application-native backup.
- Backrest's own state requires a consistent recovery copy.
- Local backups on `/mnt/expansion` are not offsite; add a second destination.
- Add staging freshness validation, verified cleanup and automated failure notifications.
- The MariaDB dump uses root credentials for now; a restricted backup account is preferable long term.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `MARIADB_BACKUP_PASSWORD missing` | 1Password token access, `.env.tpl` reference, and `run-preparation.sh` invocation |
| MariaDB error 1045 | MariaDB username/password and privileges; do not paste secrets into logs |
| Docker socket permission denied | Effective user/groups of the systemd service and `/var/run/docker.sock` permissions |
| SQLite permission denied | Preparation service runs as root; source volume and parent directory access |
| Backrest cannot find `/staging` | Confirm the read-only bind mount and recreate the Backrest container |
| No completed run | Review `sudo journalctl -u homeserver-backup-prep.service -n 100 --no-pager` |

The preparation scripts are host-side and should not be confused with Backrest's own backup operations. A complete backup requires **successful export, successful Restic snapshot, and a tested restore**.