# ReturnFlow

Returns and claims management where the AI advises, plain-code rules decide, and a person steps in when asked.

A customer files a claim. A Python service analyzes it in a few seconds (category, risk, reasons), then a policy written in C# either settles it automatically or sends it to an agent. Customers can always ask for a human review, and managers get KPIs for D1, D7 and lifetime.

![A late laptop claim is rejected by the policy, the customer asks for a review, and an agent approves it](docs/images/returnflow-preview.webp)

https://github.com/user-attachments/assets/7480df8e-65ae-45c9-bf25-664234be6468

| Part | Folder | Stack |
|---|---|---|
| Web and mobile app (installable PWA) | `returnflow-web` | React, TypeScript, Vite, Tailwind, TanStack Query, Recharts |
| REST API, policy, KPIs, background worker | `returnflow-api` | C# / .NET 10, ASP.NET Core, EF Core, PostgreSQL, JWT |
| AI claim analysis | `returnflow-ai` | Python, FastAPI, scikit-learn |

## Quick start

You only need Docker Desktop.

```bash
docker compose up --build
```

Open http://localhost:8080 and tap Customer, Agent or Manager on the login page to sign in as a demo user. API docs are at http://localhost:8080/scalar. To open the app on a phone, see [docs/PHONE_ACCESS.md](docs/PHONE_ACCESS.md).

### A five-minute demo

1. As the customer, tap *New return* and describe a clear problem ("The screen arrived cracked", amount 60). The claim is analyzed and approved automatically within seconds.
2. File another claim with a purchase date 45 days ago. The return-window rule rejects it. Open it and tap *Ask for a human review*.
3. Sign in as the agent. The review queue now has that claim, with the AI's risk score and reasons. Approve or reject it with a comment.
4. Sign in as the manager, open *KPIs* and switch between D1, D7 and Lifetime. The recap covers automation rate, AI vs human decisions, review requests, speed and backlog.

## How a claim flows

```mermaid
flowchart LR
    C[Customer files claim] --> Q[Queue]
    Q --> AI[AI service: category, risk, reasons]
    AI --> P{Decision policy<br/>plain code}
    P -->|outside return window, or<br/>not covered and AI sure| R[Auto-reject]
    P -->|covered, AI sure, low risk,<br/>amount within limit| A[Auto-approve]
    P -->|AI unsure, risky, large,<br/>unclear, or spot-check| H[Agent queue]
    R -. customer asks for review .-> H
    A -. customer asks for review .-> H
    H --> D[Agent decides]
```

The AI only describes a claim: one of ten categories, how sure it is, a risk score and reasons. The decision belongs to `DecisionPolicy.cs`, which is deterministic and unit-tested. I didn't want the model making decisions that move money: the rules should be readable by someone who doesn't do ML, and they should still behave when the model is wrong or offline.

- Covered categories (arrived damaged, defective, wrong item, missing parts, not as described, late, not delivered, change of mind) are approved when the AI is sure, the risk is low and the amount is within the limit.
- Damage the customer caused isn't covered, so it's rejected, but only when the AI is sure. Rejecting needs more confidence than approving (0.61 vs 0.59), since a wrong rejection costs a customer more than an extra review does.
- A description with no readable words in English, French or German (keyboard mashing, random letters) is rejected as "The description does not say what is wrong". Vague but real text like "refund please" still goes to an agent.
- Everything else goes to an agent: an unsure AI, risky or large claims, the `other` category, and a 5% random spot-check of would-be approvals (`SpotCheckRate`) to keep measuring the AI.
- If the AI service is down, claims go to an agent instead of failing.
- Customer text is treated as untrusted data. The model maps it to a label and never follows instructions inside it.
- Everything is written to an audit log.

Coverage lists and thresholds live in `appsettings.json` under `Policy`.

<p>
  <img alt="An agent's decision panel for an escalated claim: the AI's category, confidence and risk score, the reason it was routed to a person, a comment box, and Reject and Approve." src="docs/images/returnflow-agent-decision.png" width="49%">
  <img alt="The customer's view of a laptop claim: its timeline from automatic rejection to the review request and the agent's approval, and how the AI saw it." src="docs/images/returnflow-customer-claim.png" width="49%">
</p>

### BPMN model

