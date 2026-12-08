# Using Redis from Your App: Developer Guide

For developers whose app runs on one of our servers (dev-acq-vm-1, acq-vm-2).
The administrator's version, with the setup steps an admin runs for you, is
[`app-redis-setup.md`](app-redis-setup.md).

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

Send the server owner your app's name and the server it will run on. They will:

1. Pick an instance for you (normally `redis_dev-0-5`, the spare).
2. Put three settings in your app's `.env` on the server:

   | Setting | Example | Notes |
   | --- | --- | --- |
   | `REDIS_HOST` | `redis_dev-0-5` | The instance's container name. Use the name, not an IP |
   | `REDIS_PORT` | `6379` | Same for every instance |
   | `REDIS_PW` | *(filled in by the admin)* | The shared password. Never commit it, print it, or log it |

3. Add your app to the list that gets the new password whenever it's rotated.
   If you skip this, your app breaks with `WRONGPASS` after the next rotation.

Make sure `.env` is in your `.gitignore`.

**Use exactly `REDIS_PW` for the password.** Password rotation
(`scripts/activate_redis_auth.sh` in redis-admin) rewrites the line that
starts with `REDIS_PW=` in every `.env` on its list. Nothing else gets the new
password:

- Write it as a plain `REDIS_PW=...` line at the start of the line: no
  `export`, no leading spaces, one line only. Don't rename it
  (`REDIS_PASSWORD`, `REDIS_AUTH`). With any other name, rotation appends a
  new `REDIS_PW` line your app never reads, and the app fails with
  `WRONGPASS`.
- Read it in code from `process.env.REDIS_PW`, as the example below does. In
  `docker-compose.yaml`, pass it through under the same name.
- A container reads `.env` only when it starts. Jobs started by cron pick up
  the new password on their next run. A long-running service (one started
  with `docker compose up -d`) needs a restart after a rotation, so tell the
  admin your app is one.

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

We use [node-redis](https://github.com/redis/node-redis) v4:

```bash
npm install redis@4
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
  `session:123`.
- **Give temporary data an expiry** (`EX` seconds) so caches and sessions don't
  pile up.
- **Never run `FLUSHDB`, `FLUSHALL`, `KEYS *` or `CONFIG`.** The first two wipe
  every app's data. `KEYS *` can stall the instance for everyone. If you need
  to list your keys, use `SCAN` with `MATCH yourapp:*`.
- **Never log the password** or the full connection options object.

## Working on your laptop

The server's Redis isn't reachable from your machine, so run a local one:

```bash
docker run --rm -d --name redis-local -p 6379:6379 redis:7-alpine
```

Then use a local `.env` with `REDIS_HOST=localhost`, `REDIS_PORT=6379` and an
empty `REDIS_PW=`. The code above works unchanged. Stop it with
`docker stop redis-local`.

## Troubleshooting

| What you see | Likely cause | What to do |
| --- | --- | --- |
| `getaddrinfo ENOTFOUND redis_dev-0-5` | Container isn't on the Redis network | Add `redis_net` to your compose file and recreate the container |
| `NOAUTH Authentication required` | No password reached the app | `REDIS_PW` is empty in `.env`, or isn't passed in `environment:` |
| `WRONGPASS invalid username-password pair` | Password is wrong or out of date | Ask an admin to refill `REDIS_PW` and add your app to the rotation list |
| `Connection timeout` / `ECONNREFUSED` | Wrong host or port, or the instance is down | Check `REDIS_HOST`, then ask an admin |
| App hangs at startup | Client retrying forever | Use the `connectTimeout` and `reconnectStrategy` settings above |
