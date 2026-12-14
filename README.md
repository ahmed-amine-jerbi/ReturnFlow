# ReturnFlow

A returns and claims app for online shops: a model reads each claim, rules written in plain C# decide it, and a support agent takes over when the rules say so or the customer asks.

![A late laptop claim is rejected by the policy, the customer asks for a review, and an agent approves it](docs/images/returnflow-preview.webp)

https://github.com/user-attachments/assets/7480df8e-65ae-45c9-bf25-664234be6468

## The problem

A shop that sells online receives return claims every day: the item arrived broken, or it never arrived. A support agent reads each claim and decides whether to refund it.

Clear cases get the same answer every time, yet they wait in the same queue as the hard ones. The customer waits for a person to become free. Agents spend their time on claims that need no judgment. The manager cannot see how much of the workload that is, or how long customers wait.

ReturnFlow settles the clear claims automatically and sends the rest to an agent, with the reason shown. It is a portfolio project. It has no real users and runs on generated data, so I report test and evaluation results below and no business results.

## What it does

### Customer

A customer files a return with an order reference, purchase date, description and amount. The claim is analyzed in the background and the page updates when the decision arrives. Each claim has a timeline: filed, analyzed, decided, and by whom. If the decision was automatic, the customer can ask for a person to look again.

<p>
  <img alt="The new return form filled in for a 14-inch laptop: order reference, purchase date, the description 'The hinge snapped the second time I opened the lid' and an amount of 349." src="docs/images/returnflow-new-return.png" width="49%">
  <img alt="The customer's view of the same laptop claim: a timeline from automatic rejection (bought 44 days ago, outside the 30-day window) to the review request and the agent's approval, then how the AI saw it." src="docs/images/returnflow-customer-claim.png" width="49%">
</p>

### Agent

An agent sees only the claims that need a person: those the policy routed to the queue and those a customer sent back for review. Each claim shows the AI's category, confidence, risk score and reasons, plus the sentence explaining why it was routed. The agent approves or rejects with a comment for the customer.

<p>
  <img alt="The agent's review queue with seven claims waiting. The last one is the laptop claim, tagged 'Customer asked for review'." src="docs/images/returnflow-review-queue.png" width="49%">
  <img alt="The agent's decision panel for a backpack claim: AI category Defective at 96% confidence, risk 20 out of 100, the routing reason, a comment box, and Reject and Approve buttons." src="docs/images/returnflow-agent-decision.png" width="49%">
</p>

### Manager

A manager gets KPIs for the last 24 hours (D1), the last 7 days (D7) and all time, each compared with the period before: claims processed, automation rate, decisions by policy and by agents, review requests, approval rate and amount, time to decision, and backlog.

