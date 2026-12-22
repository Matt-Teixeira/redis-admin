# Connecting Your App to Redis

For apps on any fleet server: today dev-acq-vm-1, and staging-acq-vm-1 once it
is built (acq-vm-2's app jobs were stopped on 2026-12-07). Every server runs the
same four instances under the same names (server runbook 0.0), on
`198.18.1.0/24` (runbook 2.5.2), and each server has its own password. Written
2026-10-15 for acq-vm-2, checked against dev-acq-vm-1 on 2026-12-07, corrected
2026-12-22. The Postgres equivalent is
`pg_manage_v2/docs/guides/app-db-login.md`.

"Server runbook" below means
`pg_manage_v2/docs/runbook/full_setup_3.0.md`; every server has a copy at
`/opt/apps/pg_manage_v2/docs/runbook/full_setup_3.0.md`.

This is the administrator's guide. Developers get
[`redis-for-developers.md`](redis-for-developers.md) instead.

## Before you start

You need an SSH login on the server with `sudo` (Steps 2 and 5 read the
root-only password file) and membership in the `docker` group (Step 5 runs a
container). Check with `id`: both `sudo` and `docker` should be in the groups
list. If one is missing, ask the server owner.

## How Redis is set up here

There are four Redis instances, and **all four share one password**. Unlike
Postgres, there are no per-app logins yet, so you don't create a user. You copy
the shared password into your app's `.env`.

| Instance | Address on `redis_net` | Used by |
| --- | --- | --- |
| `redis_dev-0-4` | `redis_dev-0-4:6379` (`198.18.1.4`) | data_acquisition, hhm_rpp_ge, hhm_rpp_philips, hhm_rpp_siemens; also mmb-rpp (managed by its owner, outside this guide). On staging-acq-vm-1: nothing (holds a copy of the seed) |
| `redis-STAGING` | `redis-STAGING:6379` (`198.18.1.3`) | nothing currently (holds a copy of the seed). On staging-acq-vm-1: the four acquisition apps (owner 2026-12-22) |
| `redis-PROD` | `redis-PROD:6379` (`198.18.1.2`) | nothing currently (holds a copy of the seed) |
| `redis_dev-0-5` | `redis_dev-0-5:6379` (`198.18.1.5`) | spare |

The names are historical. They do not follow the server's environment: every
server runs all four, so a dev server has a `redis-PROD` and a staging server
has a `redis_dev-0-4`. The "Used by" column is dev-acq-vm-1 on 2026-12-22,
with staging-acq-vm-1's planned use beside it. Which instance the
acquisition apps use is a per-server setting: see that server's host profile
(`REDIS_CONSUMER_INSTANCE`, server runbook 0.0). On staging-acq-vm-1 it is
`redis-STAGING` (owner 2026-12-22); on dev-acq-vm-1, `redis_dev-0-4`. On any
server, `grep -H '^REDIS_HOST=' /opt/apps/*/.env` shows what is actually in use.

Three things follow from this design:

- **Inside the server only.** Port 6379 isn't published and there's no TLS.
  Only containers attached to the Docker network `redis-admin_redis_net` can
  connect. An app hosted elsewhere (Azure App Service, your laptop) cannot use
  these instances.
- **The password opens everything.** With it you can read, change or wipe any
  key on any instance, including other apps' live state. Be careful with
  commands that touch more than your own keys.
- **Use a key prefix.** Instances are shared, so start every key with your
  app's name, such as `fleet-portal:session:123`. That's how you avoid
  overwriting another app's data. The job apps (on `redis_dev-0-4`, or
  `redis-STAGING` on staging-acq-vm-1) predate this rule and use unprefixed keys (`ip:queue`, `online:queue`,
  `<system>.logcurrent.log`). Never write those names.

## Step 1: Pick an instance

Ask the server owner which instance your app should use. `redis_dev-0-5` is the
spare and has been the usual choice for a new app. **Open question
(2026-12-22):** whether `redis_dev-0-5` stays the spare, is renamed or is
retired is not decided, so confirm with the owner before you use it. Don't
point a new app at `redis_dev-0-4` or `redis-STAGING` without agreement,
because live jobs depend on one of them on every server (see the table above).

## Step 2: Put the settings in your `.env`

Every app on this server keeps its Redis settings in three `.env` keys:

| Key | Value | Why |
| --- | --- | --- |
| `REDIS_HOST` | the instance name, e.g. `redis_dev-0-5` | Docker resolves container names on `redis_net`, so use the name, not the IP |
| `REDIS_PORT` | `6379` | Same for all four |
| `REDIS_PW` | the shared password (filled in below) | Read from a root-only file; never typed by hand |

Add the first two by hand, plus an empty `REDIS_PW=` line, to your app's `.env`
(your dev clone, e.g. `~/apps/fleet-portal/.env`). Also make sure `.env` is in
your `.gitignore`.

Then fill in the password without ever displaying it. Run on the server,
against your **dev clone's** `.env` (`~/apps/<app>/.env`). Never run it on
`/opt/apps/<app>/.env`: that copy (mode 640, `svc:docker`) is written only by
`build-release.sh`.

