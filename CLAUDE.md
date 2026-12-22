# CLAUDE.md — redis-admin

> **Migrated to the fleet dev/release paradigm 2026-08-27** (spec:
> `data_acquisition/docs/migration_CLAUDE.md`; admin-repo precedent: `pg_manage_v2`,
> 2026-08-26). Release `7bd34e1`, verified: two clean cron cycles of the consuming
> apps and the 2026-08-28 nightly backup line (`OK ... redis=4 instances`).
>
> **The editable clone is `~/apps/redis-admin`; `/opt/apps/redis-admin` is build
> output produced only by `build-release.sh` — not a git checkout.**
>
> **Shape note:** this is an **admin/infra repo** — four long-running Redis
> containers on stock `redis:7-alpine`, no app code, no image build, no schedule,
> no run record. Only part of the paradigm applies — see *Paradigm application*.

**redis-admin** owns the four Redis instances that run on every fleet server
under the same names (`redis-PROD`, `redis-STAGING`, `redis_dev-0-4`,
`redis_dev-0-5`; server runbook 0.0, fleet constants). The names are historical
and do not follow the server's environment. It owns their compose
runtime definition, per-instance configs, the auth activation/verification script,
and the kernel host-setup files. `README.md` is the operational manual (setup,
connecting, lifecycle, auth); this file carries the conventions and the hazards.

Consumers (server runbook 0.7 and 3.10). Which instance a server's acquisition
apps (data_acquisition, hhm_rpp_ge/philips/siemens) use is a per-server choice,
the host profile's `REDIS_CONSUMER_INSTANCE` (runbook 0.0); on a given host the
truth is `grep -H '^REDIS_HOST=' /opt/apps/*/.env`. On dev-acq-vm-1
(2026-12-22): `redis_dev-0-4` → the four job apps' live acquisition state, plus
mmb-rpp (owner-managed, outside the runbook); `redis-STAGING` → none (odd-jobs
used it on the old staging server; no instance is reserved for it, owner
2026-10-28); `redis-PROD` → none; `redis_dev-0-5` → spare (its future is open).
On staging-acq-vm-1 the four job apps use `redis-STAGING` (owner
2026-12-22); `redis-PROD` and `redis_dev-0-4` then hold only the seed. Nightly RDB
backups of all four are owned by `pg_manage_v2/scripts/backup.sh`, not this
repo, and run only where `BACKUPS_ENABLED=yes`.

---

## ☠️ THE headline hazard: never run compose lifecycle commands from the dev clone

The dev clone and the release copy resolve to the **same compose project**
(default project name = directory name = `redis-admin`), the services pin fixed
`container_name`s, and the static IPs exist once. Therefore `docker compose up`
/ `down` / `restart` run from `~/apps/redis-admin` does not create a "dev
instance" — it **operates on the four production containers** and would re-point
their config bind mounts at the dev clone's files.

- Dev-side validation is deliberately **containerless**: `bash preflight-check.sh`
  and `docker compose config` (render check). Nothing else.
- Every compose lifecycle command runs from `/opt/apps/redis-admin` only.
- There is no safe dev-instance variant without forking names/IPs — out of scope
  on purpose; the dev instances (`redis_dev-0-4/5`) already exist as services.

## Paradigm application (what applies, what is skipped)

Applies (adopted 2026-08-27):

- **Dev/release split**: editable clone at `~/apps/redis-admin`;
  `/opt/apps/redis-admin` is build output produced only by `build-release.sh`
  (clean-tree guard above the wipe, `#RELEASE:` transform machinery (no keys
  today), `RELEASE_SHA` + `RELEASE_AT` stamp, chown `svc:docker`).
