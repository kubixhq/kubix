<div align="center">

<img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="License" />
<img src="https://img.shields.io/badge/status-early%20development-orange.svg" alt="Status" />
<img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome" />

# Kubix

**Backend observability for developers who don't want to guess.**

One command. All services running.

[Getting Started](#getting-started) · [Repositories](#repositories) · [Contributing](#contributing)

</div>

---

## The problem

You change an API endpoint. You don't know which services call it.
You deploy a migration. You don't know what it broke.
You have a slow query. You don't know why.

Most teams use 3–4 separate tools to answer these questions — and none of them talk to each other.

## What Kubix does

Kubix connects three pieces of your backend into one view:

| Module | What it shows |
|--------|--------------|
| **Schema** | Live ERD, migration history, diff between versions |
| **API Catalog** | Which service calls which, breaking change risk |
| **DB Performance** | Slow queries, unused indexes, visual EXPLAIN |

---

## Getting started

**Requirements:** Docker, Docker Compose, PostgreSQL

```bash
git clone https://github.com/kubixhq/kubix.git
cd kubix
cp .env.example .env
```

Edit `.env` with your database credentials:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=your_database
DB_USER=your_user
DB_PASSWORD=your_password
```

Then run:

```bash
docker compose up
```

Open `http://localhost:3000` — all services are running.

| Service | URL |
|---------|-----|
| Dashboard | http://localhost:3000 |
| Schema API | http://localhost:8080 |
| Catalog API | http://localhost:8082 |
| DB Perf API | http://localhost:8081 |

---

## Repositories

| Repository | Description | Language |
|------------|-------------|----------|
| [`kubix`](https://github.com/kubixhq/kubix) | This repo — umbrella, docker-compose | — |
| [`kubix-schema`](https://github.com/kubixhq/kubix-schema) | ERD, migration history, schema diff | Go |
| [`kubix-catalog`](https://github.com/kubixhq/kubix-catalog) | API catalog, dependency graph, breaking changes | Go |
| [`kubix-dbperf`](https://github.com/kubixhq/kubix-dbperf) | Slow queries, index analysis, EXPLAIN | Go |
| [`kubix-dashboard`](https://github.com/kubixhq/kubix-dashboard) | Web dashboard | React |
| [`kubix-docs`](https://github.com/kubixhq/kubix-docs) | Documentation | — |

---

## Architecture

```
                    ┌─────────────────────┐
                    │   kubix-dashboard   │
                    │   localhost:3000    │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
  ┌───────────────┐   ┌───────────────┐   ┌───────────────┐
  │ kubix-schema  │   │ kubix-catalog │   │ kubix-dbperf  │
  │  :8080        │   │  :8082        │   │  :8081        │
  └───────┬───────┘   └───────┬───────┘   └───────┬───────┘
          │                   │                   │
          └───────────────────┴───────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │    PostgreSQL     │
                    └───────────────────┘
```

Kubix runs entirely in your infrastructure. No data leaves your environment.

---

## Supported databases

| Database | Status |
|----------|--------|
| PostgreSQL | ✅ |
| MySQL | 🔜 |
| MongoDB | 🔜 |

## Supported migration tools

| Tool | Status |
|------|--------|
| Flyway | ✅ |
| Liquibase | ✅ |
| Prisma | ✅ |
| Raw SQL | 🔜 |

---

## Contributing

Kubix is in early development and contributions are very welcome.

Each service has its own repository and `CONTRIBUTING.md`. To contribute:

1. Pick a repository from the list above
2. Read its `CONTRIBUTING.md`
3. Look for issues tagged [`good first issue`](https://github.com/search?q=org%3Akubixhq+label%3A%22good+first+issue%22&type=issues)

For bugs or feature requests that span multiple services, open an issue here in the umbrella repo.

---

## License

Apache 2.0 — see [LICENSE](./LICENSE) for details.

---

<div align="center">
Built in public by <a href="https://github.com/kubixhq">kubixhq</a>
</div>