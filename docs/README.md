# Engineering context

## About this repository

This repository implements RavenDB deduplication storage for the NServiceBus Gateway.

- `src/` — implementation and tests
- `.github/workflows/` — CI pipelines

## Start here

- [Component documentation](https://docs.particular.net/nservicebus/gateway/ravendb/) — configure RavenDB storage for Gateway deduplication
- [Repository README](../README.md) — repository overview and contributor entry points
- [Contributing](../CONTRIBUTING.md) — contribution process

## Decisions and rationale

- [Architecture and design decisions](decisions/)

### Decisions recorded in pull requests

- Use an inclusive minimum RavenDB.Client version to allow consumers to use newer compatible clients — [#726](https://github.com/Particular/NServiceBus.Gateway.RavenDB/pull/726)

Keep this index current when a canonical source is added, replaced, or retired; link, do not copy.
