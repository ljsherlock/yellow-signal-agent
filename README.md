# yellow-signal-agent

LangGraph agent worker for Yellow Signal. Handles Phase 3 enrichment: external provider queries, triangulation, and LLM arbitration.

## Local development

Requires Python 3.12.

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Set emulator env vars before starting:

```bash
export FIRESTORE_EMULATOR_HOST="localhost:8090"
export FIREBASE_AUTH_EMULATOR_HOST="localhost:9099"
```

Start the agent worker:

```bash
uvicorn agent.worker:app --host 0.0.0.0 --port 8081 --reload
```

Create `.env.development` (not committed):

```
OPENAI_API_KEY=...
GEMINI_API_KEY=...
APOLLO_API_KEY=...
PDL_API_KEY=...
ROCKETREACH_API_KEY=...
ZEROBOUNCE_API_KEY=...
HUNTER_API_KEY=...
FIREBASE_DB=yellow-signal
AGENT_FIREBASE_DB=yellow-signal
ENV=development
```

## CI/CD

- **PR**: Cloud Build builds the Docker image. Must pass before merge.
- **Merge to main**: Cloud Build builds → pushes to Artifact Registry → deploys to Cloud Run (`yellow-signal-agent`, `us-central1`).

Triggered automatically via Cloud Build. No manual `gcloud` commands needed.
