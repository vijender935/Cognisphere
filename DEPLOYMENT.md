# Deployment

The repository includes Render configuration for the FastAPI backend, React/Vite frontend, and a persistent PostgreSQL database.

`render.yaml` keeps the original Render resource names:

- Web service: `personal-ai-assistant-api`
- Static frontend: `personal-ai-assistant-frontend`
- Database: `personal-ai-assistant-db` (`personal_ai_assistant`)

Those names are legacy identifiers from the earlier Personal AI Assistant deploy. Leave them unchanged so Render continues to update the existing services and database. The GitHub repository and product docs use the name Cognisphere.

## Backend

The API requires `DATABASE_URL`. The Blueprint wires that from `personal-ai-assistant-db`.

Configure at least:

- `GROQ_API_KEY` (Blueprint: `sync: false`)
- `CORS_ORIGINS` if the frontend origin is not already covered by the built-in allowlist
- `MCP_HEADER_ENCRYPTION_KEY` before storing MCP connector headers
- `MCP_SERVERS` when external MCP servers are needed
- `R2_ENDPOINT`, `R2_BUCKET`, `R2_ACCESS_KEY_ID`, and `R2_SECRET_ACCESS_KEY` when uploaded files should also be persisted in Cloudflare R2

Model selection:

- Code defaults, used when the variables are unset: `GROQ_MODEL` and `GROQ_VISION_MODEL` are both `qwen/qwen3.8-27b`
- Included Render Blueprint: `GROQ_MODEL` is set to `openai/gpt-oss-120b`
- `GROQ_VISION_MODEL` is not set in `render.yaml`, so a Blueprint deploy uses the Qwen vision default unless you override it in the Render dashboard

The Blueprint also sets `PYTHON_VERSION=3.13`, `AUTH_SESSION_DAYS=7`, and `JOB_MAX_RETRIES=3`.

The API is single-user. It stores one account in PostgreSQL, exposes `POST /api/v1/auth/setup` and `POST /api/v1/auth/login`, and uses the `pa_session` HttpOnly cookie. There is no multi-user registration and no per-user data partitioning. On first visit, create the account from the frontend.

`FORCE_SECURE_COOKIES` defaults to `1`, which is appropriate for the HTTPS Render deploy.

OCR stays off on the included deploy: `render.yaml` installs `requirements.txt` only and does not set `ENABLE_OCR`. To enable OCR on a larger instance, install `requirements-ocr.txt` and set `ENABLE_OCR=1`.

## Persistence

PostgreSQL is required. The API raises an error at startup when `DATABASE_URL` is missing.

Uploaded files use `AGENT_FILE_ROOT`, which defaults to `./data/files` under the application data directory. The free Render filesystem is ephemeral, so local uploads disappear on restart or spin-down unless they are also stored in Cloudflare R2.

Cloudflare R2 is optional for ordinary uploads. Background chat jobs that include file attachments require all four `R2_*` variables, because the in-process worker reloads attachments from object storage.

## Security

Keep `ALLOW_SHELL` disabled unless it is explicitly required. MCP connectors validate HTTP targets: HTTPS is required and private/local addresses are rejected unless `ALLOW_LOCAL_MCP=1`. Connector headers require `MCP_HEADER_ENCRYPTION_KEY` and remain backend-side, along with OAuth credentials.

Set `PUBLIC_BASE_URL` or `API_BASE_URL` (or an explicit `MCP_OAUTH_REDIRECT_URI`) so MCP OAuth callbacks resolve to the deployed API URL plus `/api/v1/mcp/oauth/callback`. The built-in CORS allowlist includes `https://personal-ai-assistant-frontend.onrender.com`.

## Frontend

Set `VITE_API_URL` on `personal-ai-assistant-frontend` to the deployed FastAPI base URL. The Blueprint builds with:

```bash
cd frontend && npm install && npm run build
```

and publishes `frontend/dist` as a static site. If `VITE_API_URL` is unset, the built UI falls back to `http://127.0.0.1:8000`.

## Verification

Run:

```bash
pytest -q
cd frontend
npm install
npm test
npm run build
```

After deploy, `GET /health` on the API service should return `"status":"ok"`. The first frontend visit should offer account setup when no account exists yet.