- **Release provenance**: `build-release.sh` stamps `RELEASE_SHA` into the
  deployed `.env`; the compose file carries it onto every container as the label
  `com.redis-admin.release_sha` (`${RELEASE_SHA:-dev-tree}` — fails safe to
  `dev-tree` in a dev clone). The container **is** the run for a service app, so
  `docker inspect` answers "which release created this container". The label
  updates only when a container is recreated — after a release, running
  containers carry the previous SHA until the apply step (see *Release flow*).
  `build-release.sh` also stamps `RELEASE_AT=YYYY-MM-DDTHH:MM:SSZ` (UTC release
  time, for the orchestrator's release-drift view) beside it in the deployed
  `.env` — not a container label: the time belongs to the release. Preflight
  warns when the release `.env` has `RELEASE_SHA` but no `RELEASE_AT` (released
  before the stamp existed: re-release) or a malformed one.
- **`.env.example`** as the tracked record of required keys.
- **`preflight-check.sh`** — read-only, secret-safe checks (auth verified from
  *inside* the containers; the password never leaves them, though it shows in
  the host's process list while `redis-cli -a` runs: *Open items*). Zero
  warnings is the standard (one expected error where backups are off: see
  *Verification*).

Skipped, deliberately (admin/infra shape — nothing here is a defect):

- **Fleet Dockerfile / entrypoint.sh / gosu / `<app>:${USER_ID}` image tags** —
  stock `redis:7-alpine`; redis runs as the image's own uid 999. No image build
  means no `build.sh` and no svc-HOME dance in the release script.
- **`${LOG_DIR}` mount / `/opt/run-logs` / vendored logger / `util.app_run_logs`**
  — no job runs exist; container logs are already capped in the tracked compose
  (json-file 10m×3, OPS-02).
- **Cron entries / cron hardening** — this app has no schedule. The nightly
  backup that covers it belongs to pg_manage_v2.
- **run_outcome/v1 + SIGTERM handlers** — redis-server's own signal handling +
  AOF persistence is the contract.
- **Rotation registration** — none: there is no rotation script or procedure
  in the fleet (server runbook 3.8), and this `.env` holds no credentials. This
  repo *owns* the Redis secret (`/opt/resources/secrets/redis_auth.conf`);
  consumers get it in their clone `.env` with runbook 3.8's `fill_redis_pw`,
  then a release of the app. `scripts/activate_redis_auth.sh` was the 2026-08
  one-off auth rollout, not a rotation tool; its `ENVS` array is today the only
  list of consumer `.env` files, and the script is under review (runbook D.4,
  C.2 item 16; *Open items*).

## Release flow (a service app releases in two steps)

```bash
# 1. RELEASE — from the dev clone; refuses on a dirty tree.
cd ~/apps/redis-admin && bash build-release.sh
#    Mirrors the tree to /opt/apps/redis-admin, stamps RELEASE_SHA + RELEASE_AT.
#    Touches NO container: all four keep running the pre-release config.

# 2. APPLY — from the RELEASE COPY, one instance at a time, in a quiet cron window.
#    Consumers differ per server: check this server's first (Consumers, above).
cd /opt/apps/redis-admin
docker compose up -d redis_dev-0-5   # spare first
docker compose up -d redis-PROD      # no consumers on dev-acq-vm-1
docker compose up -d redis-STAGING   # no consumers on dev-acq-vm-1
docker compose up -d redis_dev-0-4   # busiest last: the job apps' live cursors (dev-acq-vm-1)
```

On staging-acq-vm-1 the job apps' instance is `redis-STAGING`: apply
`redis_dev-0-4` before it there, so the busiest instance still goes last
(server runbook D.5).

Apply notes:

- **Quiet windows** come from the installed `svc` crontab (server runbook
  D.5), not from memory or from this file. On dev-acq-vm-1 (checked 2026-12-22
  against the live crontab) no Redis-consuming job starts at :02–:04, :07–:09
  or :12–:14 past each half-hour. Consumers start at :00, :05, :10, :15, :17,
  :18, :20 and :22–:28 (and the same minutes +30); the RPP apps run :20–:28 and
  :50–:58 — never restart the consumer instance there. To recheck on any
  server, list the consumers' start minutes from the published crontab
  (or `sudo crontab -u svc -l`):
  `grep -vE '^\s*(#|$)' /opt/run-logs/ops-dashboard/schedule/svc.crontab | grep -E 'data_acquisition|hhm_rpp|mmb-rpp' | awk '{print $1}' | sort | uniq -c`.
  Before each restart, `docker ps --format '{{.Names}}' | grep -c 'run-'` must
  print `0`. (The old ~:02–:08 / ~:26–:29 windows were wrong; `build-release.sh`
  still prints them: *Open items*.)
- Each recreate is seconds; AOF + named volumes mean no data loss. A job tick
  that lands exactly in a restart fails once and self-heals next tick
  (`flock -n` skips; cursors advance only after successful insert).
- Capture `DBSIZE` per instance before/after an apply (the
  `activate_redis_auth.sh` precedent) — unchanged counts are the success check.
- `docker compose up -d` recreates only services whose compose config changed.
  **Changed *contents* of a bind-mounted config file do not trigger a recreate**
  — force it per instance with `docker compose up -d --force-recreate <svc>`
  (or `docker compose restart <svc>`, which also re-reads the config file).

## Known warts (kept deliberately — owner decisions 2026-08-26/27)

- **`docker compose down -v` destroys all four datasets.** It stays documented in
  README's lifecycle section without ceremony (owner: keep as-is). Volumes are
  project-named (`redis-admin_*_data`) and survive everything except `-v`.
  The nightly RDBs under `/opt/resources/backups/redis/` are the recovery path.
- **Branches.** Work is committed on `DEV`; `STAGING` and `PROD` (the GitHub
  default branch) are promoted from it by fast-forward only
  (`git push origin DEV:STAGING DEV:PROD`), never edited directly. All three
  were brought level on 2026-10-02. `main` is a leftover from before the
  branch scheme and is not used.
- **Release wipe happens under live bind mounts.** The mirror replaces
  `config/*.config` while four running containers hold them. Running containers
  are unaffected (mounts pin the old inodes) — but a container that dies inside
  the seconds-long wipe window cannot auto-restart until the mirror completes
  (`create_host_path: false`). `build-release.sh` warns if any instance is
  unhealthy before it wipes; `docker compose up -d` afterwards repairs any
  casualty.

## Verification

```bash
bash preflight-check.sh          # zero warnings, from either copy
# Which release is each container running?
docker ps --filter name=redis --format '{{.Names}}' | xargs -I{} sh -c \
  'echo "{}: $(docker inspect {} --format "{{index .Config.Labels \"com.redis-admin.release_sha\"}}")"'
grep -E '^RELEASE_(SHA|AT)=' /opt/apps/redis-admin/.env   # what is deployed, and since when
```

This app writes no run record, so post-change verification reads its
**consumers'** records: `util.app_run_logs` for the job apps over the next two
cron cycles (no new NOAUTH/ECONNREFUSED-flavored errors, volumes in the normal
band), plus the next `pg_manage_v2` nightly backup line (~02:50 — its
authenticated `SAVE` against all four is itself a full auth+liveness check).

On a server with `BACKUPS_ENABLED=no` (dev-acq-vm-1) there is no backup line,
and preflight reports one expected error, `no RDB files` (server runbook C.2
item 49, open). Verify through the consumers' run records only.

## Open items (recorded 2026-12-22; owner decisions or code changes)

Docs were corrected on 2026-12-22 wherever no decision was needed. These are
not settled; until they are, the docs say "open" or "per server" where they
would otherwise imply an answer.

1. **Who "the server owner" is** for Redis requests. Both guides say "the server
   owner"; nobody is named. Deciding (instance choice) and running the steps
   (anyone with `sudo` and `docker`) are separate. Owner.
2. **Which instance staging-acq-vm-1's acquisition apps use.** Resolved
   2026-12-22 (owner): `redis-STAGING` on staging-acq-vm-1; dev-acq-vm-1 keeps
   `redis_dev-0-4`. Server runbook 3.1.30 (part 8) makes Part 4 and 3.10 say
   `REDIS_HOST` is the host's `REDIS_CONSUMER_INSTANCE` (the apps'
   `.env.example` still ship `redis_dev-0-4`, so a staging `.env` changes it);
   dev-acq-vm-1's host profile records `redis_dev-0-4`. *Release flow* and the
   guides' consumer table now say so. `config/staging.config` and
   `config/dev04.config` differ only in comments (same `appendonly yes` and
   `save` lines, no `maxmemory` or eviction policy, default databases, the
   same auth include), so nothing in persistence or eviction changes for the
   job apps' cursors and queues (checked 2026-12-22).
3. **`redis_dev-0-5`'s future** (keep as the spare and default for new apps,
   rename, or retire). Open with the owner. The guides tell readers to confirm.
