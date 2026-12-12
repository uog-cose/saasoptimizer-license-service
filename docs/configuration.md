# Development License Service Configuration

The service is a non-production fixture. `memory` is the default storage mode;
use PostgreSQL only when testing activation survival across process restart.
Never use production License Keys or customer data with this service.

## Environment variables

| Variable | Default | Meaning |
| --- | --- | --- |
| `LICENSE_SERVICE_ADDR` | `:55154` | HTTP listen address |
| `LICENSE_SERVICE_TOKEN` | empty | Development bearer token; required when authentication is enabled |
| `LICENSE_SERVICE_REQUIRE_AUTH` | `true` | Require bearer authentication for License operations |
| `LICENSE_SERVICE_SCENARIO` | `allow` | `allow`, `deny`, `expired`, `revoked`, `quota_exceeded`, `unavailable`, `timeout`, or `protocol_mismatch` |
| `LICENSE_SERVICE_DELAY` | `2s` | Delay used by the timeout scenario |
| `LICENSE_SERVICE_FAULT_STATUS` | `503` | HTTP status for unavailable scenarios |
| `LICENSE_SERVICE_LICENSE_ID` | `dev-license-001` | Fixture License identifier |
| `LICENSE_SERVICE_PRODUCT_ID` | `saasoptimizer` | Fixture product identifier |
| `LICENSE_SERVICE_ENTITLEMENTS` | built-in default set | Comma-separated capability IDs; explicitly empty grants no optimizer; append `=false` to deny one |
| `LICENSE_SERVICE_STORAGE_MODE` | `memory` | `memory` or `postgres` activation storage |
| `LICENSE_SERVICE_POSTGRES_URL` | empty | PostgreSQL DSN required in `postgres` mode |
| `LICENSE_SERVICE_KEY_PROTECTION_SECRET` | empty | At least 16 bytes; protects persisted key references |

Successful grants always contain an `entitlements` array. `[]` means no
optimizer access; missing or `null` is an invalid provider response.
Validation and activation require Server-provided Client and Machine IDs.
`max_concurrent` is not a simulation batch or parallel-job limit.

The public `/v1/health` endpoint is for service health checks. `GET /metrics`
exposes bounded operation/outcome categories and does not include bearer
tokens, License Keys, request IDs, or identity values. JSONL logs are the
request-level diagnostic source.

## Container example

The image runs as an unprivileged user and defaults to ephemeral memory state.
To test durable activation, provide PostgreSQL and the protection secret:

```sh
docker build -t saasoptimizer-license-service:dev .
docker run --rm --name saasoptimizer-license-service \
  -e LICENSE_SERVICE_TOKEN=development-token \
  -e LICENSE_SERVICE_STORAGE_MODE=postgres \
  -e LICENSE_SERVICE_POSTGRES_URL='postgres://user:password@host:5432/license_service?sslmode=disable' \
  -e LICENSE_SERVICE_KEY_PROTECTION_SECRET='development-protection-secret' \
  -p 55154:55154 \
  saasoptimizer-license-service:dev
```

With Podman, replace `docker` with `podman`. This fixture does not require
privileged container features.
