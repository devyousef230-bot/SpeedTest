# Deployer Bot Contract

Status: target integration contract. The Deployer Bot source has not yet been reviewed, so these are requirements, not claims about current capabilities.

## Required inputs

The deployer must obtain from a trusted deployment configuration:
- Worker source/build artifact and version;
- Cloudflare account and target environment identifiers;
- Worker name and route/custom-domain configuration, if applicable;
- Durable Object binding name and class name;
- migration tag and migration operation;
- encrypted secrets and non-secret variables;
- compatibility date and required compatibility flags.

Secrets must be supplied through the deployer's secure secret mechanism. Never commit tokens, account credentials, admin secrets, or per-user proxy credentials.

## Automated deployment sequence

1. Validate repository, environment, configuration, and required permissions.
2. Build and run static checks/tests.
3. Inspect the currently deployed version and current Durable Object migration state.
4. Generate a deterministic deployment plan.
5. Apply required Durable Object namespace/binding and migration changes through the supported Cloudflare deployment API or Wrangler workflow.
6. Deploy the Worker version with the required binding and variables.
7. Run health checks and a non-destructive storage read/write check.
8. Verify proxy compatibility and admin API availability.
9. Mark the deployment successful only after checks pass.
10. On failure, stop rollout and execute the defined rollback procedure. Do not attempt an unsafe reverse migration automatically.

## Migration safety

- Migrations must be versioned and idempotent where possible.
- Prefer additive, backward-compatible schema changes.
- Never delete or rename persisted fields in the same rollout that first stops reading them.
- Record migration tag, deployment ID, commit SHA, environment, and result.
- Prevent two deploy jobs from applying migrations concurrently.
- If the Cloudflare API does not support a safe rollback, rollback means redeploying the prior compatible Worker while retaining forward-compatible storage. Document this explicitly.
- Production deploys require a successful staging deploy using the same migration plan.

## Required deployer interface

The exact interface must be adapted after source review. Conceptually the deployer should expose:
- `plan`: validate and show intended Worker/binding/migration changes;
- `apply`: perform deployment and migration automatically;
- `status`: report deployed version, binding state, migration tag, and health;
- `rollback`: redeploy a prior compatible Worker version without destructive schema reversal.

## Acceptance criteria

- No manual Cloudflare dashboard migration step.
- A clean deployment from the repository can provision/update required bindings and apply migrations.
- Re-running the same deployment does not duplicate or corrupt resources.
- Failed migration or health check prevents promotion to production.
- Secrets never appear in logs or Git history.
- Deployment output includes the commit SHA, environment, migration tag, and health result.

## Current limitation

The repository currently contains only its README at the time this contract was drafted. The actual Deployer Bot source/configuration is not present, so its current API, capabilities, and required changes cannot yet be determined. Do not claim automated migrations are implemented until that source is reviewed and an end-to-end deployment test passes.
