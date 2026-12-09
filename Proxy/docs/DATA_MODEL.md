# Data Model

Status: proposed schema; not yet implemented.

All IDs are opaque random identifiers. Timestamps are UTC Unix milliseconds unless the implementation standardizes on ISO-8601.

## users

| Field | Type | Notes |
|---|---|---|
| id | TEXT | Primary key; immutable |
| name | TEXT | Required display name |
| credential_hash | BLOB/TEXT | Hash of high-entropy random credential; unique |
| status | TEXT | `active`, `disabled`, or `revoked` |
| created_at | INTEGER | Creation time |
| updated_at | INTEGER | Last update |
| credential_version | INTEGER | Increment on credential rotation |

The raw credential is never persisted. It is returned only once to the administrator at creation or rotation.

## quota_state

| Field | Type | Notes |
|---|---|---|
| user_id | TEXT | Primary/foreign key |
| traffic_limit_bytes | INTEGER | Maximum billable payload bytes |
| traffic_used_bytes | INTEGER | Accounted payload bytes |
| request_limit | INTEGER | Maximum authenticated logical sessions |
| requests_used | INTEGER | Successfully reserved session starts |
| version | INTEGER | Optimistic version / audit aid |
| updated_at | INTEGER | Last update |

Limits are non-negative integers. Define an explicit product maximum to avoid integer overflow and unreasonable configuration.

## usage_events

| Field | Type | Notes |
|---|---|---|
| id | TEXT | Event ID |
| user_id | TEXT | Tenant |
| session_id | TEXT | Logical proxy session |
| event_type | TEXT | `session_reserved`, `bytes_accounted`, `session_rejected`, `quota_exhausted`, etc. |
| bytes_in | INTEGER | Non-negative |
| bytes_out | INTEGER | Non-negative |
| request_delta | INTEGER | Normally 0 or 1 |
| idempotency_key | TEXT | Unique accounting batch key where applicable |
| created_at | INTEGER | Event time |

Use bounded retention/aggregation so event storage cannot grow without limit. Aggregate counters remain authoritative for quota decisions; events support audit and diagnostics.

## admin_audit

| Field | Type | Notes |
|---|---|---|
| id | TEXT | Event ID |
| actor | TEXT | Admin identity / service actor |
| action | TEXT | User create/update/reset/revoke, deploy action |
| target_user_id | TEXT | Nullable for global actions |
| metadata_json | TEXT | Redacted, validated metadata; no secrets |
| created_at | INTEGER | Event time |

## Accounting invariants

1. A session reservation increments `requests_used` at most once.
2. A reservation is accepted only if the user is active and `requests_used < request_limit`.
3. Byte accounting is based on bytes observed by the Worker, not client claims.
4. Every byte batch has an idempotency key; replaying it does not increment usage twice.
5. The quota coordinator serializes reservations and byte accounting for a user.
6. A byte batch that would exceed the remaining quota is clipped to the remaining allowance; forwarding stops and the session closes at the limit.
7. Lowering a quota below current usage immediately blocks new sessions and further payload forwarding.
8. Manual reset is an atomic operation that resets selected counters and emits an audit event. It does not silently change configured limits.
9. Deleting a user revokes the credential first; physical deletion/retention cleanup follows the documented retention policy.