4. **Rotation and the consumer list.** There is no rotation procedure. The only
   list of consumer `.env` files is `ENVS` in `scripts/activate_redis_auth.sh`,
   which hard-codes one administrator's home path, lists apps outside the
   runbook (odd-jobs, mmb-rpp), writes release `.env` files directly (against
   runbook 3.8 rule 2), and recreates with a plain `docker compose up -d`,
   which does not recreate on a changed secret file's contents — so, read from
   the code and not run, it could not complete a rotation. Retire or replace
   it (runbook C.2 item 16), and decide where the list lives. Owner.
5. **Stale hints in code** (not changed by the docs pass): `build-release.sh`
   prints the old quiet windows (~:02–:08 / ~:26–:29) and labels `redis-STAGING`
   "odd-jobs — coordinate"; it should point at *Release flow* / runbook D.5 and
   say no consumers (check first). The comment in `config/staging.config` still
   names odd-jobs as that instance's consumer (a config-file change; apply plan
   needed). Both now mislead more on staging-acq-vm-1, where `redis-STAGING` is
   the job apps' instance (item 2).
6. **Preflight on servers without backups** (runbook C.2 item 49):
   `preflight-check.sh` reports `ERROR no RDB files` on every run where
   `BACKUPS_ENABLED=no` (dev-acq-vm-1; staging-acq-vm-1 unless it enables
   backups, an owner decision). Teach it `BACKUPS_ENABLED`, as pg_manage_v2's
   preflight does.
7. **The password in the host's process list.** `redis-cli -a "<pw>"` puts the
   password in argv; `/proc` is mounted without `hidepid`, so any local account
   can see it in `ps` while it runs: the compose healthcheck (every 10 s on each
   instance), README's interactive *Connecting* commands, this repo's preflight
   and `activate_redis_auth.sh`, and pg_manage_v2's `backup.sh` and preflight.
   The fix is the `REDISCLI_AUTH` environment form (runbook 2.5.8 and 2.6
   already use it); the compose change needs a rolling apply of all four.
   Secrets work: owner confirmation each time.
