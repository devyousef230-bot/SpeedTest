# Proxy-peperouny

## Cloudflare deployment

The existing Worker entry point is `worker.js`. Wrangler configuration is in [`wrangler.jsonc`](wrangler.jsonc).

Quick start:

```sh
npm install
npx wrangler login
npx wrangler secret put SECRET
npx wrangler secret put ADMIN
npm run deploy:dry-run
npm run deploy
```

See [Cloudflare deployment instructions](docs/DEPLOY_CLOUDFLARE.md) for secret setup, Durable Object migration, and verification.

## Architecture

- [System architecture](docs/ARCHITECTURE.md)
- [Data model and quota invariants](docs/DATA_MODEL.md)
- [Deployer Bot integration contract](docs/DEPLOYER_CONTRACT.md)

The architecture documents describe the intended multi-user design. The current Worker still implements a deployment-wide traffic quota; per-user quota enforcement and the multi-user admin API are not implemented yet.
