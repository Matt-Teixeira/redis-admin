# Using Redis from Your App: Developer Guide

For developers whose app runs on one of our fleet servers (today dev-acq-vm-1;
staging-acq-vm-1 once it is built). Every server runs the same four Redis
instances under the same names. The administrator's version, with the setup
steps an admin runs for you, is [`app-redis-setup.md`](app-redis-setup.md).

## The short version

- **No personal login.** Redis has no per-developer or per-app users. Every
  app uses the same shared password, which an admin puts in your app's `.env`
  for you. You never type it, see it, or share it.
- **Only on the server.** Redis is reachable only from containers running on
  the same server. You can't connect from your laptop, DBeaver-style tools, or
  Azure App Service. For laptop development, run your own Redis (see *Working
  on your laptop*).
- **Shared instances.** Other apps' live data sits next to yours. Prefix every
  key with your app's name, and never run commands that touch keys that aren't
  yours.

## What to ask an admin for

Send the server owner your app's name, the server it will run on, and whether
it is a cron job or a long-running service. The owner picks the instance. The
setup steps are in [`app-redis-setup.md`](app-redis-setup.md); any
administrator with `sudo` and `docker` on that server can run them. (Open
question, 2026-12-22: who the server owner is for Redis requests is not yet
written down here.) Between them they will:

1. Pick an instance for you. Until now that has usually been `redis_dev-0-5`,
   the spare; its future is an open question, so the owner confirms it.
2. Put three settings in your app's `.env` on the server:

   | Setting | Example | Notes |
   | --- | --- | --- |
   | `REDIS_HOST` | `redis_dev-0-5` | The instance's container name. Use the name, not an IP |
   | `REDIS_PORT` | `6379` | Same for every instance |
   | `REDIS_PW` | *(filled in by the admin)* | The shared password. Never commit it, print it, or log it |

3. Note which `.env` files hold your `REDIS_PW` (your clone and its release
   copy). There is no automatic password rotation: if the password changes,
   the owner refills those files and releases your app. An app nobody knows
   about breaks with `WRONGPASS` after the change.

Make sure `.env` is in your `.gitignore`.

**Use exactly `REDIS_PW` for the password.** The admin's fill step
(`fill_redis_pw`, server runbook 3.8) rewrites the one line that starts with
`REDIS_PW=` and refuses to run unless there is exactly one:

- Write it as a plain `REDIS_PW=...` line at the start of the line: no
  `export`, no leading spaces, one line only. Don't rename it
  (`REDIS_PASSWORD`, `REDIS_AUTH`): the fill step stops, and nobody else
  knows where your password lives.
- Read it in code from `process.env.REDIS_PW`, as the example below does. In
  `docker-compose.yaml`, pass it through under the same name.
- Scheduled jobs and services run from the release copy
  (`/opt/apps/<app>/.env`), which changes only when the app is released, and
  a container reads `.env` only when it starts. After a password change, cron
  jobs pick up the new value on their first run after the release. A
  long-running service (one started with `docker compose up -d`) also needs
  a restart, so tell the admin your app is one.

## Join the Redis network in `docker-compose.yaml`

Your container has to be on the Redis Docker network, or it can't see Redis.
Add this to your compose file:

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
      - pg_net        # only if the app also uses Postgres

networks:
  redis_net:
    external: true
    name: redis-admin_redis_net
  pg_net:
    external: true
```

`external: true` joins the network that already exists on the server instead of
creating a new, empty one.

## Connect from Node.js

We use [node-redis](https://github.com/redis/node-redis), v4 or v5; the
example below works on both:

```bash
npm install redis
```

Create one shared client for the whole app:

```javascript
// redis.js
const { createClient } = require('redis');

const client = createClient({
  socket: {
    host: process.env.REDIS_HOST,
    port: Number(process.env.REDIS_PORT || 6379),
    connectTimeout: 5000,
    // node-redis retries forever by default, which hangs the app during an outage; stop after 2 retries
    reconnectStrategy: (retries) =>
      retries >= 2 ? new Error(`Redis unreachable at ${process.env.REDIS_HOST}`) : Math.min((retries + 1) * 200, 1000),
  },
  password: process.env.REDIS_PW,
});

client.on('error', (err) => console.error('redis error:', err.message));

module.exports = client;
```

Connect once at startup, then use it:

```javascript
const redis = require('./redis');

await redis.connect();
await redis.set('fleet-portal:hello', 'world', { EX: 60 });   // expires in 60 s
console.log(await redis.get('fleet-portal:hello'));          // "world"
```

## Rules for shared instances

- **Prefix every key** with your app's name: `fleet-portal:session:123`, not
  `session:123`. The job apps (on `redis_dev-0-4`; on staging-acq-vm-1,
  `redis-STAGING`, owner 2026-12-22) predate this rule and use unprefixed
  keys (`ip:queue`, `online:queue`, `<system>.logcurrent.log`). Never write
  those names.
- **Give temporary data an expiry** (`EX` seconds) so caches and sessions don't
  pile up.
- **Never run `FLUSHDB`, `FLUSHALL`, `KEYS *` or `CONFIG`.** The first two wipe
  every app's data. `KEYS *` can stall the instance for everyone. If you need
  to list your keys, use `SCAN` with `MATCH yourapp:*`.
- **Never log the password** or the full connection options object.

## Working on your laptop

The server's Redis isn't reachable from your machine, so run a local one.
**On your laptop only, never on a server:** it has no password, and the fleet
rule is that no Redis port is published on a server.

```bash
docker run --rm -d --name redis-local -p 127.0.0.1:6379:6379 redis:7-alpine
```

Then use a local `.env` with `REDIS_HOST=localhost`, `REDIS_PORT=6379` and an
empty `REDIS_PW=`. The code above works unchanged. Stop it with
`docker stop redis-local`.

## Troubleshooting

| What you see | Likely cause | What to do |
| --- | --- | --- |
| `getaddrinfo ENOTFOUND redis_dev-0-5` | Container isn't on the Redis network | Add `redis_net` to your compose file and recreate the container |
| `NOAUTH Authentication required` | No password reached the app | `REDIS_PW` is empty in `.env`, or isn't passed in `environment:` |
| `WRONGPASS invalid username-password pair` | Password is wrong or out of date | Ask an admin to refill `REDIS_PW` and release your app |
| `Connection timeout` / `ECONNREFUSED` | Wrong host or port, or the instance is down | Check `REDIS_HOST`, then ask an admin |
| App hangs at startup | Client retrying forever | Use the `connectTimeout` and `reconnectStrategy` settings above |
