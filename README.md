# Cognisphere

A self-hosted, single-user AI assistant with a React/Vite frontend and a Python/FastAPI backend.

It combines conversational chat with persistent history, semantic memory, document retrieval (RAG), file and image input, local tools, web search, and optional MCP connectors. The application is designed to run as one private assistant instance rather than as a multi-user SaaS product.

The GitHub repository is [vijender935/Cognisphere](https://github.com/vijender935/Cognisphere). Some runtime labels, the Android app name, and the Render services still use the earlier **Personal AI Assistant** / `personal-ai-assistant-*` names. Those deployed resource names are intentional and should stay unchanged.

## What it does

- **Conversational chat** powered by Groq-hosted models.
- **Persistent conversations** with multiple chat sessions, titles, history, edit/resend, regenerate, and clear/delete controls.
- **Semantic memory** using FastEmbed, plus explicit memory save/search/delete flows.
- **Document RAG** for uploaded PDFs, DOCX, TXT, Markdown, CSV, JSON, XML, and images when OCR is enabled.
- **Multimodal input** for image attachments and vision-capable model requests.
- **Local tools** including a safe calculator and sandboxed file operations.
- **Optional shell execution**, disabled by default and restricted to an allowlist when enabled.
- **Web search** through DDGS.
- **MCP connectors** with tool discovery, relevance filtering, per-connector allowlists, diagnostics, Streamable HTTP/SSE transports, and OAuth support.
- **Built-in MCP server** (`mcp_server.py`) that exposes the local tool layer to other MCP clients.
- **Persistent background jobs** stored in PostgreSQL and executed by a single in-process worker.
- **Single-account authentication** with PBKDF2-SHA256 password hashing and HttpOnly session cookies.
- **Responsive web UI** built with React/Vite, with mobile-oriented controls and Capacitor Android build support.

## Architecture

The application is split into a browser frontend and a Python API/runtime.

```text
React / Vite
     |
     | HTTP / SSE
     v
FastAPI backend
     |
     +--------------------+
     |                    |
     v                    v
PostgreSQL           Agent runtime
     |                    |
     |              +-----+-----+----------+
     |              |           |          |
     |              v           v          v
     |           Groq       Memory/RAG   Tools
     |                                    |
     |                              +-----+------+
     |                              |            |
     |                              v            v
     |                           Local       MCP servers
     |                           tools
     |
     +--> durable chat jobs
              |
              v
       in-process worker
```

### Request flow

The web UI sends chat through `POST /api/v1/chat/dispatch`. Simple conversational requests can be handled directly by the API. Tool-bearing or attachment-heavy work is dispatched as a durable PostgreSQL-backed job.

The agent:

1. Builds bounded conversation context.
2. Retrieves relevant memory or document context when requested.
3. Selects relevant local/MCP tools from their advertised metadata.
4. Executes tool calls with bounded iterations and retry/recovery handling.
5. Returns and persists the final answer.

There is no application-level system prompt dependency in the current runtime. Retrieved memory, RAG material, and tool output are passed as reference/context data rather than as hidden system instructions.

## Project structure

```text
.
├── agent.py              # Agent runtime, context, tools, retries, streaming, CLI
├── orchestration.py      # Task classification and tool-selection logic
├── api.py                # FastAPI REST/SSE API
├── app.py                # Optional Gradio chat UI
├── auth.py               # Single-account authentication and sessions
├── db.py                 # PostgreSQL connection helpers
├── tools.py              # Calculator, web search, files, history, memory
├── memory.py             # Semantic memory and RAG
├── document_parser.py    # Document extraction
├── ocr.py                # Optional RapidOCR helpers
├── multimodal.py         # Uploads, images and optional R2 storage
├── preferences.py        # Single-instance preferences
├── jobs.py               # Persistent PostgreSQL job state
├── task_queue.py         # In-process background worker
├── tasks.py              # Chat-job execution and retries
├── connectors.py         # Persistent MCP connector configuration
├── mcp_registry.py       # MCP server configuration/registry
├── mcp_client.py         # MCP discovery and tool execution
├── mcp_oauth.py          # MCP OAuth flow and token storage
├── mcp_server.py         # Built-in MCP server for the local tool layer
├── config.py             # Environment/configuration
├── render.yaml           # Render deployment definition
├── requirements.txt      # Backend dependencies
├── requirements-ocr.txt  # Optional OCR dependencies
├── frontend/             # React/Vite web application
└── tests/                # Backend and frontend tests
```

## Requirements

### Backend

- Python 3.13 is used by the included Render configuration and CI.
- PostgreSQL. `DATABASE_URL` is required; the API will not start without it.
- A Groq API key.
- Internet access for Groq, web search, and any remote MCP connectors you configure.

### Frontend

- Node.js/npm.
- The frontend uses React 19 and Vite.
- Vitest is used for frontend tests.
- Capacitor is included for Android builds.

## Local setup

### 1. Clone the repository

```bash
git clone https://github.com/vijender935/Cognisphere.git
cd Cognisphere
```

### 2. Create a Python environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install backend dependencies

```bash
pip install -r requirements.txt
```

OCR is optional. See [OCR](#ocr) if you need scanned-document or image text extraction.

### 4. Configure environment variables

At minimum:

```bash
export DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"
export GROQ_API_KEY="your-groq-api-key"
```

If `GROQ_MODEL` and `GROQ_VISION_MODEL` are unset, the application defaults both to `qwen/qwen3.8-27b`. You can set them explicitly:

```bash
export GROQ_MODEL="qwen/qwen3.8-27b"
export GROQ_VISION_MODEL="qwen/qwen3.8-27b"
```

The included Render Blueprint sets `GROQ_MODEL` to `openai/gpt-oss-120b` and leaves `GROQ_VISION_MODEL` unset, so a Blueprint deploy uses the Qwen vision default unless you override it.

The exact model names available to your Groq account can vary. Use a model supported by your account.

For local HTTP development, session cookies default to `Secure` because `FORCE_SECURE_COOKIES` defaults to `1`. Set it to `0` when the API is served over plain HTTP:

```bash
export FORCE_SECURE_COOKIES="0"
```

### 5. Start the API

```bash
uvicorn api:app --reload
```

Uvicorn listens on `http://127.0.0.1:8000` by default, which matches the frontend development default.

The backend exposes health information at:

```text
GET /health
```

Public API metadata is available at `GET /api/v1/info`.

### 6. Start the frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The Vite app defaults to `http://127.0.0.1:8000` when `VITE_API_URL` is unset. Set `VITE_API_URL` if the API is running at a different URL.

### 7. Create the single account

On first launch, open the frontend and create the one account (`POST /api/v1/auth/setup`). Later visits use `POST /api/v1/auth/login`. Passwords must be at least 8 characters.

## Other entry points

These are optional and still require `DATABASE_URL`:

```bash
python agent.py                  # interactive CLI
python agent.py "your question"  # one-shot CLI
python app.py                    # Gradio chat UI
```

## Configuration

The application reads configuration from environment variables.

### Core

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | required | PostgreSQL connection string |
| `GROQ_API_KEY` | required for chat | Groq API credential |
| `GROQ_MODEL` | `qwen/qwen3.8-27b` | Text model. Render Blueprint sets `openai/gpt-oss-120b` |
| `GROQ_VISION_MODEL` | `qwen/qwen3.8-27b` | Vision model. Not set in `render.yaml` |
| `CORS_ORIGINS` | empty | Additional allowed frontend origins. The API always also allows `https://personal-ai-assistant-frontend.onrender.com`, `http://localhost:3000`, and `http://localhost:5173` |
| `PUBLIC_BASE_URL` | empty | Public backend URL, used for secure-cookie detection and as an OAuth callback base |
| `API_BASE_URL` | empty | Preferred OAuth callback base when `MCP_OAUTH_REDIRECT_URI` is unset |
| `LOG_LEVEL` | `INFO` | Application log level |
| `CHAT_RATE_LIMIT` | `30` | Chat requests allowed per window, keyed by client IP |
| `CHAT_RATE_WINDOW` | `60` | Chat rate-limit window in seconds |

### Agent and context

| Variable | Default | Purpose |
|---|---|---|
| `MAX_ITERATIONS` | `8` | Maximum agent iterations |
| `MAX_RETRIES` | `2` | Model request retry count |
| `MAX_HISTORY_MESSAGES` | `30` | Maximum history rows considered |
| `MAX_CONTEXT_HISTORY` | `12` | Conversation history bound used when building context |
| `MAX_CONTEXT_CHARS` | `24000` | Normal context character budget |
| `MAX_TOOL_CONTEXT_CHARS` | `12000` | Context budget when tools are active |
| `MAX_RUNTIME_CONTEXT_CHARS` | `14000` | Runtime message budget |
| `MAX_TOOL_RESULT_CHARS` | `4000` | Maximum retained tool-result size |
| `MAX_COMPLETION_TOKENS` | `1024` with tools, `2048` otherwise | Completion-token limit |
| `JOB_MAX_RETRIES` | `3` | Background job retry count |
| `AGENT_SESSION` | `default` | Session id for the interactive CLI |

### Files, documents, OCR, and shell

| Variable | Default | Purpose |
|---|---|---|
| `AGENT_DATA_DIR` | `./data` | Application data directory |
| `AGENT_FILE_ROOT` | `$AGENT_DATA_DIR/files` | Sandboxed file root |
| `MAX_FILE_CHARS` | `10000` | File-content limit for the local read tool |
| `MAX_DOCUMENT_PAGES` | `50` | PDF page processing limit |
| `MAX_DOCUMENT_CHARS` | `500000` | Extracted document character limit |
| `ENABLE_OCR` | `0` | Enable OCR when set to `1`, `true`, `yes`, or `on` |
| `ALLOW_SHELL` | `0` | Enable shell execution with `1` |
| `ALLOWED_SHELL_COMMANDS` | `pwd,ls,cat,echo` | Comma-separated shell command allowlist |
| `SHELL_TIMEOUT` | `30` | Shell execution timeout in seconds |

### MCP

| Variable | Default | Purpose |
|---|---|---|
| `MCP_SERVERS` | empty | Environment-defined MCP servers as a JSON object |
| `MCP_ALLOWED_SERVERS` | empty | Optional comma-separated allowlist of `MCP_SERVERS` names |
| `MCP_TIMEOUT_SECONDS` | `30` | MCP operation timeout, clamped to 1–120 seconds |
| `MCP_DISCOVERY_TTL_SECONDS` | `300` | Tool-discovery cache duration |
| `MCP_HEADER_ENCRYPTION_KEY` | empty | Required before storing non-empty connector headers |
| `ALLOW_LOCAL_MCP` | `0` | Set to `1` to allow HTTP and private/local MCP targets |
| `MCP_OAUTH_REDIRECT_URI` | empty | Explicit OAuth callback URL |
| `MCP_OAUTH_CLIENTS_JSON` | empty | Pre-registered OAuth client credentials keyed by connector id or name |

### Storage and authentication

| Variable | Default | Purpose |
|---|---|---|
| `R2_ENDPOINT` | empty | Optional Cloudflare R2 endpoint |
| `R2_BUCKET` | empty | R2 bucket |
| `R2_ACCESS_KEY_ID` | empty | R2 access key |
| `R2_SECRET_ACCESS_KEY` | empty | R2 secret |
| `AUTH_SESSION_DAYS` | `7` | Session lifetime |
| `AUTH_PBKDF2_ITERATIONS` | `310000` | Password-hashing work factor, minimum `100000` |
| `FORCE_SECURE_COOKIES` | `1` | When `1`, session cookies are `Secure` and `SameSite=None` |

### Frontend

| Variable | Default | Purpose |
|---|---|---|
| `VITE_API_URL` | `http://127.0.0.1:8000` | FastAPI base URL baked in at frontend build/dev time |

## HTTP API

Unauthenticated routes: `GET /health`, `GET /api/v1/info`, `GET /api/v1/auth/status`, `POST /api/v1/auth/setup`, `POST /api/v1/auth/login`, and `GET /api/v1/mcp/oauth/callback`. Other `/api/v1/*` routes require the `pa_session` cookie.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Liveness, model, shell flag, job count |
| `GET` | `/api/v1/info` | API name, version, model, single-user mode |
| `GET` | `/api/v1/auth/status` | Whether the account exists and the caller is signed in |
| `POST` | `/api/v1/auth/setup` | Create the single account |
| `POST` | `/api/v1/auth/login` | Sign in |
| `GET` | `/api/v1/auth/me` | Current account |
| `PATCH` | `/api/v1/auth/account` | Update display name and email |
| `POST` | `/api/v1/auth/password` | Change password |
| `POST` | `/api/v1/auth/logout` | Sign out |
| `GET`/`PATCH` | `/api/v1/settings` | Read or update preferences |
| `POST` | `/api/v1/settings/reset` | Restore default preferences |
| `POST` | `/api/v1/chat/dispatch` | UI chat entry: sync reply or background job |
| `POST` | `/api/v1/chat` | Synchronous chat |
| `POST` | `/api/v1/chat/stream` | Server-sent chat stream |
| `POST` | `/api/v1/chat/jobs` | Always enqueue a chat job |
| `GET` | `/api/v1/jobs` | List jobs |
| `GET` | `/api/v1/jobs/{job_id}` | Job status |
| `POST` | `/api/v1/jobs/{job_id}/cancel` | Cancel a job |
| `GET` | `/api/v1/chats` | List conversations |
| `GET`/`PATCH`/`DELETE` | `/api/v1/chats/{session_id}` | Read, rename, or delete a conversation |
| `DELETE` | `/api/v1/chats` | Delete all conversations |
| `POST` | `/api/v1/chats/{session_id}/regenerate` | Regenerate the last assistant reply |
| `POST` | `/api/v1/chats/{session_id}/edit` | Edit the last user turn and resend |
| `GET`/`POST`/`DELETE` | `/api/v1/memories` | List, save, or delete memories |
| `GET` | `/api/v1/memories/search` | Semantic memory search |
| `POST` | `/api/v1/rag/documents` | Index raw text |
| `POST` | `/api/v1/rag/files` | Index an uploaded file |
| `GET` | `/api/v1/rag/sources` | Indexed RAG sources |
| `POST` | `/api/v1/files/upload` | Upload a file, max 10 MB |
| `GET` | `/api/v1/files` | List uploads |
| `GET`/`DELETE` | `/api/v1/files/{path:path}` | Download or delete an upload |
| `GET`/`POST` | `/api/v1/mcp/connectors` | List or add UI connectors |
| `POST` | `/api/v1/mcp/connectors/{connector_id}/test` | Test a connector |
| `DELETE` | `/api/v1/mcp/connectors/{connector_id}` | Delete a connector |
| `POST` | `/api/v1/mcp/connectors/{connector_id}/oauth/start` | Start connector OAuth |
| `GET` | `/api/v1/mcp/connectors/{connector_id}/oauth/status` | Connector OAuth status |
| `DELETE` | `/api/v1/mcp/connectors/{connector_id}/oauth` | Clear connector OAuth credentials |
| `GET` | `/api/v1/mcp/oauth/callback` | OAuth callback |
| `GET` | `/api/v1/mcp/servers` | Combined env + UI MCP registry snapshot |

## MCP connectors

MCP servers can be configured through the application UI or through environment configuration.

UI connectors support `streamable-http` and `sse` only. `MCP_SERVERS` also supports `stdio`.

A simple environment configuration looks like:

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

Remote HTTP connectors must use HTTPS, and private/local targets are rejected, unless `ALLOW_LOCAL_MCP=1`. Connector authentication headers are stored encrypted and require `MCP_HEADER_ENCRYPTION_KEY`.

OAuth callbacks use `MCP_OAUTH_REDIRECT_URI` when set, otherwise `API_BASE_URL` or `PUBLIC_BASE_URL`, otherwise `http://127.0.0.1:8000`, plus `/api/v1/mcp/oauth/callback`. Providers that do not support dynamic client registration can use `MCP_OAUTH_CLIENTS_JSON`.

## Built-in MCP server

`mcp_server.py` exposes eight tools from the local assistant tool layer. The MCP server name advertised by the process is still `personal-ai-assistant`.

| Tool | Purpose |
|---|---|
| `calculate` | Evaluate a safe arithmetic expression |
| `search_web` | Search the web through DDGS |
| `read_text_file` | Read a UTF-8 text file inside the file sandbox |
| `write_text_file` | Write a UTF-8 text file inside the file sandbox |
| `execute_command` | Run an allowlisted command when `ALLOW_SHELL=1` |
| `add_knowledge` | Chunk and index text into the local RAG store |
| `add_knowledge_file` | Index a sandbox file into the local RAG store |
| `search_knowledge` | Search the local RAG store |

Knowledge tools need `DATABASE_URL`. File tools use `AGENT_FILE_ROOT`. Shell remains disabled unless `ALLOW_SHELL=1`.

Run it over stdio:

```bash
python mcp_server.py
```

Or with the MCP CLI using Streamable HTTP:

```bash
mcp run mcp_server.py --transport streamable-http
```

Point another MCP client at that process, or add the stdio command to this application's `MCP_SERVERS` configuration as shown above.

## OCR

OCR is off unless `ENABLE_OCR` is set to `1`, `true`, `yes`, or `on`. RapidOCR and ONNX Runtime are not installed by `requirements.txt`.

```bash
pip install -r requirements-ocr.txt
export ENABLE_OCR=1
```

With OCR disabled:

- PDFs that already contain extractable text still parse normally.
- Scanned PDF pages and image documents cannot be OCR'd.
- Chat image attachments still go to the vision model; OCR is only for document/RAG text extraction.

The Render Blueprint installs `requirements.txt` only and does not set `ENABLE_OCR`, so the included Render deploy leaves OCR off.

## Data and persistence

PostgreSQL is the persistent store for application state. The project uses it for:

- Chat messages and session metadata.
- Explicit and semantic memories.
- RAG/document metadata.
- Application preferences.
- MCP connector configuration.
- MCP OAuth credentials.
- The single account and authentication sessions.
- Durable background-job state and results.

Uploaded files are kept under `AGENT_FILE_ROOT`. When all four `R2_*` variables are set, uploads are also mirrored to Cloudflare R2. Background jobs that include file attachments require R2, because the worker reloads attachments from object storage.

## Authentication

The application supports exactly one account, stored in PostgreSQL.

On first launch, the frontend creates the account through `POST /api/v1/auth/setup`. Subsequent access uses `POST /api/v1/auth/login` and the `pa_session` HttpOnly cookie.

Security-related implementation includes:

- PBKDF2-SHA256 password hashing.
- HttpOnly session cookies.
- Login rate limiting: 8 attempts per 15-minute window, keyed by client IP and email.
- Protected API routes.
- Origin checks for state-changing requests.
- Security response headers.
- No multi-user data partitioning.

This architecture is intended for a private personal deployment, not a general multi-tenant service.

## File and document handling

Supported document ingestion includes:

- PDF
- DOCX
- TXT
- Markdown
- CSV
- JSON
- XML
- PNG, JPEG, WebP, BMP, TIFF when OCR is enabled

Documents can be indexed into the semantic/RAG store and retrieved when relevant to a request. Native PDF text is extracted without OCR. Scanned PDF pages and images need OCR as described above.

Uploads are limited to 10 MB. Uploaded files are constrained to the configured file root, with path validation intended to prevent traversal outside that directory.

## Background jobs

Long-running chat requests are persisted as jobs in PostgreSQL.

The worker:

- Runs inside the existing FastAPI process.
- Executes one job at a time.
- Records progress and results in PostgreSQL.
- Retries failed jobs with bounded backoff.
- Recovers queued/retrying jobs after a process restart.

This avoids requiring Redis or a separate paid worker for the included deployment model.

A process restart can interrupt an actively executing job. Its durable job record remains in PostgreSQL and can be recovered when the service starts again.

## Testing

Backend tests need the packages in `requirements.txt`. If `DATABASE_URL` is unset, the test suite falls back to in-memory SQLite.

```bash
pytest -q
```

Run frontend tests:

```bash
cd frontend
npm test
```

Build the frontend:

```bash
cd frontend
npm run build
```

For an Android debug build:

```bash
cd frontend
npm run cap:add
npm run cap:sync
npm run android:build
```

## Deployment with Render

The repository includes `render.yaml`. See [DEPLOYMENT.md](DEPLOYMENT.md) for the deploy checklist.

The Blueprint defines:

- Python/FastAPI web service `personal-ai-assistant-api`
- Static React/Vite frontend `personal-ai-assistant-frontend`
- PostgreSQL database `personal-ai-assistant-db` (`personal_ai_assistant`)

Those Render resource names are legacy identifiers. Keep them as they are so an existing deploy continues to target the same services.

The backend build command is:

```bash
pip install -r requirements.txt
```

The backend start command is:

```bash
uvicorn api:app --host 0.0.0.0 --port $PORT
```

The frontend is built with:

```bash
cd frontend && npm install && npm run build
```

and published from `frontend/dist`. Set `VITE_API_URL` on the frontend service to the deployed API URL.

`render.yaml` sets `GROQ_MODEL=openai/gpt-oss-120b`. The code default remains `qwen/qwen3.8-27b` when that variable is unset.

Set the required secrets and environment-specific values in Render rather than committing credentials to the repository.

### Render limitations

The included job runner is intentionally in-process. A free web service can restart or sleep, so PostgreSQL provides durable state but does not make active execution survive a process restart.

The free API filesystem is ephemeral. Use Cloudflare R2 if uploaded files must survive restarts, and note that background jobs with attachments already require R2.

## Security notes

This project handles credentials, uploaded files, model requests, and optional third-party connectors. Before exposing it publicly:

- Keep `GROQ_API_KEY`, database credentials, R2 credentials, MCP credentials, and encryption keys out of source control.
- Configure `MCP_HEADER_ENCRYPTION_KEY` before storing connector headers.
- Keep shell execution disabled unless it is actually needed.
- If shell execution is enabled, keep the command allowlist minimal.
- Prefer HTTPS for remote MCP connectors.
- Enable local/private MCP targets only when you control the network boundary.
- Restrict `CORS_ORIGINS` to the frontend origins you actually use.
- Review connector tool allowlists before granting access to external services.
- Back up the PostgreSQL database if conversation history and memory are important.
- Leave `FORCE_SECURE_COOKIES` at its default of `1` for HTTPS deployments.

## License

No license file is currently present in this repository. If you intend to publish or redistribute the project, add an explicit license.

## Project status

This repository is structured as a personal, single-user assistant application. The README documents the current architecture and setup on `main`.
