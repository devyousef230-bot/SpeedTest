# Cloudflare Workers deployment

The existing Worker entry point is `worker.js`.

## Config included

- Wrangler deploys `worker.js`.
- `TRAFFIC_QUOTA` binds to the exported `TrafficQuota` Durable Object.
- Migration `v1` provisions it as a SQLite-backed Durable Object.
- `MAX_DIALS` and `MAX_TRAFFIC_GB` are non-secret variables.

## Account setup

```sh
npm install
npx wrangler login
npx wrangler whoami
```

Verify that Wrangler is authenticated to the intended Cloudflare account.

## Required secrets

Generate a new proxy secret locally:

```sh
openssl rand -hex 16
npx wrangler secret put SECRET
```

Paste the generated 32-character hexadecimal value when prompted. The Worker accepts 32 hexadecimal characters or `dd` followed by 32 hexadecimal characters. Never use the built-in default secret in production.

Set a long, random dashboard path:

```sh
npx wrangler secret put ADMIN
```

Paste a private path segment without a leading slash. The dashboard URL is `https://<worker-subdomain>.workers.dev/<ADMIN-value>`.

The ADMIN path is not a substitute for authentication. Restrict dashboard access at the Cloudflare edge (for example with an Access policy) before exposing it publicly.

The code gives `PROXY_SECRET` precedence over `SECRET`. Use `SECRET` for standard setup; do not set both unless intentionally configuring key rotation.

## Optional global traffic cap

The current Worker has a single deployment-wide traffic counter, not per-user quotas. To enable it, set `MAX_TRAFFIC_GB` to a positive value in `wrangler.jsonc`; default `0` disables the cap. `MAX_DIALS` defaults to 45.

## Deploy

```sh
npm run deploy:dry-run
npm run deploy
```

Wrangler applies the declared Durable Object migration during deployment. No manual dashboard migration is needed for this configuration. Future class/storage migrations must use new migration tags.

## Verify

1. Confirm the Worker deployment in Cloudflare.
2. Confirm the `TRAFFIC_QUOTA` binding exists.
3. Confirm the `TrafficQuota` migration completed.
4. Open the configured dashboard path.
5. Confirm the dashboard no longer warns that ADMIN or SECRET is missing/default.

## Current implementation limits

This config deploys the current Worker as-is. Its `TrafficQuota` class uses one global counter keyed by `worker-global-traffic-quota`. It does not implement per-user credentials, per-user traffic limits, request-count quotas, or a multi-user admin API. Those require application code changes.

The Deployer Bot source and Cloudflare credential workflow have not yet been added/reviewed, so automated Bot deployment is not claimed as implemented. Store any future Cloudflare API token only as a protected secret with least-privilege permissions.
