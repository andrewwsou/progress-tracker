# ProgressArc

[![CI](https://github.com/andrewwsou/progress-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewwsou/progress-tracker/actions/workflows/ci.yml)
[![CodeQL](https://github.com/andrewwsou/progress-tracker/actions/workflows/codeql.yml/badge.svg)](https://github.com/andrewwsou/progress-tracker/actions/workflows/codeql.yml)

ProgressArc is a full-stack habit tracker. You check off daily or weekly habits, build streaks, earn
XP, unlock achievements, and get a short summary of your week.

The backend is two Spring Boot services. The API saves a completion and responds right away, and a
worker picks it up from an SQS queue and works out the reward. The browser updates on its own when
the reward is ready.

![The ProgressArc dashboard: habits with streaks and XP, an overview, the weekly summary, and achievements](docs/dashboard.png)

## Tech stack

- Backend: Java 17, Spring Boot 4, Spring Security, Hibernate, PostgreSQL, Flyway, AWS SQS
- Frontend: React 19, TypeScript, Vite
- Infrastructure: Docker Compose, Terraform, AWS Lambda, EventBridge, CloudWatch
- Testing and monitoring: JUnit, Testcontainers, Vitest, k6, GitHub Actions, Prometheus, Grafana

## Features

- Daily and weekly habits with goals, streaks, XP, and achievements
- Days and weeks that follow each user's own time zone
- Live updates in the browser using PostgreSQL LISTEN/NOTIFY and server-sent events
- JWT sign-in with login rate limiting, and sign-out that revokes tokens on every device
- Weekly summaries, with optional Claude API support and a daily usage cap
- A Grafana dashboard for the worker's throughput, latency, and errors

## Architecture

```mermaid
flowchart LR
    UI["React client"] -->|"REST + JWT"| API["API<br/>Spring Boot"]
    API -->|"completion + outbox event,<br/>one transaction"| DB[("PostgreSQL")]
    API -->|"relay publishes events"| Q[["SQS<br/>+ dead-letter queue"]]
    Q -->|"long poll"| W["Worker<br/>Spring Boot, 8 threads"]
    W -->|"reward, exactly once:<br/>XP, streak, achievements"| DB
    W -.->|"weekly summaries, opt-in"| LLM["Claude API"]
    DB -.->|"NOTIFY on commit"| API
    API -.->|"server-sent events"| UI
    EB["EventBridge + Lambda"] -->|"hourly streak reset,<br/>weekly summary requests"| API
```

The completion and its queue event are saved in the same database transaction, so an event isn't
lost if the queue is down. The worker keeps track of the events it has handled, so a message that
arrives twice is only rewarded once.

| Folder | What's in it |
|---|---|
| `backend/progresstracker` | REST API |
| `backend/progress-worker` | Queue worker and weekly summaries |
| `frontend` | React app |
| `infra` | Terraform, Lambda functions, and monitoring config |
| `load` | k6 load tests |

## Getting started

You need Docker, and Node 22.13+ or 24+ for the frontend.

```bash
docker compose up --build --wait
cd frontend && npm install && npm run dev
```

The app runs at http://localhost:5173 and the API at http://localhost:8080, with API docs at
http://localhost:8080/swagger-ui.html. The local stack uses ElasticMQ in place of SQS, so you don't
need an AWS account.

To start it with the Grafana dashboard at http://localhost:3000:

```bash
docker compose --profile monitoring up --build --wait
```

[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) covers running each service on its own.

## Tests

```bash
(cd backend/progresstracker && ./mvnw verify)
(cd backend/progress-worker && ../progresstracker/mvnw verify)
(cd frontend && npm test)
```

The backend integration tests run against real PostgreSQL and an SQS-compatible queue in Docker.
GitHub Actions runs all of the tests on every pull request.

## Load testing

The k6 scripts in `load` put the full stack under load and then check the database for missing or
duplicate rewards. Results from a laptop:

| Test | Result |
|---|---|
| 8,000 requests for the same habit | All succeeded, with one completion recorded |
| Worker killed and queue frozen during load | No failed requests, no lost or duplicate rewards |
| Worker with 1 thread vs 8 | 204 to 685 events per second |
| Reward calculation for a 365-day streak | 77.6 ms down to 6.0 ms |
| Resetting 20,000 expired streaks | 5.1 s down to 0.2 s |

The full numbers are in [load/RESULTS.md](load/RESULTS.md).

## Documentation

- [Design notes](docs/DESIGN.md)
- [Test coverage](docs/TESTING.md)
- [Development setup](docs/DEVELOPMENT.md)
- [Load tests](load/README.md)
