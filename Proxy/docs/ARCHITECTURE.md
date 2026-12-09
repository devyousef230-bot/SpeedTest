# Peperouny — Multi-user Proxy Architecture

Status: **Architecture proposal only**. This branch documents the target design; it does not implement or deploy a Worker, create Cloudflare resources, or run migrations.

## Product decisions

- Each user has a stable internal ID, display name, independent credential, enabled/disabled state, traffic quota, and request quota.
- Exhausted quota blocks new proxy sessions/requests. Existing sessions are not forcibly interrupted by default; the data-plane must enforce a byte budget on active sessions so they cannot continue consuming unlimited traffic. When the remaining budget reaches zero, close that session cleanly.
- Quota resets are **manual only**. An administrator explicitly resets counters or changes limits.
- A “request” means one newly authenticated logical proxy session/connection, not each protocol frame or packet. Retries that create a new authenticated session count as a new request.
- No per-user Cloudflare Worker is created. Users are logical tenants on a shared Worker, isolated by credential and quota. This avoids deployment/resource explosion while still giving each user a dedicated proxy credential and accounting record.
- Admin UI is dark with neon-blue accents, full-width layout, and no outer page margin.

## System boundaries

```text
Admin Browser
    | HTTPS + admin session
    v
Admin API (Worker)
    | authenticated management operations
    v
Control Plane ---- Durable Object / SQLite
    |                  | users, credentials, quotas,
    |                  | counters, audit events
    |
Proxy Client
    | user credential
    v
Worker Proxy Entry
    | authenticate user
    | check status and quota
    v
Quota / Session Coordinator
    | reserve request unit atomically
    | account bytes in both directions
    v
Existing Proxy Transport / Upstream
```

The existing proxy protocol and transport implementation must be preserved after source inspection. The architecture is intentionally transport-agnostic until the actual Worker source is available.

## Components

### 1. Admin UI

- User list with status, traffic used/limit, requests used/limit.
- Create user; show the generated credential once.
- Edit name and quota limits.
- Enable/disable user.
- Manual reset of usage counters.
- Revoke/rotate a user's credential.
- Usage details and audit history.
- Never store the administrator secret in browser source or expose it in client-side configuration.

### 2. Admin API

Management endpoints are served by the Worker and require administrator authentication on every request. Use a constant-time comparison for a high-entropy secret or a properly managed authenticated admin session. Apply origin/CSRF protections if cookie sessions are used, validate all inputs, and rate-limit sensitive operations.

Proposed routes:

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/users` | Create user and issue credential |
| GET | `/api/users` | List users (never return credential hashes) |
| GET | `/api/users/:id` | Read user details |
| PATCH | `/api/users/:id` | Update name, status, or limits |
| DELETE | `/api/users/:id` | Revoke/delete user |
| POST | `/api/users/:id/reset` | Manually reset usage counters |
| POST | `/api/users/:id/rotate-token` | Revoke old credential and issue a new one |
| GET | `/api/users/:id/usage` | Read usage and history |
| GET | `/api/stats` | Aggregate system statistics |

Responses must not include stored credential hashes. A newly generated raw credential is returned only once at creation/rotation time.

### 3. Proxy data plane

For each new logical session:

1. Extract the credential using the existing protocol's supported authentication mechanism.
2. Resolve the credential to a user without exposing whether a specific user ID exists.
3. Reject unknown, revoked, or disabled credentials.
4. Atomically reserve one request unit, subject to the user's request limit.
5. Establish the existing proxy transport.
6. Count actual payload bytes in both directions at the data-plane boundary.
7. Atomically account usage in bounded batches; never trust client-reported byte counts.
8. Stop forwarding and close the session when the traffic budget is exhausted.

Count payload bytes consistently. Document whether protocol framing, TLS overhead, and retransmissions are included; the initial target is application payload bytes observed by the Worker. Avoid double-counting the same bytes across retries or both read/write wrappers.

### 4. Persistence and concurrency

Use Cloudflare Durable Objects with SQLite-backed storage as the initial persistence target, subject to confirming the account/runtime support and the existing deployer's capabilities.

The quota coordinator is the consistency boundary. All reservations and usage updates for one user must be serialized or otherwise atomic. A plain read-then-write sequence in independent Worker requests is not sufficient because parallel sessions can overspend a quota.

A practical first design is one Durable Object per user (deterministic ID derived from the internal user ID), with:
- user state and limits;
- request reservations;
- byte counters;
- usage aggregation;
- idempotency keys for retried accounting batches.

A separate registry/control-plane object may index users and support listing/search. Do not put all high-volume byte updates through a single global object.

If a per-user object is not suitable after profiling, preserve the same atomic accounting contract while changing the storage topology.

## Data model

See [DATA_MODEL.md](DATA_MODEL.md).

## Deployment

See [DEPLOYER_CONTRACT.md](DEPLOYER_CONTRACT.md). Deployments and Durable Object migrations must be automated by the Deployer Bot. No manual dashboard migration step is part of the target workflow.

## Security requirements

- Store only a cryptographic hash of each user credential; use a high-entropy random token.
- Compare secrets safely and never log raw credentials.
- Admin authentication is separate from proxy-user authentication.
- Revoke credentials immediately when a user is disabled, deleted, or rotated.
- Validate quota values as non-negative bounded integers; define units explicitly.
- Use least-privilege Cloudflare API credentials in the deployer.
- Keep secrets in encrypted deployment secrets, never committed to Git.
- Add audit events for user creation, edits, resets, revocation, and deploy operations.
- Return generic authentication failures to proxy clients.
- Define retention and deletion behavior for usage logs before production.

## Observability

Track at minimum:
- active sessions;
- successful and rejected session starts by reason;
- bytes in/out and total per user;
- quota exhaustion events;
- accounting/storage errors;
- deploy version and health-check result.

Do not log credentials, authorization headers, or proxied payload contents.

## Non-goals for this architecture change

- No changes to the existing proxy protocol until its source is reviewed.
- No automatic user-specific Worker deployment.
- No automatic quota reset.
- No production deployment or Cloudflare resource creation in this documentation-only stage.

## Implementation gates

Implementation may begin only after the actual Worker source and Deployer Bot source/configuration are present and reviewed. Then:
1. map the current proxy handshake and byte-forwarding boundary;
2. confirm Cloudflare bindings and migration support in the deployer;
3. implement storage and accounting behind tested interfaces;
4. add the admin API and UI without breaking existing proxy behavior;
5. run concurrency, quota-boundary, credential-revocation, and deployment tests;
6. deploy to a staging environment and verify rollback before production.
