![Second Look - Pre-Trade Risk Check](assets/cover.png)

# Second Look – Pre-Trade Risk Check

An AI agent that checks a self-directed investor's trade against their profile, goals and ESG values before it goes through, and explains any red flag.

Portfolio: [alexkyoya.github.io](https://alexkyoya.github.io)

## The problem
Self-directed investors can place trades that clash with their own goals, such as putting all their cash into one stock. Second Look gives them a second look before the order is placed. Simulation only: fictional clients, no real orders, not investment advice.

## Team & my role
- PolyFinances Datathon 2026, AlphaForge AI challenge (National Bank × AWS): 3rd place out of 78 teams.
- Team of 4: Alex Zhao, Ariane Nguyen, Daniel Puente, Oliver Zhou.
- My role: team captain. I set the strategy, organized the team and built the AI agent.
- Oliver Zhou made the video.

## What we built
1. A deterministic rule engine rates every trade green, yellow or red against the investor's limits, goals and ESG values.
2. On a red trade, three specialist agents (profile, financial data, news) and a coordinator on Amazon Bedrock explain why, with dated evidence.
3. A bilingual conversational agent talks the decision through with the investor. The verdict always comes from the rule engine: code overwrites anything the model says about it.
4. Bedrock Guardrails on input and output; deployed on AWS Lambda and S3, with every tool call logged.

## Results
- Ranking: 3rd out of 78 teams.
- Rule tests: 81 of 81 pass.
- Stress test: 660 random trades (220 random clients × 3) never break the engine.

## How we validated it
1. Unit tests for the rules, output schema, goals and ESG logic.
2. Random clients and trades across the whole asset universe.
3. 24 scripted test conversations, plus guardrail tests.

## Tech stack
Python · pandas · NumPy · SciPy · Amazon Bedrock · Strands Agents · Bedrock Guardrails · AWS Lambda · Amazon S3 · boto3 · uv

## Repo structure
- `second_look/`: rule engine, dashboard and their tests
- `agents/`: the Bedrock agents and the green/yellow/red flow
- `lambda/`: the tools the agents call (profile, rule check, risk metrics, news)
- `scripts/`: upload to S3 and deploy to AWS
- `tests/`: tool, conversation and guardrail tests

## How to run
1. Install [uv](https://docs.astral.sh/uv/), then `uv sync --locked` (Python 3.12).
2. Copy the organizers' four starter CSVs into `data/` (not committed, due to Yahoo Finance terms).
3. Run the tests: `uv run --with pytest python -m pytest tests`.
4. Start the dashboard (rules only, no AWS): `cd second_look && uv run --project .. python -m second_look serve`, then open http://127.0.0.1:8000.
5. Full AWS deployment: run `upload_to_s3.py`, `deploy_lambda.py`, `setup_guardrails.py` and `deploy_api.py` in `scripts/`, in that order.

## Key takeaways
1. Keep the decision in plain code and let the AI explain it, never decide it.
2. Every tool call and agent run is logged (CloudWatch and S3), so each explanation can be traced back to its evidence.

---
Author: Alex Zhao · McGill MMA · [LinkedIn](https://linkedin.com/in/alex-zhao-7b45a8222) · [Portfolio](https://alexkyoya.github.io)
