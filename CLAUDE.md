# Currency Rates

## Project

REST service that mirrors official exchange rates of the National Bank of Poland (NBP) into its own PostgreSQL database and serves them through its own API. The project practices an end-to-end backend cycle in .NET: API, relational database, tests, Docker, CI/CD, documentation.

## Language

All repository content (code, comments, commits, issues, PRs, docs) is in English.

## Stack

- .NET: latest LTS available in the installed SDK (check `dotnet --list-sdks`; ask the maintainer if unsure)
- ASP.NET Core Minimal API with endpoint groups; OpenAPI generated from code
- PostgreSQL; EF Core (Npgsql) for writes and migrations; Dapper for report queries only
- xUnit + Moq; integration tests run against a real PostgreSQL
- Typed `HttpClient` with retry behind `INbpClient`; `BackgroundService` for the daily sync
- Docker (multi-stage Dockerfile), docker-compose (api + postgres)
- GitHub Actions for CI/CD, GitHub Container Registry for the image
- Keep the architecture simple. No extra patterns, libraries or tools without asking.

## Commands

- Build: `dotnet build`
- Test: `dotnet test`
- Run locally with database: `docker compose up`

## Data source (NBP Web API, https://api.nbp.pl/en.html)

- Use exchange rate table A (published on working days), JSON format.
- Queries exist for a whole table or one currency: latest, today, on a date, date range, last N.
- Weekends and holidays have no publication; the API then returns no data.
- Rate limits are not verified: the client must be polite (store what was downloaded, no repeated downloads, retries with backoff).

## API

- `GET /rates/{currency}?date=YYYY-MM-DD`: rate on a date; if there was no publication that day, return the latest earlier rate with its effective date
- `GET /rates/{currency}/history?from=&to=`
- `GET /convert?from=&to=&amount=&date=`
- `GET /rates/{currency}/stats?from=&to=`: min, max, average, change (Dapper)
- Status codes: 400 invalid input or range, 404 unknown currency or no data

## Domain rules

- Money and rates are `decimal`, never `double`. Rounding is defined and documented.
- Unique key: (currency, effective date). Loading is idempotent (upsert), repeated sync creates no duplicates.
- The NBP client is always behind `INbpClient`; tests never call the network.
- Sync events and errors are logged in a structured way.

## Milestones

0. Repository setup: base files, project documentation, `main` branch protection
1. Skeleton: API, database, migrations, Dockerfile, docker-compose, CI (build and tests, status badge)
2. NBP sync: client, background job, history load, tests with a fake client, PostgreSQL service container in CI
3. Conversion and reports (Dapper), edge cases (weekends, future dates, unknown currency)
4. CD: Docker image build, publish to GHCR from `main`
5. Optional, decided later

## Workflow and conventions

@docs/workflow.md
@docs/conventions.md

## Documentation

- README: purpose, stack, run with `docker compose up`, request examples, how to run tests, CI badge, and one short line saying the project was built with Claude Code assistance
- `docs/architecture.md`: short, with a Mermaid diagram
- `docs/adr/`: short records (context, decision, consequences)
- `docs/workflow.md`: issue, PR and merge process, Definition of done
- `docs/conventions.md`: types, branches, commit messages and PR titles, test naming
- No wiki, no CHANGELOG

## Rules for Claude

- Start with a plan and wait for approval before writing code. Work on one issue at a time, in small steps.
- Explain decisions briefly; offer alternatives when a choice matters. Ask instead of guessing.
- Do not add scope, dependencies or tools that are not listed here without asking.
- Never commit secrets or personal data. Use only own code and public information.
