# Cognisphere

Cognisphere is a self-hosted, single-user AI assistant. It has a React/Vite frontend and a Python/FastAPI backend.

The GitHub repository is [vijender935/Cognisphere](https://github.com/vijender935/Cognisphere). Some runtime labels still say Personal AI Assistant. The Render services keep the legacy names `personal-ai-assistant-api`, `personal-ai-assistant-frontend`, and `personal-ai-assistant-db`.

## Features

- Chat through Groq-hosted models, with persistent sessions, titles, history, edit/resend, regenerate, and delete.
- Semantic memory with FastEmbed (`BAAI/bge-small-en-v1.5`) and explicit memory save/search/delete.
- Document RAG for PDF, DOCX, TXT, Markdown, CSV, JSON, XML, and images.
- Image attachments for vision-model requests.
- Local tools: calculator, sandboxed file read/write, optional allowlisted shell, and DDGS web search.
- MCP connectors over Streamable HTTP or SSE from the UI, plus stdio/HTTP/SSE from `MCP_SERVERS`. Connectors support tool allowlists, diagnostics, and OAuth.
- Built-in MCP server in `mcp_server.py` with eight tools.
- Durable chat jobs in PostgreSQL, executed by one in-process worker.
- Single-account authentication with PBKDF2-SHA256 password hashing and an HttpOnly `pa_session` cookie.
- Optional Cloudflare R2 mirroring for uploads.
- Optional OCR for scanned PDFs and images.
- React/Vite UI with Capacitor Android scripts.

Simple chat turns can run synchronously. Tool-bearing requests and requests with attachments go through `POST /api/v1/chat/dispatch` onto the job queue. The current agent runtime does not send a system-role prompt; memory, RAG text, and tool output are attached as reference data.

## Requirements

- Python 3.13 is used by `render.yaml`, `.python-version`, and CI.
- PostgreSQL. The API requires `DATABASE_URL` and will not start without it.
- A Groq API key for chat.
- Node.js/npm for the frontend.
- Network access for Groq, web search, and remote MCP connectors.

## Setup

```bash
git clone https://github.com/vijender935/Cognisphere.git
cd Cognisphere
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate with `.venv\Scripts\Activate.ps1`.

Set at least:

```bash
export DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"
export GROQ_API_KEY="your-groq-api-key"
```

If `GROQ_MODEL` is unset, `config.py` defaults to `qwen/qwen3.8-27b`. `GROQ_VISION_MODEL` defaults to the same value. `render.yaml` sets `GROQ_MODEL` to `openai/gpt-oss-120b` and does not set `GROQ_VISION_MODEL`.

`FORCE_SECURE_COOKIES` defaults to `1`, so session cookies are `Secure`. For local HTTP, set:

```bash
export FORCE_SECURE_COOKIES="0"
```

Start the API:

```bash
uvicorn api:app --reload
```

That listens on `http://127.0.0.1:8000` by default. Health is `GET /health`.

Start the frontend in another terminal:

```bash
cd frontend
npm install
npm run dev
```

The UI uses `VITE_API_URL`, or `http://127.0.0.1:8000` when that variable is unset.

On first launch, create the single account in the UI (`POST /api/v1/auth/setup`). Later visits use `POST /api/v1/auth/login`. Passwords must be at least 8 characters.

Other entry points, all requiring `DATABASE_URL`:

```bash
python agent.py
python agent.py "your question"
python app.py
python mcp_server.py
```

`python mcp_server.py` starts the built-in MCP server on stdio. If the MCP CLI is available, Streamable HTTP can be started with:

```bash
mcp run mcp_server.py --transport streamable-http
```

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | required | PostgreSQL connection string |
| `GROQ_API_KEY` | required for chat | Groq API credential |
| `GROQ_MODEL` | `qwen/qwen3.8-27b` | Text model. Render Blueprint sets `openai/gpt-oss-120b` |
| `GROQ_VISION_MODEL` | `qwen/qwen3.8-27b` | Vision model. Not set in `render.yaml` |
| `CORS_ORIGINS` | empty | Extra frontend origins. The API always also allows `https://personal-ai-assistant-frontend.onrender.com`, `http://localhost:3000`, and `http://localhost:5173` |
| `PUBLIC_BASE_URL` | empty | Public backend URL for secure-cookie detection and OAuth callback fallback |
| `API_BASE_URL` | empty | Preferred OAuth callback base when `MCP_OAUTH_REDIRECT_URI` is unset |
| `LOG_LEVEL` | `INFO` | Log level |
| `CHAT_RATE_LIMIT` | `30` | Chat requests per window, keyed by client IP |
| `CHAT_RATE_WINDOW` | `60` | Chat rate-limit window in seconds |
| `MAX_ITERATIONS` | `8` | Maximum agent iterations |
| `MAX_RETRIES` | `2` | Model request retries |
| `MAX_HISTORY_MESSAGES` | `30` | History rows loaded from storage |
| `MAX_CONTEXT_HISTORY` | `12` | History bound used when building context |
| `MAX_CONTEXT_CHARS` | `24000` | Normal context character budget |
| `MAX_TOOL_CONTEXT_CHARS` | `12000` | Context budget when tools are active |
| `MAX_RUNTIME_CONTEXT_CHARS` | `14000` | Runtime message budget |
| `MAX_TOOL_RESULT_CHARS` | `4000` | Maximum retained tool-result size |
| `MAX_COMPLETION_TOKENS` | `1024` with tools, otherwise `2048` | Completion token limit |
| `JOB_MAX_RETRIES` | `3` | Background job retries |
| `AGENT_SESSION` | `default` | Session id for the interactive CLI |
| `AGENT_DATA_DIR` | `./data` | Application data directory |
| `AGENT_FILE_ROOT` | `$AGENT_DATA_DIR/files` | Sandboxed file root |
| `MAX_FILE_CHARS` | `10000` | Local file-read limit |
| `MAX_DOCUMENT_PAGES` | `50` | PDF page limit |
| `MAX_DOCUMENT_CHARS` | `500000` | Extracted document character limit |
| `ENABLE_OCR` | `0` | Enable OCR with `1`, `true`, `yes`, or `on` |
| `ALLOW_SHELL` | `0` | Enable shell with `1` |
| `ALLOWED_SHELL_COMMANDS` | `pwd,ls,cat,echo` | Shell allowlist |
| `SHELL_TIMEOUT` | `30` | Shell timeout in seconds |
| `MCP_SERVERS` | empty | JSON object of MCP servers |
| `MCP_ALLOWED_SERVERS` | empty | Optional allowlist of `MCP_SERVERS` names |
| `MCP_TIMEOUT_SECONDS` | `30` | MCP timeout, clamped to 1–120 seconds |
| `MCP_DISCOVERY_TTL_SECONDS` | `300` | Tool discovery cache TTL |
| `MCP_HEADER_ENCRYPTION_KEY` | empty | Required before storing non-empty connector headers |
| `ALLOW_LOCAL_MCP` | `0` | Set to `1` to allow HTTP and private/local MCP targets |
| `MCP_OAUTH_REDIRECT_URI` | empty | Explicit OAuth callback URL |
| `MCP_OAUTH_CLIENTS_JSON` | empty | Pre-registered OAuth client credentials |
| `R2_ENDPOINT` | empty | Cloudflare R2 endpoint |
| `R2_BUCKET` | empty | R2 bucket |
| `R2_ACCESS_KEY_ID` | empty | R2 access key |
| `R2_SECRET_ACCESS_KEY` | empty | R2 secret |
| `AUTH_SESSION_DAYS` | `7` | Session lifetime |
| `AUTH_PBKDF2_ITERATIONS` | `310000` | Password hashing work factor, minimum `100000` |
| `FORCE_SECURE_COOKIES` | `1` | Force `Secure` / `SameSite=None` cookies |
| `VITE_API_URL` | `http://127.0.0.1:8000` | Frontend API base URL |

R2 is enabled only when all four `R2_*` variables are set.

## HTTP API

Public routes: `GET /health`, `GET /api/v1/info`, `GET /api/v1/auth/status`, `POST /api/v1/auth/setup`, `POST /api/v1/auth/login`, `GET /api/v1/mcp/oauth/callback`. Other `/api/v1/*` routes require the `pa_session` cookie.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Liveness, model, shell flag, active jobs |
| `GET` | `/api/v1/info` | API name, version, model, single-user mode |
| `GET` | `/api/v1/auth/status` | Account configured / signed-in state |
| `POST` | `/api/v1/auth/setup` | Create the single account |
| `POST` | `/api/v1/auth/login` | Sign in |
| `GET` | `/api/v1/auth/me` | Current account |
| `PATCH` | `/api/v1/auth/account` | Update display name and email |
| `POST` | `/api/v1/auth/password` | Change password |
| `POST` | `/api/v1/auth/logout` | Sign out |
| `GET` / `PATCH` | `/api/v1/settings` | Read or update preferences |
| `POST` | `/api/v1/settings/reset` | Restore default preferences |
| `POST` | `/api/v1/chat/dispatch` | Sync reply or background job |
| `POST` | `/api/v1/chat` | Synchronous chat |
| `POST` | `/api/v1/chat/stream` | Server-sent chat stream |
| `POST` | `/api/v1/chat/jobs` | Always enqueue a chat job |
| `GET` | `/api/v1/jobs` | List jobs |
| `GET` | `/api/v1/jobs/{job_id}` | Job status |
| `POST` | `/api/v1/jobs/{job_id}/cancel` | Cancel a job |
| `GET` | `/api/v1/chats` | List conversations |
| `GET` / `PATCH` / `DELETE` | `/api/v1/chats/{session_id}` | Read, rename, or delete a conversation |
| `DELETE` | `/api/v1/chats` | Delete all conversations |
| `POST` | `/api/v1/chats/{session_id}/regenerate` | Regenerate the last assistant reply |
| `POST` | `/api/v1/chats/{session_id}/edit` | Edit the last user turn and resend |
| `GET` / `POST` / `DELETE` | `/api/v1/memories` | List, save, or delete memories |
| `GET` | `/api/v1/memories/search` | Semantic memory search |
| `POST` | `/api/v1/rag/documents` | Index raw text |
| `POST` | `/api/v1/rag/files` | Index an uploaded file |
| `GET` | `/api/v1/rag/sources` | Indexed RAG sources |
| `POST` | `/api/v1/files/upload` | Upload a file, max 10 MB |
| `GET` | `/api/v1/files` | List uploads |
| `GET` / `DELETE` | `/api/v1/files/{path:path}` | Download or delete an upload |
| `GET` / `POST` | `/api/v1/mcp/connectors` | List or add UI connectors |
| `POST` | `/api/v1/mcp/connectors/{connector_id}/test` | Test a connector |
| `DELETE` | `/api/v1/mcp/connectors/{connector_id}` | Delete a connector |
| `POST` | `/api/v1/mcp/connectors/{connector_id}/oauth/start` | Start connector OAuth |
| `GET` | `/api/v1/mcp/connectors/{connector_id}/oauth/status` | Connector OAuth status |
| `DELETE` | `/api/v1/mcp/connectors/{connector_id}/oauth` | Clear connector OAuth credentials |
| `GET` | `/api/v1/mcp/oauth/callback` | OAuth callback |
| `GET` | `/api/v1/mcp/servers` | Combined env and UI MCP registry |

Login is rate-limited to 8 attempts per 15-minute window per client IP and email.

## MCP

UI connectors accept `streamable-http` and `sse`. `MCP_SERVERS` also accepts `stdio`.

```bash
export MCP_SERVERS='{
  "local": {
    "transport": "stdio",
    "command": "python",
    "args": ["mcp_server.py"]
  },
  "remote": {
    "transport": "streamable-http",
    "url": "https://example.com/mcp",
    "allowed_tools": ["search"]
  }
}'
```

Remote HTTP connectors must use HTTPS, and private or local hosts are rejected, unless `ALLOW_LOCAL_MCP=1`. Non-empty connector headers require `MCP_HEADER_ENCRYPTION_KEY`.

OAuth callback URL order: `MCP_OAUTH_REDIRECT_URI`, else `API_BASE_URL`, else `PUBLIC_BASE_URL`, else `http://127.0.0.1:8000`, plus `/api/v1/mcp/oauth/callback`.

The built-in MCP server advertises the name `personal-ai-assistant` and these tools:

| Tool | Purpose |
|---|---|
| `calculate` | Evaluate a safe arithmetic expression |
| `search_web` | Search the web |
| `read_text_file` | Read a UTF-8 file in the sandbox |
| `write_text_file` | Write a UTF-8 file in the sandbox |
| `execute_command` | Run an allowlisted command when `ALLOW_SHELL=1` |
| `add_knowledge` | Index text into the local RAG store |
| `add_knowledge_file` | Index a sandbox file into the local RAG store |
| `search_knowledge` | Search the local RAG store |

Knowledge tools need `DATABASE_URL`. File tools use `AGENT_FILE_ROOT`.

Local agent tools are `calculator`, `web_search`, `read_file`, `write_file`, and `run_shell`.

## OCR and files

OCR is off unless `ENABLE_OCR` is enabled. RapidOCR and ONNX Runtime are not in `requirements.txt`:

```bash
pip install -r requirements-ocr.txt
export ENABLE_OCR=1
```

PDFs with extractable text parse without OCR. Scanned PDF pages and image documents need OCR. Chat image attachments still go to the vision model.

Uploads are stored under `AGENT_FILE_ROOT` and limited to 10 MB. Background jobs can read image attachments from local storage. Non-image attachments on background jobs require R2.

## Tests and builds

```bash
pytest -q
cd frontend
npm test
npm run build
npm run cap:add
npm run cap:sync
npm run android:build
```

If `DATABASE_URL` is unset, the test suite falls back to in-memory SQLite.

## Deploy

`render.yaml` defines:

- Python web service `personal-ai-assistant-api`
- Static frontend `personal-ai-assistant-frontend`
- PostgreSQL database `personal-ai-assistant-db` with database name `personal_ai_assistant`

Keep those Render names unchanged so an existing deploy continues to target the same services.

Backend build and start commands from the Blueprint:

```bash
pip install -r requirements.txt
uvicorn api:app --host 0.0.0.0 --port $PORT
```

Frontend build command and publish path:

```bash
cd frontend && npm install && npm run build
```

Publish path: `frontend/dist`. Set `VITE_API_URL` on the frontend service to the deployed API URL.

The Blueprint sets `PYTHON_VERSION=3.13`, `GROQ_MODEL=openai/gpt-oss-120b`, `AUTH_SESSION_DAYS=7`, and `JOB_MAX_RETRIES=3`. It leaves `GROQ_API_KEY`, `CORS_ORIGINS`, `MCP_HEADER_ENCRYPTION_KEY`, `MCP_SERVERS`, the `R2_*` variables, and `VITE_API_URL` as unsynced secrets or dashboard values. `DATABASE_URL` comes from `personal-ai-assistant-db`.

The Blueprint does not install `requirements-ocr.txt` and does not set `ENABLE_OCR`, so OCR stays off on that deploy.

The job worker runs inside the API process. A restart can interrupt a running job; queued and retrying jobs are recovered from PostgreSQL. The free Render filesystem is ephemeral, so local uploads do not survive restarts unless R2 is configured.

## Project structure

```text
.
├── agent.py              # Agent runtime, tools, streaming, CLI
├── orchestration.py      # Task classification and tool selection
├── api.py                # FastAPI REST/SSE API
├── app.py                # Gradio chat UI
├── auth.py               # Single-account authentication
├── db.py                 # PostgreSQL helpers
├── tools.py              # Local tools and chat/memory storage
├── memory.py             # Semantic memory and RAG
├── document_parser.py    # Document extraction
├── ocr.py                # Optional OCR helpers
├── multimodal.py         # Uploads, images, optional R2
├── preferences.py        # Instance preferences
├── jobs.py               # PostgreSQL job state
├── task_queue.py         # In-process worker
├── tasks.py              # Chat-job execution
├── connectors.py         # Persistent MCP connectors
├── mcp_registry.py       # MCP server registry
├── mcp_client.py         # MCP discovery and execution
├── mcp_oauth.py          # MCP OAuth
├── mcp_server.py         # Built-in MCP server
├── config.py             # Environment configuration
├── render.yaml           # Render Blueprint
├── requirements.txt      # Backend dependencies
├── requirements-ocr.txt  # Optional OCR dependencies
├── frontend/             # React/Vite application
└── tests/                # Backend tests
```
