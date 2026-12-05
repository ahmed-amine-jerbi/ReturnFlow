# returnflow-ai

The claim analysis service for ReturnFlow. `POST /analyze` takes a claim (description, amount) and the customer's history, and returns:

- a category: `damaged` (arrived damaged), `defective`, `wrong_item`, `missing_parts`, `not_as_described`, `late_delivery`, `not_delivered`, `change_of_mind`, `customer_damage` (damaged by the customer after delivery), `other`, or `unreadable`
- a confidence, i.e. the probability that the category is right
- a risk score from 0 to 1, with human-readable reasons

`unreadable` doesn't come from the classifier. It's a rule in `app/readability.py` for descriptions with no recognizable English, French or German word, like "asdfgh".

The service never decides anything. The API's policy turns this into approve, reject or send to an agent.

## Run

```bash
python -m venv .venv && . .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
python -m app.train        # trains on synthetic data, writes models/model.joblib and models/metrics.json
pytest
uvicorn app.main:app --port 8000
```

If there's no trained model yet, the service trains one when it starts. The Docker image trains at build time instead. Docs are at http://localhost:8000/docs, and `GET /model-info` returns the training metrics.

Lint and format checks (CI runs both): `ruff check .` and `ruff format --check .`

## Models

The text classifier is TF-IDF on words (1-2 grams) plus letter fragments (2-5 characters, so typos still match), into a logistic regression. It's trained on claims generated from hand-written phrases in `app/synthetic.py`.

The risk model is standardized features into a logistic regression. I used it because each feature's contribution can be turned straight into a reason. Its labels come from a hidden rule plus noise, so its metrics only show the pipeline works.

`python -m app.train` writes three measurements to `models/metrics.json`:

| Set | What it is | Used for |
|---|---|---|
| `syntheticHoldout` | Generated claims from phrases held out of training | Choosing the confidence thresholds |
| `dev` | 150 of the 300 realistic claims in `data/eval_claims.jsonl`, written separately from the training phrases | Choosing the regularization and studying mistakes, so it's optimistic |
| `test` | The other 150, never used for any choice | The number to quote: 82% correct, 54% confident, 97.5% correct when confident |

I tuned on one half and report the other because tuning on what you report inflates it. The catch is that the test half has now been looked at, so if I change the training data because of its mistakes, it becomes optimistic too and the next round needs a new test set. None of this should be relied on until the generated data is replaced with real labelled claims.

## Safety

The classifier only maps claim text to a label, so instructions written in a claim are just text. The response has no decision field for them to influence. Both are covered by tests in `tests/test_api.py`.
