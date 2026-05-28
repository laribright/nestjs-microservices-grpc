# auth-profile

PNPM workspace (apps + libs) for a small NestJS microservices setup:

- `apps/api-gateway`: API gateway service
- `apps/auth-service`: auth service
- `apps/profile-service`: profile service
- `libs/shared`: shared library code

`docker-compose.yml` provides a local Redis instance.

## Prerequisites

- Node.js
- pnpm
- Docker (optional, for Redis)

## Install

```bash
pnpm install
```

## Run infrastructure (Redis)

```bash
docker compose up -d
```

## Run services (dev)

In separate terminals:

```bash
pnpm run gateway
```

```bash
pnpm run auth
```

```bash
pnpm run profile
```

## Repo layout

```text
apps/
  api-gateway/
  auth-service/
  profile-service/
libs/
  shared/
```

