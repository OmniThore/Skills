# Docker standards

*Based on the [Compose Specification](https://github.com/compose-spec/compose-spec), [Docker build best practices](https://docs.docker.com/build/building/best-practices/), and the [Haufe-Lexware Docker style guide](https://github.com/Haufe-Lexware/docker-style-guide).*

Full templates (dev stacks, production stack, database/cache services, health checks, hardening, multi-file setups): `docker-compose-examples.md`.

## Tooling

| Purpose | Tool |
|---|---|
| Validate Compose | `docker compose config -q` (also catches schema errors) |
| Format/lint Compose | `yamllint`, docker-compose-linter; `compose_format` is optional |
| Lint Dockerfiles | `hadolint` |
| Test | container smoke tests in CI (start the stack, hit the health endpoint) |

## Compose rules

- File: `compose.yaml` at the repo root; 2-space indent; document markers `---` / `...` if the project uses them. Omit the obsolete top-level `version:` key.
- Service order: most important first. Field order: image/build, container config, ports, volumes, environment, networks, depends_on, runtime, health/security, resource limits.
- Environment: `${VAR:-default}` with a committed `.env.example`; `.env` for development only; Docker secrets (or the platform's secret store) for production.
- Keep development and production configuration separate (base file plus override files), never mixed in one file.

## Dockerfile rules

- Pin base images to a specific version tag (digest for high-assurance builds); never `latest`.
- Multi-stage builds: build tooling in one stage, a minimal runtime image in the last.
- Run as a non-root user (`USER`); copy only what is needed and keep a `.dockerignore`.
- Order layers from least to most frequently changed so the build cache works; combine `apt-get update && install` in one `RUN` and clean the cache.
- Add a `HEALTHCHECK` (or define it in Compose) so orchestration can tell "running" from "ready".

## Anti-patterns

Hardcoded secrets, `latest` tags in production, running as root, no health checks, no resource limits, dev and prod config mixed in one file.