![The manager's KPI page for the last 7 days: a written recap and tiles for claims processed, automation rate, review requests and time to decision. The figures come from seeded demo data.](docs/images/returnflow-kpis.png)

The app is in English, French and German, and installs on a phone as a PWA.

## Architecture

Three services and a database, started together by Docker Compose. Only nginx is published, on port 8080.

```mermaid
flowchart LR
    B["Browser<br/>React PWA"] --> N["nginx :8080<br/>serves the web build"]
    N -->|"/api"| C["Controllers<br/>JWT auth, roles"]

    subgraph API["ASP.NET Core API (one process)"]
        C -->|"claim id"| Q["ClaimQueue<br/>in-memory channel"]
        Q --> W["ClaimWorker"]
        W --> P["DecisionPolicy"]
    end

    C --> DB[("PostgreSQL 16")]
    W -->|"POST /analyze"| AI["FastAPI AI service<br/>scikit-learn"]
    W -->|"decision + audit row"| DB
```

How one claim moves through it:

```mermaid
flowchart LR
    C["Customer files claim"] --> Q["Queue"]
    Q --> AI["AI service: category,<br/>confidence, risk, reasons"]
    AI --> P{"Decision policy<br/>plain C#"}
    P -->|"outside return window, unreadable,<br/>or not covered and AI sure"| R["Auto-reject"]
    P -->|"covered, AI sure, low risk,<br/>amount within limit"| A["Auto-approve"]
    P -->|"AI unsure or down, risky, large,<br/>unclear, or spot-check"| H["Agent queue"]
    R -. "customer asks for review" .-> H
    A -. "customer asks for review" .-> H
    H --> D["Agent decides"]
```

| Part | Folder | Stack |
|---|---|---|
| Web and mobile app | [`returnflow-web`](returnflow-web) | React 19, TypeScript 7, Vite 8, Tailwind 4, TanStack Query 5, Recharts 3 |
| REST API, policy, KPIs, worker | [`returnflow-api`](returnflow-api) | C# on .NET 10, ASP.NET Core, EF Core, JWT |
| Claim analysis | [`returnflow-ai`](returnflow-ai) | Python 3.12, FastAPI, scikit-learn |
| Database | | PostgreSQL 16 |
| Delivery | | Docker Compose, nginx, GitHub Actions |

[docs/TECH_CHOICES.md](docs/TECH_CHOICES.md) explains why I picked each part and what it costs. The same process is modelled in BPMN 2.0 in [docs/bpmn/returns-process.bpmn](docs/bpmn/returns-process.bpmn) ([image](docs/bpmn/returns-process.svg)).

## Technical challenges

### 1. A model should not decide refunds on its own

A classifier is wrong some of the time, and a wrong answer here either costs the shop money or denies a customer a refund.

The AI service only describes a claim: one of ten categories, its confidence, a risk score and reasons. Its response has no decision field. The decision is made by [`DecisionPolicy.cs`](returnflow-api/src/ReturnFlow.Api/Services/DecisionPolicy.cs), about 70 lines of C# with no I/O. It checks the return window first, then coverage, confidence, amount and risk, and returns a route with a sentence explaining it. When the AI service is down or times out (10 seconds), [`AiClient.cs`](returnflow-api/src/ReturnFlow.Api/Services/AiClient.cs) returns nothing and the claim goes to an agent. Coverage lists and limits are configuration in [`appsettings.json`](returnflow-api/src/ReturnFlow.Api/appsettings.json): 30-day window, 600 maximum amount, 0.35 maximum risk, and a 5% random spot-check of would-be approvals.

### 2. Choosing confidence thresholds without flattering the numbers

A threshold tuned on the same claims I report accuracy on would look better than it is.

[`train.py`](returnflow-ai/app/train.py) uses three separate sets. It trains a second model without a quarter of the training phrases, then picks the lowest confidence at which automatic decisions on those unseen phrases are at least 97% correct (98% for rejections). That gave 0.59 to approve and 0.61 to reject. The code never lets rejecting be easier than approving, because a wrong rejection costs a customer more than an extra review does. The 300 realistic claims in [`eval_claims.jsonl`](returnflow-ai/data/eval_claims.jsonl) are split in half: one half chose the regularization strength, the other half was used for no choice and is the one I quote.

### 3. Filing a claim must not wait for the model

Calling the AI service inside the HTTP request would make the customer wait for it and fail when it is down.

Filing saves the claim and puts its id on [`ClaimQueue.cs`](returnflow-api/src/ReturnFlow.Api/Services/ClaimQueue.cs), a `Channel<int>` in the API process. [`ClaimWorker.cs`](returnflow-api/src/ReturnFlow.Api/Workers/ClaimWorker.cs), a `BackgroundService`, reads the queue and runs [`ClaimProcessor.cs`](returnflow-api/src/ReturnFlow.Api/Services/ClaimProcessor.cs). The queue is lost on restart, so on startup the worker re-queues every claim still in the `Analyzing` state. The web app polls every 2.5 seconds while a claim is being analyzed.

### 4. An agent and the worker can write the same claim

In the first version staff could decide any open claim, so an agent's decision could race the worker's automatic one. Review requests add a third writer.

I fixed it in two places. The state rules in [`ReturnClaim.cs`](returnflow-api/src/ReturnFlow.Api/Domain/ReturnClaim.cs) allow the policy to decide only a claim in `Analyzing`, an agent only a claim waiting for one, and a review request only on an automatic decision. A review reopens the claim and keeps every earlier decision. For the writes that still overlap, the claim's version is mapped to PostgreSQL's `xmin` column in [`AppDbContext.cs`](returnflow-api/src/ReturnFlow.Api/Data/AppDbContext.cs): the second write fails, the agent gets a 409, and the worker drops its stale result. New rows are saved in the same transaction as their audit entry.

### 5. Customer text is untrusted input

Customers type anything, including keyboard mashing and sentences addressed to the model.

Instructions inside a claim have nothing to act on, since the classifier only maps text to a label. Descriptions with no recognizable English, French or German word are caught by a rule in [`readability.py`](returnflow-ai/app/readability.py) and rejected with "The description does not say what is wrong". Vague but real text such as "refund please" still reaches an agent. The typo search in that rule is bounded so that a long nonsense word cannot slow the service down.

## Testing

### What is tested where

| Level | What it covers | Where |
|---|---|---|
| Unit (xUnit) | Every policy rule and its boundary values, and the claim's state rules | [`ReturnFlow.Tests`](returnflow-api/tests/ReturnFlow.Tests) |
| Integration (xUnit, Testcontainers) | The real API against PostgreSQL in a throwaway container: migrations, filing with its audit row, the AI-down fallback, refused agent decisions, concurrency conflicts, ownership checks | [`ReturnFlow.IntegrationTests`](returnflow-api/tests/ReturnFlow.IntegrationTests) |
| AI service (pytest) | The HTTP contract, classification of typical claims, risk reasons, instructions in claim text, unreadable text, and that the response carries no decision | [`test_api.py`](returnflow-ai/tests/test_api.py) |
| Static checks | .NET analyzers with warnings as errors and `dotnet format`; `ruff`; Biome and the TypeScript build | [`ci.yml`](.github/workflows/ci.yml) |

The web app has no automated tests. It is linted, type-checked and built.

### Results

| Suite | Result | Source |
|---|---|---|
| API unit tests | 31 passed, 0 failed | Run locally on 2026-12-14, same count in CI |
| API integration tests | 8 passed, 0 failed | CI only (they need Docker) |
| AI service tests | 28 passed, 0 failed | Run locally on 2026-12-14, same count in CI |
| Web lint and build | Pass | Run locally on 2026-12-14, and in CI |

The CI figures come from the latest GitHub Actions run on `main` (2026-12-05, commit `f6008db`). Its four jobs passed: API, AI service, web, and a Docker build of the whole stack.

### How the model was evaluated

I had no real claims, so the classifier is trained on claims generated from hand-written phrases. To get a number that means something, I measured it on 300 realistic claims written separately from those phrases. Retraining with `python -m app.train` reproduces [`metrics.json`](returnflow-ai/models/metrics.json) exactly. I checked that on 2026-12-14.

| On the 150 test claims used for no tuning choice | Result |
|---|---|
| Classified correctly | 82% (123 of 150) |
| Confident enough for an automatic decision | 54% (81 of 150) |
| Correct among those 81 | 97.5% (79 of 81) |

The two confident mistakes are "My son threw the tablet across the room and the screen is broken", read as arrived damaged, and "Impulse buy, regret it", read as customer damage. Every mistake on the test half is listed in `metrics.json`.

Read these figures with three limits in mind. The 54% is the share the classifier is confident about. The policy then removes claims that are too large, too risky or picked for a spot-check, so the automation rate in use would be lower. The evaluation claims are realistic, but I wrote them and they are not real customer data. The risk model's labels come from a hidden rule plus noise, so its scores (ROC AUC 0.78 on generated data) show that the pipeline works and nothing more.

## Run it

There is no hosted instance. The whole stack starts locally with Docker Desktop and one command:

```bash
docker compose up --build
```

Open http://localhost:8080 and tap Customer, Agent or Manager on the login page. The demo accounts are `customer@`, `agent@`, `manager@` and `admin@returnflow.local`, with the password `ChangeMe123!` unless you set `DEMO_PASSWORD` in `.env` (copy [`.env.example`](.env.example)). API docs are at http://localhost:8080/scalar. To open the app on a phone, see [docs/PHONE_ACCESS.md](docs/PHONE_ACCESS.md).

A five-minute demo:

1. As the customer, tap *New return* and describe a clear problem ("The screen arrived cracked", amount 60). The claim is approved automatically, unless it lands in the 5% spot-check and goes to an agent.
2. File another claim with a purchase date 45 days ago. The return-window rule rejects it. Open it and tap *Ask for a human review*.
3. Sign in as the agent. The review queue now has that claim, with the AI's category, risk score and reasons. Approve or reject it with a comment.
4. Sign in as the manager, open *KPIs* and switch between D1, D7 and Lifetime.

To run each service without Docker, see [returnflow-api/README.md](returnflow-api/README.md), [returnflow-ai/README.md](returnflow-ai/README.md) and [returnflow-web/README.md](returnflow-web/README.md). Set `Policy:AutomationEnabled` to `false` and every claim goes to an agent.

## Limits and what I would do next

- Replace the generated training data with real labelled claims, then re-evaluate and re-tune the thresholds. Nothing here should be relied on before that.
- The classifier works on wording. It misses indirect phrasing and very short messages. A model that understands meaning would automate more claims at the same accuracy, at a cost per claim. That is an open question in [docs/CONTEXT.md](docs/CONTEXT.md).
- The customer types in the purchase date and amount. A real shop would read them from its order system using the order reference.
- The queue is in memory, which is enough for one instance. Scaling out needs a broker such as RabbitMQ or Redis streams, and migrations would move from startup to a deployment step.
- The web app has no tests, claims take no photos, and the PWA has no offline support.

## License

MIT, see [LICENSE](LICENSE).
