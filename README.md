# auth-profile

PNPM workspace (apps + libs) for a small NestJS microservices setup:

- `apps/api-gateway`: API gateway service
- `apps/auth-service`: auth service
- `apps/profile-service`: profile service
- `libs/shared`: shared library code

`docker-compose.yml` provides a local Redis instance.

## Social links

- YouTube: https://youtube.com/@codewithlari
- LinkedIn: https://www.linkedin.com/in/laribright/
- X (Twitter): https://x.com/bright_alaribe
- Work with me (Upwork): https://www.upwork.com/freelancers/~016c7cd93faaf92ad2

## Prerequisites

- Node.js
- pnpm
- Docker (optional, for Redis)

## Setup

Create local env files from the templates:

```bash
cp apps/api-gateway/.env.example apps/api-gateway/.env
cp apps/auth-service/.env.example apps/auth-service/.env
cp apps/profile-service/.env.example apps/profile-service/.env
```

Then edit the `.env` files as needed (e.g. `DATABASE_URL`, `JWT_SECRET`).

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