The same process, with the rules in the same order as `DecisionPolicy.cs`, is modelled in BPMN 2.0 in [docs/bpmn/returns-process.bpmn](docs/bpmn/returns-process.bpmn). Open it in [Camunda Modeler](https://camunda.com/download/modeler/) or at [demo.bpmn.io](https://demo.bpmn.io).

![BPMN model of the returns process: customer, API, AI service and agent lanes](docs/bpmn/returns-process.svg)

The image is an older export: its policy note still shows the first thresholds (amount over 150, confidence under 0.70) and lacks the not-covered and unreadable rejections. The `.bpmn` file is current.

## KPIs

`GET /api/stats?range=d1|d7|lifetime` (managers and admins). D1 and D7 are compared with the period of the same length just before.

| KPI | Meaning |
|---|---|
| Claims processed | Decisions made in the period (a claim sent back for review counts twice) |
| Automation rate | Share of decisions made with no human involved |
| Decided by AI + policy / by agents | The split between automatic and human decisions |
| Human reviews requested | Times a customer or staff member asked for a person |
| Approval rate, approved amount | Outcomes of the decisions |
| Time to decision | Average from filing to decision, automatic vs human |
| Backlog | Claims waiting for an agent or for the AI right now |

![The manager's KPI page: a written recap of the last 7 days and tiles for claims processed, automation rate and time to decision](docs/images/returnflow-kpis.png)

## The AI model, honestly

I had no real claims to train on, so the model is trained on synthetic data. That lets the pipeline run end to end, but take the numbers below with that in mind. `returnflow-ai/models/metrics.json` is written at build time and served at `GET /model-info` on the AI service.

The category classifier (word and letter-fragment features, logistic regression) is trained on generated claims. It's measured on 300 realistic claims written separately, without access to the training phrases (`returnflow-ai/data/eval_claims.jsonl`). Half were used for tuning, and the other half was scored once at the end:

| On the 150 untouched test claims | Result |
|---|---|
| Classified correctly | 82% |
| Confident enough to decide automatically | 54% |
| Correct among those automatic decisions | 97.5% |

The rest go to an agent. The confidence thresholds (0.59 to approve, 0.61 to reject) were picked on held-out generated claims so that automatic decisions stay about 97% correct.

It struggles with indirect wording ("my son threw it", "impulse buy, regret it"), vague messages and very short ones. A model that understands meaning rather than wording would automate more; that's an open question in `docs/CONTEXT.md`.

The risk model is a logistic regression whose per-feature contributions become the reasons. Its labels come from a hidden rule plus noise, so its metrics only show the pipeline works. Auto-approval needs a risk of 0.35 or less, and `metrics.json` reports risk precision and recall at that limit.

Before any real use, the synthetic data has to be replaced with real labelled claims, then everything re-evaluated and the policy thresholds re-tuned.

## Configuration

| Setting | Where | Default |
|---|---|---|
| `Policy:*` (window, amount limit, risk limit, approve and reject confidence, spot-check, coverage lists, on/off switch) | `appsettings.json` | 30 days, 600, 0.35, 0.59 / 0.61, 5%, `customer_damage` not covered, on |
| `Ai:BaseUrl` | env `Ai__BaseUrl` | `http://ai:8000/` in Docker |
| `JWT_KEY`, `DEMO_MODE`, `DEMO_PASSWORD` | `.env` (copy `.env.example`) | demo values |

Set `Policy:AutomationEnabled` to `false` and every claim goes to an agent.

## Development without Docker

```bash
# database only
docker compose -f returnflow-api/docker-compose.yml up -d db

# AI service (trains the model on first start if there isn't one)
cd returnflow-ai && python -m venv .venv && . .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt && pytest && uvicorn app.main:app --port 8000

# API (new terminal): http://localhost:5080, docs at /scalar
cd returnflow-api && dotnet test && dotnet run --project src/ReturnFlow.Api   # integration tests need Docker

# Web (new terminal): http://localhost:5173, forwards /api to the API
cd returnflow-web && npm install && npm run dev
```

On Windows, once the AI `.venv` and `npm install` are done, `.\start-all.ps1` starts the database, AI, API and web app in separate windows. `.\start-all.ps1 -Share` builds the web app and opens a Cloudflare quick tunnel instead (needs `cloudflared`).

CI also lints and checks formatting: `dotnet format` and a Release build with warnings as errors for the API, `ruff check` and `ruff format --check` for the AI service, `npx biome ci .` for the web app.

## Known limits

- The customer types in the purchase date and amount. A real shop would read them from its order system using the order reference, and send the claim to an agent when the order can't be found.
- The queue between API and AI is in memory. That's enough for one instance (pending claims are picked up again from the database on restart), but scaling out would need RabbitMQ or Redis streams.
- Migrations are applied at startup, which is fine for one instance. With several, apply them as a deployment step instead (`dotnet ef database update` or a migration bundle).
- No photo upload on claims and no push notifications yet.
- The PWA is installable but has no offline support, and phones need HTTPS to install it.

[docs/TECH_CHOICES.md](docs/TECH_CHOICES.md) explains why I picked this stack.

## License

MIT, see [LICENSE](LICENSE).
