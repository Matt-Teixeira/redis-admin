# redis-admin

Four compose-managed Redis instances that run on **every** fleet server under the same names: `redis-PROD`, `redis-STAGING`, `redis_dev-0-4`, `redis_dev-0-5` (server runbook 0.0, fleet constants). The names are historical and do not follow the server's environment: a dev server runs a `redis-PROD`, a staging server a `redis_dev-0-4`. Which instance a server's acquisition apps use is a per-server setting, the host profile's `REDIS_CONSUMER_INSTANCE` (server runbook 0.0): on dev-acq-vm-1 they use `redis_dev-0-4` (2026-12-22); for staging-acq-vm-1 it is not decided yet (CLAUDE.md, Open items). Each instance runs in its own container on a dedicated bridge network with a static IP. Ports are not published to the host — Redis is reachable only from other containers on the `redis_net` network, or via `docker exec` from the host.

## Layout

| Service          | Container         | Internal address      |
| ---------------- | ----------------- | --------------------- |
| `redis-PROD`     | `redis-PROD`      | `172.24.0.2:6379`     |
| `redis-STAGING`  | `redis-STAGING`   | `172.24.0.3:6379`     |
| `redis_dev-0-4`  | `redis_dev-0-4`   | `172.24.0.4:6379`     |
| `redis_dev-0-5`  | `redis_dev-0-5`   | `172.24.0.5:6379`     |

All containers run `redis:7-alpine` with `appendonly` persistence to a named Docker volume (`prod_data`, `staging_data`, `dev04_data`, `dev05_data`).

## Files

- [docker-compose.yaml](docker-compose.yaml) — service definitions, network, volumes
- [.env](.env) — app name, subnet, per-instance IPs (not committed; see [.env.example](.env.example))
- [config/](config/) — per-instance Redis config files, bind-mounted into each container
- [scripts/activate_redis_auth.sh](scripts/activate_redis_auth.sh) — the 2026-08 one-shot auth rollout/verification. Not a rotation tool and not used on a first build; under review (server runbook D.4, Appendix C.2 item 16; CLAUDE.md, Open items)
- [docs/app-redis-setup.md](docs/app-redis-setup.md) — for administrators: connect a new app (instance choice, `.env` keys, password, `redis_net`, Node client)
- [docs/redis-for-developers.md](docs/redis-for-developers.md) — for developers whose app uses Redis
- [host-setup/](host-setup/) — kernel settings Redis needs, installed once per host (server runbook 2.5.5):

```bash
sudo cp host-setup/90-redis.conf /etc/sysctl.d/ && sudo sysctl --system
sudo cp host-setup/disable-thp.service /etc/systemd/system/ && sudo systemctl enable --now disable-thp.service
```

Nightly RDB backups of all four instances are taken by `pg_manage_v2/scripts/backup.sh`
(the server-wide backup script), not by anything in this repo, on servers with
`BACKUPS_ENABLED=yes`. dev-acq-vm-1 has `BACKUPS_ENABLED=no` (2026-12-22): no Redis backups there.

## Setup

A server's Redis is built by the server runbook,
`~/apps/pg_manage_v2/docs/runbook/full_setup_3.0.md` (every server also has the
release copy under `/opt/apps/pg_manage_v2/docs/runbook/`):

- **Section 2.5** builds the four instances: clone (2.5.1), network
  configuration (2.5.2), the password file, created once and never overwritten
  (2.5.3), release (2.5.4), kernel settings (2.5.5), start all four **from the
  release copy** `/opt/apps/redis-admin` (2.5.6), verify (2.5.7, 2.5.8).
- **Section 3.8** gives each consuming app its `REDIS_PW`: filled into the app's
  clone `.env` with the `fill_redis_pw` helper, then the app is released. For a
  new app, follow [docs/app-redis-setup.md](docs/app-redis-setup.md).

This section used to carry its own steps. They were removed on 2026-12-22
because on a built server they were dangerous: step 1 rewrote
`/opt/resources/secrets/redis_auth.conf` with no exists-check (silently
replacing the live password), and step 2 ran `docker compose up -d` from a
clone, which operates on the production containers (CLAUDE.md, the headline
hazard). Never run `docker compose` lifecycle commands from the dev clone.

**Auth order on a live server.** The server must get its password **before**
the app `.env`s: a client configured with a password against a passwordless
server hangs in an infinite reconnect loop (node-redis v4, proven 2026-08-18);
the reverse merely fails fast with a clean NOAUTH error.

## Connecting

From the host (via `docker exec`). All four instances require auth (see the Auth
section); `redis-cli` never prompts for a password — it connects and then refuses
commands with `NOAUTH` until you authenticate. This form reads the password from
the file mounted inside the container without displaying it:

