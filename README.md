# SaasOptimizer Development License Service

A deterministic, standalone License Service fixture for development and CI.
It implements the versioned v1 HTTP/JSON contract used when Server explicitly
selects the remote License Provider.

The internal-beta License authority is the Server-owned PostgreSQL registry;
the versioned Server bundle excludes this fixture. See the [License
architecture](https://github.com/uog-cose/saasoptimizer-docs-architecture/blob/dev/modules/license.md)
for the active beta boundary.

## Start locally

```sh
GOWORK=off go test ./...
LICENSE_SERVICE_TOKEN=development-token GOWORK=off go run ./cmd/license-service
```

The fixture supports deterministic allow, denial, expiry, revocation, quota,
outage, timeout, and protocol-mismatch scenarios. It must never receive
production License Keys or customer data.

## Component references

- [Service boundary](docs/boundary.md)
- [Configuration and container settings](docs/configuration.md)
- [Testing and scenario matrix](docs/testing.md)
- Local workflow and CI rules: [AGENTS.md](AGENTS.md), [CI.md](CI.md)
