# KDD — Komodo Database Dumper

**Version**: 3.4.0 | **Requires**: Komodo v2 | **License**: MIT

[![Docker](https://img.shields.io/badge/docker-required-blue.svg)](https://www.docker.com/)
[![Komodo](https://img.shields.io/badge/komodo-action-blue.svg)](https://github.com/mbecker20/komodo)

Universal database backup for Docker environments, designed for [Komodo](https://github.com/mbecker20/komodo) orchestration.

> Part of the **KDD ecosystem** — see also [DABS](https://github.com/kayaman78/dabs) for SQLite, [DABV](https://github.com/kayaman78/dabv) for Docker volumes, [DABR](https://github.com/kayaman78/dabr) for host paths, and [KCR](https://github.com/kayaman78/kcr) to run shell-based tools from Komodo.

---

## Features

- **Multi-database**: MySQL 5.5–26.x, MariaDB 5.5–12.x, PostgreSQL 12–19, MongoDB 4.x–8.x
- **Auto-discovery**: setup wizard scans running containers
- **Safe hot backups**: transaction-safe methods, no downtime
- **3-step verification**: gzip integrity, completion marker, size trend
- **N-most-recent retention**: keeps last N dumps per database (not calendar-based)
- **Notifications**: email (HTML), Telegram, ntfy — independent channels
- **Multi-network**: connects to multiple Docker networks per run
- **PUID/PGID**: correct file permissions via user mapping

---

## Quick Start

### 1. Setup config

```bash
mkdir -p /srv/docker/kdd/config /srv/docker/kdd/dump
docker pull ghcr.io/kayaman78/kdd:3
docker run --rm -it -v /var/run/docker.sock:/var/run/docker.sock:ro -v /srv/docker/kdd/config:/config ghcr.io/kayaman78/kdd:3 /app/setup.sh
```

Paths are spelled out rather than using `$(pwd)`: each line can be pasted on
its own, in any order, from any directory.

See [SETUP.md](docker/SETUP.md) for details.

### 2. Create the Action in Komodo

Create a new Action in Komodo, paste the content of [`dump-action-template.ts`](komodo/dump-action-template.ts) into the Script field, and fill the Args JSON with your values. See [Parameters](#parameters) for reference.

### 3. Schedule

Use an Action Schedule or a Komodo Procedure for sequential multi-tool backups.

---

## Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `server_name` | Komodo server name | required |
| `runner_network` | Primary Docker network | required |
| `backup_networks` | Extra networks (array or comma-separated) | `[]` |
| `config_path` | Host path to KDD config dir | required |
| `dump_path` | Host path to backup output dir | required |
| `image` | KDD Docker image | `ghcr.io/kayaman78/kdd:3` |
| `retention_days` | Dumps to keep per database | `7` |
| `timeout_seconds` | Max seconds for backup | `3600` |
| `timezone` | Container timezone | `Europe/Rome` |
| `server_display_name` | Name in notifications | `KDD` |
| `job_name` | Email header name | `Backup Report` |
| `dry_run` | `"true"` = scan only, no writes | `"false"` |
| `smtp.*` | SMTP settings (enabled, host, port, user, pass, from, to, tls) | — |
| `telegram.*` | Telegram settings (enabled, token, chat_id) | — |
| `ntfy.*` | ntfy settings (enabled, url, topic) | — |
| `notify.attach_log` | Attach log to push notifications | `"false"` |

### Args — ready to paste

Paste this into the Action's **Args** field and edit the values. Everything
except `server_name`, `runner_network`, `config_path` and `dump_path` can be
left as it is for a first run.

```json
{
  "server_name": "prod-server-01",
  "runner_network": "bridge-01",
  "backup_networks": [],
  "config_path": "/srv/docker/kdd/config",
  "dump_path": "/srv/docker/kdd/dump",
  "retention_days": "14",
  "timeout_seconds": 3600,
  "dry_run": "false",
  "timezone": "Europe/Rome",
  "server_display_name": "prod-server-01",
  "job_name": "Backup Report",
  "image": "ghcr.io/kayaman78/kdd:3",
  "smtp": {
    "enabled": "false",
    "host": "smtp.example.com",
    "port": "587",
    "user": "",
    "pass": "",
    "from": "kdd@example.com",
    "to": "admin@example.com",
    "tls": "auto"
  },
  "telegram": {
    "enabled": "false",
    "token": "123456:ABC-your-bot-token",
    "chat_id": "-1001234567890"
  },
  "ntfy": {
    "enabled": "false",
    "url": "https://ntfy.sh",
    "topic": "kdd-backups"
  },
  "notify": {
    "attach_log": "false"
  }
}
```

> `retention_days` counts **dumps, not days**. If you schedule KDD four times
> a day, 14 gives you three and a half days of history, not fourteen — raise it
> along with the frequency.

Also in the repo as [`komodo/arguments-template.json`](komodo/arguments-template.json).

---

## How It Works

1. **Setup**: `setup.sh` scans containers → generates `config.yaml`
2. **Action pipeline**: pull image (if it fails and the image is already on the server, the backup runs with that one) → start container → connect networks → run `backup.sh`
3. **Backup**: compressed dumps per database type
4. **Verify**: gzip integrity + completion marker + size trend
5. **Rotate**: keep N most recent dumps and logs
6. **Notify**: email, Telegram, ntfy (independent)

### MySQL and MariaDB

Each server is dumped by its own maker's client. Before every dump KDD asks the
server for `VERSION()`:

| Server | Client |
|--------|--------|
| MariaDB, MySQL 5.x | MariaDB's `mysqldump` (11.8) |
| MySQL 8 and later | Oracle's `mysqldump` (26.x), with `--set-gtid-purged=OFF` |

The log says which one ran: `🔧 Server 26.10.0 → MySQL client`. A server that
cannot be reached gets the MariaDB client, and its connection error is logged.

Why: MariaDB's client tells the two apart by the version number alone, and
MySQL 26.x looks like a MariaDB newer than 10.3 to it. With `--routines` it then
asks for `SHOW PACKAGE STATUS`, which MySQL does not have, and the dump fails
with error 1064.

### Dump errors

Stderr from `mysqldump`, `pg_dump`, and `mongodump` is captured and logged on failure. No errors are hidden.

### Verification

| Check | MySQL/MariaDB | PostgreSQL | MongoDB |
|-------|---------------|------------|---------|
| gzip integrity | ✅ | ✅ | ✅ |
| Completion marker | "Dump completed" | "PostgreSQL database dump complete" | collections dumped > 0 |
| Size trend | ✅ | ✅ | ✅ |

### Multi-network

```
Stack A (bridge-01): MySQL, PostgreSQL
Stack B (bridge-02): MongoDB
→ KDD starts on bridge-01, then docker network connect bridge-02
```

---

## Updating

**Script and Args are separate in Komodo.** Updating the script never touches your parameters.

1. Open your KDD Action in Komodo
2. Paste the new [`dump-action-template.ts`](komodo/dump-action-template.ts) into the Script field
3. Save

If `backup.sh` changed, rebuild the image or pull the new tag.

---

## Ecosystem

| Project | What it backs up |
|---------|-----------------|
| **KDD** | MySQL, PostgreSQL, MongoDB |
| [DABS](https://github.com/kayaman78/dabs) | SQLite |
| [DABV](https://github.com/kayaman78/dabv) | Docker volumes |
| [DABR](https://github.com/kayaman78/dabr) | Host paths — bind mounts, config, generated data |
| [KCR](https://github.com/kayaman78/kcr) | Runs the shell-based tools from Komodo |

Recommended: chain all five in a **Komodo Procedure** for complete coverage.
Between them they cover the four shapes data takes on a Docker host: databases
(KDD, DABS), named volumes (DABV), and everything else on the filesystem (DABR).

What they cannot do is notice a backup that **never ran** — each tool reports
its own success, none of them knows about absence. [ROADMAP.md](ROADMAP.md)
sketches a console that would, with the architecture and the effort involved.
It is an idea, not a plan: the tools work today without it.

---

## Building

```bash
docker build -t ghcr.io/kayaman78/kdd:3 ./docker/
```

Pre-built: `ghcr.io/kayaman78/kdd:3` and `:latest`

---

## Changelog

### v3.4.0
- **PostgreSQL 19.** `pg_dump` refuses a server newer than itself ("aborting because of server version mismatch"), so the client 18 could not dump a PostgreSQL 19. The image now carries `postgresql-client-19`, which still dumps every server from 12 to 18.

### v3.3.0
- **MySQL 26.x: the dump failed.** MariaDB's `mysqldump` took MySQL 26.10 for a MariaDB and asked for `SHOW PACKAGE STATUS` (error 1064). MySQL 8 and later is now dumped with Oracle's own `mysqldump` (26.x, from Oracle's signed repository, unpacked in `/opt/mysql` next to the MariaDB client); MariaDB and MySQL 5.x keep the MariaDB client. The client is chosen from the server's `VERSION()` and named in the log. See [MySQL and MariaDB](#mysql-and-mariadb).
- Oracle's dumps use `--set-gtid-purged=OFF`: a per-database dump restores on any server, as before.
- `docker/SETUP.md`: the example configs show `port`, as `setup.sh` writes it.

### v3.2.0
- **MongoDB: an empty dump is a failure.** `mongodump --db=<name>` on a database that does not exist exits 0 and writes a ~100-byte archive; KDD reported it as `Backup OK: 4.0K` with `Verify: OK`. The collections dumped are now counted from mongodump's own output, and zero collections fails the backup with a hint.
- **MongoDB: empty `dbname` dumps every database.** `setup.sh` used the container name as database name when `MONGO_INITDB_DATABASE` was missing (`komodo-mongo`, `mongo-unifi`: neither is a database). It now leaves `dbname` empty, which dumps all databases with the root user. Existing configs with a wrong `dbname` now fail loudly: set `dbname: ""` (or the real name).

### v3.1.0
- Debian 13 (trixie): MariaDB client 10.11 → 11.8, Docker/PG repos updated.
- `--skip-ssl-verify-server-cert` on mysqldump — MariaDB 11.8 verifies TLS by default, breaks on self-signed certs.
- mongodump: debian12 .deb on debian13 with `libgssapi-krb5-2`.

### v3.0.0
- **Rewrite**: action now uses sequential single-command pipeline (same pattern as KCR). Fixes permanent hang caused by multi-line bash blocks — SDK `execute_server_terminal` never resolves the promise for multi-line commands.
- **Error logging**: dump stderr is captured and logged on failure instead of being discarded with `2>/dev/null`.
- Pipeline: cleanup residual → pull → run → network connect → exec backup.sh.
- Cleanup: `execSafe()` with `Promise.race` (15s cap) for container removal, `deleteTerminalSafe()` for terminal.
- Removed TOML template — TS source is SoT.

### v2.0.2
- Fixed `DeleteTerminal` params (was passing flat object, correct is `TerminalTarget`).
- Removed `execute_server_terminal("exit 0")` from finally — causes permanent hang.
- Image: pg-client 18, yq 4.53.3, mongodump 100.17.0.

### v2.0.1
- Retention changed from calendar-based to N-most-recent.
- Fixed action cleanup hang in finally block.

### v2.0.0
- Komodo v2 migration. `execute_server_terminal` with inline `init`.

### v1.0.5–v1.2.0
- Multi-network, verification, notifications (email/Telegram/ntfy), dry-run, TLS fix, timeout, retention fix.

---

## License

MIT