Use the helper `fill_redis_pw` from server runbook section 3.8 ("Filling a key
without displaying it"). Copy its definition from the runbook into your shell
(it is lost when the shell closes); find it with
`grep -n 'fill_redis_pw() (' /opt/apps/pg_manage_v2/docs/runbook/full_setup_3.0.md`.
It is not repeated here, so there is only one copy to keep right. Then:

```bash
fill_redis_pw ~/apps/fleet-portal/.env
```

Expect one line, `REDIS_PW in … matches /opt/resources/secrets/redis_auth.conf`.

- It stops unless the `.env` has exactly one `REDIS_PW=` line, and unless the
  secret file exists. Only root can read that file, which is why `sudo` is
  needed.
- It pipes the value from the secret file into the `.env`. The value never
  appears on your screen or on a command line, where other users could see
  it with `ps`.
- It checks that the line count did not change, sets the `.env` to mode 600
  (readable only by you), and compares the result with the secret file
  without printing either.

Check that it worked without printing the password. This counts filled-in
`REDIS_PW` lines and should print `1`:

```bash
grep -c '^REDIS_PW=.' ~/apps/fleet-portal/.env
```

Then **release the app** (`bash build-release.sh` in the clone), so that
`/opt/apps/<app>/.env` gets the value. Scheduled jobs and services run from the
release copy, so they fail with `NOAUTH` until the app is released; a
long-running service picks the value up only when its container restarts.
Never edit the release copy by hand.

## Step 3: Attach your container to `redis_net`

In your app's `docker-compose.yaml`, attach the service to the network and
declare that network as external, because the redis-admin project owns it:

```yaml
services:
  app:
    # ...
    environment:
      REDIS_HOST: ${REDIS_HOST}
      REDIS_PORT: "${REDIS_PORT}"
      REDIS_PW: ${REDIS_PW}
    networks:
      - redis_net
      - pg_net        # if the app also uses Postgres

networks:
  redis_net:
    external: true
    name: redis-admin_redis_net
  pg_net:
    external: true
```

`external: true` tells Compose to join an existing network rather than create
its own. Without it, your app gets a private network and can't see Redis.

## Step 4: Tell the server owner which `.env` files hold `REDIS_PW`

There is no password rotation tool in the fleet (server runbook 3.8). If the
shared password ever changes, every consumer's clone `.env` has to be refilled
(Step 2) and each app released; long-running services also need a restart. An
app nobody knows about breaks with `WRONGPASS` after the change.

So tell the server owner your app's clone `.env` path (its release copy,
`/opt/apps/<app>/.env`, follows from it) and whether the app is a cron job or a
long-running service.

The only list of consumer `.env` files today is the `ENVS` array inside
`scripts/activate_redis_auth.sh`. That script was the one-off auth rollout of
2026-08, not a rotation tool: it does not create a new password, and it writes
release `.env` files directly, against runbook 3.8's rule. It is under review
(server runbook D.4 and Appendix C.2 item 16), and where the consumer list
should live is an open question for the owner. Don't edit or run it.

## Step 5: Test the connection

Run on the server. This starts a throwaway `redis-cli` container on the same
network your app will use:

```bash
REDISCLI_AUTH="$(sudo awk '/^requirepass/{print $2}' /opt/resources/secrets/redis_auth.conf)" \
  docker run --rm -e REDISCLI_AUTH --network redis-admin_redis_net redis:7-alpine \
  redis-cli -h redis_dev-0-5 PING
```

`REDISCLI_AUTH` is the environment variable `redis-cli` reads its password
from. Passing it this way keeps the password out of the command line and your
screen. Expect `PONG`. If you get `NOAUTH` or `WRONGPASS`, see Troubleshooting
below.

## Step 6: Connect from Node.js

The apps on this server use [node-redis](https://github.com/redis/node-redis),
v4 or v5 (`npm install redis`); the example works on both. Use one shared
client:

```javascript
// redis.js
const { createClient } = require('redis');

const client = createClient({
  socket: {
    host: process.env.REDIS_HOST,
    port: Number(process.env.REDIS_PORT || 6379),
    connectTimeout: 5000,
    // node-redis retries forever by default, so an outage would hang the app; give up after 2 retries
    reconnectStrategy: (retries) =>
      retries >= 2 ? new Error(`Redis unreachable at ${process.env.REDIS_HOST}`) : Math.min((retries + 1) * 200, 1000),
  },
  password: process.env.REDIS_PW,
});

client.on('error', (err) => console.error('redis error:', err.message));

module.exports = client;
```

Then connect once at startup and prefix your keys:

```javascript
const redis = require('./redis');

await redis.connect();
await redis.set('fleet-portal:hello', 'world', { EX: 60 });   // expires in 60 s
console.log(await redis.get('fleet-portal:hello'));          // "world"
```

`EX` sets an expiry time. Use it for anything temporary (caches, sessions),
so keys don't pile up on a shared instance.

## Troubleshooting

| What you see | Cause | Fix |
| --- | --- | --- |
| `NOAUTH Authentication required` | The client sent no password | `REDIS_PW` is empty or isn't passed into the container (Steps 2 and 3) |
| `WRONGPASS invalid username-password pair` | Wrong or outdated password | Re-run Step 2 and release the app. If it happened after a password change, every consumer needs the same (Step 4) |
| `getaddrinfo ENOTFOUND redis_dev-0-5` | Container isn't on `redis_net` | Add the network to your compose file (Step 3) and recreate the container |
| `Connection timeout` / `ECONNREFUSED` | Wrong host or port, or the instance is down | Check `REDIS_HOST`; run `docker ps --filter name=redis` to see each instance's health |
| The app hangs at startup | node-redis retrying forever | Add `connectTimeout` and `reconnectStrategy` (Step 6) |

## Coming later: per-app Redis users

Redis supports separate users (ACLs), each limited to its own key prefix. That
would give every app its own password, like Postgres. It needs changes to all
four instances' configs and is planned separately. This guide will be updated
when it lands.
