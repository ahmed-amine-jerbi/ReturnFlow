# returnflow-api

The ReturnFlow REST API for returns and claims: JWT auth with roles, PostgreSQL through EF Core, a background worker that sends each claim to the AI service, the decision policy, and the KPI endpoint.

This README covers the API on its own. To run the whole stack, use the compose file one folder up.

## Run it alone

```bash
docker compose up -d db                      # PostgreSQL only, on port 5432
dotnet run --project src/ReturnFlow.Api      # http://localhost:5080, docs at /scalar
dotnet test                                  # unit + integration tests (integration needs Docker)
```

Without the AI service, new claims just go to an agent. Start `returnflow-ai` on port 8000 to see automatic decisions.

CI also runs `dotnet format ReturnFlow.slnx --verify-no-changes` and `dotnet build ReturnFlow.slnx -c Release`, which treats analyzer warnings as errors.

## Roles and demo users

Roles are `Customer`, `Agent`, `Manager` and `Admin`. In Development, when demo mode is on or a seed password is set, the API creates `customer@`, `agent@`, `manager@` and `admin@returnflow.local`, all with that password (`ChangeMe123!` by default). Demo mode also adds sample data.

## Endpoints

| Method | Route | Who | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | anyone | Create a customer account |
| POST | `/api/auth/login` | anyone | Get a JWT |
| GET | `/api/config` | anyone | Demo mode info for the login page |
| POST | `/api/returns` | Customer | Create a return (order reference, purchase date, reason) |
| GET | `/api/returns` | any logged-in user | Own returns (customer) or all (staff) |
| GET | `/api/returns/{id}` | owner or staff | One return with its claims |
| POST | `/api/returns/{id}/claims` | Customer (owner) | File a claim; analysis runs in the background |
| GET | `/api/claims` | Agent, Manager, Admin | Claims with context; filter by `status` or `processing` |
| GET | `/api/claims/{id}` | owner or staff | One claim with AI insight and decision history |
| POST | `/api/claims/{id}/request-review` | owner or staff | Ask a person to review an automatic decision |
| PATCH | `/api/claims/{id}/decision` | Agent, Manager, Admin | Approve or reject |
| GET | `/api/stats?range=d1\|d7\|lifetime` | Manager, Admin | KPIs with previous-period comparison |
| GET | `/health` | anyone | Health check |

## How it's put together

The claim's state rules live in `Domain/ReturnClaim.cs`. The policy can only decide a claim while it's being analyzed, and an agent only once it's waiting for one (routed there by the policy, or sent back for review). A review reopens an automatically decided claim and keeps the full decision history. I limited agents to claims that are waiting for them because it removes the race between an agent and the worker at the source.

Two writes to the same claim can't overwrite each other: `ReturnClaim.Version` maps to PostgreSQL's `xmin`, so the agent gets a 409 and the worker drops its stale result.

`Services/DecisionPolicy.cs` is pure code with unit tests. The AI advises, this decides. `Workers/ClaimWorker.cs` reads from an in-memory queue so filing a claim never waits for the AI, and on startup it picks up claims that were still being analyzed. `Services/StatsService.cs` computes the D1, D7 and lifetime KPIs plus the previous period.

## Configuration

`Policy:*` thresholds, `Ai:BaseUrl`, `Jwt:*`, `Seed:DemoData`, `Seed:Password`, and `Cors:Origins` (only needed when the web app is served from another origin). Put secrets in environment variables or `dotnet user-secrets`. Outside Development the API refuses to start unless `Jwt:Key` is your own secret of at least 32 bytes.

## Database

The schema comes from EF Core migrations in `src/ReturnFlow.Api/Data/Migrations`, applied at startup. After changing the model, add a new migration rather than editing an applied one:

```bash
dotnet tool restore
dotnet ef migrations add <Name> --project src/ReturnFlow.Api --output-dir Data/Migrations -- --environment Development
```

New rows and their audit entries are saved in one transaction (`AppDbContext.AddWithAuditAsync`), so there's no claim without its audit row.

## Tests

- `tests/ReturnFlow.Tests`: unit tests for the decision policy and the claim's state rules.
- `tests/ReturnFlow.IntegrationTests`: the real API against PostgreSQL in a throwaway container (Testcontainers). They cover migrations, the agent-decision rules, concurrency conflicts, audit rows, the AI-down fallback and ownership checks.
