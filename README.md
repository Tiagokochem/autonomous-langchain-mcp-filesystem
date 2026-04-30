# Autonomous orchestration with LangChain.js and MCP for file system management

**Repository:** `autonomous-langchain-mcp-filesystem` — autonomous orchestration using **LangChain.js**, **LangGraph**, **OpenRouter**, and the **Model Context Protocol (MCP)** for intent parsing, CSV/JSON data flows, and **file system read/write** via the official filesystem MCP server.

## What this project does

- **LangGraph pipeline**: `intentParser` → `agent`, with structured extraction of intent, file type/name, and embedded file content.
- **MCP tools** (`MultiServerMCPClient`):
  - **Filesystem**: `@modelcontextprotocol/server-filesystem` scoped to the project working directory (`process.cwd()`).
  - **MongoDB**: `mongodb-mcp-server` targeting `mongodb://localhost:27017/dataprocessing`.
- **Local tool**: CSV → JSON conversion (`csv_to_json`).
- **HTTP API**: **Fastify** server exposing `POST /chat` with body `{ "question": "..." }`, returning the graph answer string.

The agent follows a fixed system prompt (convert CSV when needed, write files, load MongoDB, run analytical queries, save reports under `./reports/`).

## Prerequisites

- **Node.js** ≥ 24.10 (see `package.json`).
- **Docker** (optional but recommended) for MongoDB and mongo-express.

## Setup

1. Copy environment variables:

   ```bash
   cp .env.example .env
   ```

2. Fill in `.env`:

   - `OPENROUTER_API_KEY` — [OpenRouter](https://openrouter.ai/) API key.
   - Optional LangSmith tracing: `LANGSMITH_API_KEY`, `LANGCHAIN_TRACING_V2=true`, `LANGCHAIN_PROJECT`.

3. Start MongoDB if you use the MongoDB MCP tools:

   ```bash
   npm run docker:infra:up
   ```

## Run

```bash
npm install
npm start
```

`src/index.ts` binds the server on port **3000** and runs a sample question against `data/sales-complete.csv` (total revenue).

Development with reload:

```bash
npm run dev
```

Optional LangGraph dev UI:

```bash
npm run langgraph:serve
```

## Docker services

| Service       | Port  |
|---------------|-------|
| MongoDB       | 27017 |
| mongo-express | 8081 |

Stop: `npm run docker:infra:down`. Remove volumes and `storage`: `npm run docker:infra:cleanup`.

## Architecture (high level)

```
POST /chat → LangGraph → intentParser (structured) → agent (createAgent + MCP tools + csv_to_json)
                              ↓
                    OpenRouter (ChatOpenAI-compatible)
```

MCP wiring lives in `src/services/mcpService.ts`; filesystem MCP config is in `src/tools/fsTool.ts`.

## License

MIT (see `package.json`).