```bash
docker exec -it redis-PROD    sh -c 'redis-cli -a "$(awk "/^requirepass/{print \$2}" /usr/local/etc/redis/auth.conf)" --no-auth-warning'
docker exec -it redis_dev-0-4 sh -c 'redis-cli -a "$(awk "/^requirepass/{print \$2}" /usr/local/etc/redis/auth.conf)" --no-auth-warning'
docker exec -it redis_dev-0-5 sh -c 'redis-cli -a "$(awk "/^requirepass/{print \$2}" /usr/local/etc/redis/auth.conf)" --no-auth-warning'
docker exec -it redis-STAGING sh -c 'redis-cli -a "$(awk "/^requirepass/{print \$2}" /usr/local/etc/redis/auth.conf)" --no-auth-warning'
```

From another container attached to `redis_net`, use the container name or static IP as the host (port `6379` in all cases; add `-a "$REDIS_PW"` or issue `AUTH <password>` after connecting):

```bash
redis-cli -h redis-PROD       # or -h 172.24.0.2
redis-cli -h redis-STAGING    # or -h 172.24.0.3
redis-cli -h redis_dev-0-4    # or -h 172.24.0.4
redis-cli -h redis_dev-0-5    # or -h 172.24.0.5
```

To attach an external app's container to this network, add to its compose file:

```yaml
networks:
  redis_net:
    external: true
    name: redis-admin_redis_net
```

## Lifecycle

Run these from the release copy, `/opt/apps/redis-admin`, only (never from the
dev clone; CLAUDE.md). For a planned restart, follow CLAUDE.md's *Release flow*
(one instance at a time, in a quiet cron window).

```bash
docker compose up -d                  # start everything
docker compose stop                   # stop without removing
docker compose down                   # stop and remove containers (volumes kept)
docker compose down -v                # also remove data volumes (destructive)
docker compose restart redis-PROD     # restart one service
```

## Config files

Each service bind-mounts `./config/<name>.config` to `/usr/local/etc/redis/redis.conf`
using long-form volume syntax with `create_host_path: false`, so a typo'd source path
fails at `up` instead of being silently auto-created as an empty directory (Redis reads
a directory as an *empty config* and falls back to built-in defaults — this bit us:
until 2026-07-27 the mounts pointed at nonexistent `conf/*.conf` paths and all four
instances ran on defaults with AOF off).

**Enabling AOF on an instance that doesn't have it yet is order-sensitive.** If Redis
boots with `appendonly yes` and no AOF manifest in `/data`, it does **not** load
`dump.rdb` — it starts empty (verified on redis 7.4). To migrate safely:

```bash
docker exec <name> redis-cli CONFIG SET appendonly yes   # seeds AOF from live dataset
docker exec <name> redis-cli INFO persistence | grep aof_rewrite_in_progress  # wait for :0
docker compose up -d <service>                           # now safe to recreate
docker exec <name> redis-cli DBSIZE                      # compare against pre-migration count
```

## Auth (added 2026-08-18, audit REDIS-01; extended to all four 2026-08-19)

All four instances require a password. Every tracked config ends with
`include /usr/local/etc/redis/auth.conf`, which compose bind-mounts from the
root-only host file `/opt/resources/secrets/redis_auth.conf` (created by server
runbook 2.5.3). The password never appears in this repo, in `.env`, or in
`docker inspect` — the authenticated healthcheck parses it inside the container.
It **does** appear in the host's process list while any `redis-cli -a` runs (the
healthcheck every 10 s, and the Connecting commands above for as long as the
session lasts); see CLAUDE.md, Open items.

History: `redis-STAGING` was deliberately passwordless until 2026-08-19 because its
consumer then, odd-jobs on the old staging server, had a Redis client with no auth
support. Auth was standardized across all four on 2026-08-19. odd-jobs is not a
consumer on the current servers (no instance is reserved for it, owner 2026-10-28);
if it is ever pointed at an instance again, coordinate with Jonathan (an
unauthenticated client fails fast with NOAUTH).

Healthchecks check for a literal `PONG` because `redis-cli` exits 0 even when the
server refuses the command (e.g. NOAUTH) — exit codes alone would report a locked-out
instance as healthy. The nightly `backup.sh` applies the same rule to `SAVE`.

## Known issues

- Open items (consumer instance on staging, rotation and the consumer list,
  the password in the process list, the preflight backup check on servers
  without backups, stale hints in `build-release.sh`) are in CLAUDE.md,
  *Open items*.
- The former "No AUTH" item was resolved 2026-08-18; the stale
  `REDIS_*_PASSWORD` .env entries it referenced are gone from the design.
