# MyDev

**MyDev** is a full-stack AI codebase assistant that connects to your GitHub account, indexes public or private repositories into a PostgreSQL + `pgvector` vector store, and lets you chat with your code using Retrieval-Augmented Generation (RAG), streaming responses, and source citations.

---

## Table of Contents

- [Features](#features)
- [Architecture & Tech Stack](#architecture--tech-stack)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Start PostgreSQL & pgvector](#1-start-postgresql--pgvector)
  - [2. Configure GitHub OAuth](#2-configure-github-oauth)
  - [3. Configure & Run the Backend](#3-configure--run-the-backend)
  - [4. Configure & Run the Frontend](#4-configure--run-the-frontend)
- [API Reference](#api-reference)
- [Frontend Routes](#frontend-routes)

---

## Features

- **GitHub OAuth2 Authentication** — Sign in with GitHub (`read:user`, `repo` scopes) with session-based authentication (`MYDEV_SESSION`) and encrypted GitHub access tokens stored at rest.
- **Repository Sync & Dashboard** — Sync repositories you own, collaborate on, or belong to via organizations; search and filter by visibility (`all`, `public`, `private`) and indexing status (`PENDING`, `INDEXING`, `READY`, `FAILED`).
- **Asynchronous RAG Code Indexing** — Recursively fetches repository trees from GitHub, filters eligible source/config/documentation files, chunks code with `TokenTextSplitter`, generates OpenAI embeddings, and stores vectors in PostgreSQL (`pgvector`) with live progress polling.
- **Streaming AI Chat (SSE)** — Create multiple chat sessions per indexed repository and receive token-by-token streamed answers via Server-Sent Events (`text/event-stream`), rendered with syntax-highlighted markdown (`streamdown`).
- **Source Citations** — Answers include clickable citation chips linking directly to the referenced file (and line range when available) on GitHub.
- **Workspace Overview & Settings** — View repository readiness stats, total indexed chunks, recent activity, profile details, and light/dark/system theme preferences.

---

## Architecture & Tech Stack

### Backend (`backend/`)
- **Language & Framework:** Java 21, Spring Boot 4.1.0 (Maven Wrapper included)
- **AI & Vector Store:** Spring AI 2.0.0 (`spring-ai-starter-model-openai`, `spring-ai-starter-vector-store-pgvector`)
- **Security:** Spring Security + OAuth2 Client (`GithubOAuth2UserService`, Spring `TextEncryptor` for GitHub token encryption)
- **Persistence:** Spring Data JPA, PostgreSQL

### Frontend (`client/`)
- **Framework:** Next.js 16.2.12 (App Router), React 19.2.4, TypeScript 5
- **Styling & UI:** Tailwind CSS v4, `shadcn`, `@base-ui/react`, `lucide-react`, `react-icons`, `next-themes`
- **Data & Streaming:** TanStack React Query v5, native `fetch` SSE stream parser (`lib/stream-chat.ts`), `streamdown` + `@streamdown/code` (Shiki `github-light` / `github-dark`)

### Infrastructure (`docker/`)
- **Database:** PostgreSQL 16 with `pgvector` (`pgvector/pgvector:pg16`), initialized with `vector`, `hstore`, and `uuid-ossp` extensions.

---

## Project Structure

```text
MyDev-master/
├── .vscode/
│   └── launch.json                  # VS Code Spring Boot launch config (loads .env)
├── docker/
│   └── postgres/
│       └── init-extensions.sql      # Enables vector, hstore, and uuid-ossp extensions
├── docker-compose.yml               # Postgres + pgvector service (host port 5433)
├── backend/                         # Spring Boot API & RAG pipeline
│   ├── mvnw / mvnw.cmd              # Maven wrapper scripts
│   ├── pom.xml                      # Java 21, Spring Boot 4.1.0, Spring AI 2.0.0
│   └── src/main/java/MyDev/backend/
│       ├── config/                  # AppConfig (async executor), CorsConfig, CryptoConfig, SecurityConfig
│       ├── controllers/             # AuthController, RepoController, ChatController
│       ├── dto/                     # Request/response records (Repository, ChatSession, Citation, etc.)
│       ├── entity/                  # JPA entities: User, Repository, ChatSession, ChatMessage
│       ├── exceptions/              # Custom exceptions & GlobalExceptionHandler
│       ├── repository/              # Spring Data JPA repositories
│       ├── security/                # AppUserPrincipal, CurrentUser, GithubOAuth2UserService
│       └── services/
│           ├── ai/                  # CodeContextRetriever, ChatPromptBuilder, ChatStreamHandler, CitationMapper
│           ├── github/              # GithubApiClient, GitHubRateLimiter
│           ├── indexing/            # IndexingService, CodeFileFilter, CodeChunker
│           ├── ChatService.java
│           ├── RepoService.java
│           └── UserService.java
└── client/                          # Next.js web application
    ├── app/                         # App Router pages (/, /login, /auth/callback, /dashboard/*, /chat/[repoId])
    ├── components/
    │   ├── chat/                    # ChatView, ChatSidebar, ChatMessages, ChatComposer, CitationChips, IndexingState
    │   ├── dashboard/               # RepoDashboard, RepoCard, OverviewDashboard, SettingsDashboard
    │   ├── icons/                   # MyDev, GitHub, and language icons
    │   ├── layout/                  # AppShell sidebar & header
    │   ├── providers/               # QueryProvider, RequireAuth, ThemeProvider
    │   └── ui/                      # Reusable shadcn / Base UI components
    ├── hooks/                       # use-auth, use-repos, use-chat, use-mobile
    ├── lib/                         # API client (api.ts), SSE reader (stream-chat.ts), query-keys, nav config
    └── proxy.ts                     # Route protection proxy using the mydev_auth cookie
```

---

## How It Works

1. **Sign In & Sync:** Users authenticate via GitHub OAuth2 (`/oauth2/authorization/github`). The backend encrypts and stores the GitHub access token, then syncs accessible repositories from the GitHub API (`GET /user/repos`).
2. **Indexing Pipeline (`IndexingService`):**
   - Triggering `POST /api/repos/{id}/index` sets the repository status to `INDEXING` and runs indexing asynchronously on the `indexingExecutor` thread pool.
   - Existing vectors for the repository are cleared, and the recursive Git tree for the repository's default branch is fetched.
   - `CodeFileFilter` excludes ignored directories (`node_modules`, `.git`, `dist`, `build`, `target`, `.next`, `vendor`, `__pycache__`, `.idea`, `.vscode`, `coverage`, `out`), dotfiles, lockfiles (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `composer.lock`, `cargo.lock`, `poetry.lock`), and files exceeding `app.indexing.max-file-bytes` (default `102400` bytes). Eligible source, config, and doc files are fetched with a configurable delay (`GitHubRateLimiter`).
   - `CodeChunker` prepends `// File: <path>` and splits contents into token chunks with metadata (`repoId`, `filePath`, `language`, `chunkIndex`), writing them in batches of 32 to `VectorStore`.
   - The frontend polls `/api/repos/{id}/status` until status becomes `READY` (or `FAILED`).
3. **RAG Chat (`ChatService`):**
   - `CodeContextRetriever` queries `VectorStore` for the top `8` chunks matching the user's question filtered by `repoId`.
   - `ChatPromptBuilder` constructs a system prompt instructing the model to answer concisely using only the retrieved code context and cite file paths/line ranges.
   - `ChatStreamHandler` streams tokens from OpenAI via Spring AI's `ChatClient` over an `SseEmitter` (180s timeout), saves the assistant message and citations to `chat_messages`, and emits `user_message`, `token`, `assistant_message`, and `done` SSE events.

---

## Prerequisites

- **Java 21** (JDK 21)
- **Node.js** (v20+ recommended) & **npm**
- **Docker** & **Docker Compose**
- A **GitHub OAuth App** (Client ID & Client Secret)
- An **OpenAI API Key**

---

## Getting Started

### 1. Start PostgreSQL & pgvector

From the repository root, start the database container:

```bash
docker compose up -d
```

This starts PostgreSQL 16 with `pgvector` on **`localhost:5433`** (`mydev` database, user `postgres`, password `postgres`) and runs `docker/postgres/init-extensions.sql`.

### 2. Configure GitHub OAuth

Create a GitHub OAuth App in your GitHub Developer Settings with:
- **Homepage URL:** `http://localhost:3000`
- **Authorization callback URL:** `http://localhost:8080/login/oauth2/code/github`

### 3. Configure & Run the Backend

`backend/src/main/resources/application.properties` is gitignored. Create it (or supply the properties via environment variables / `.env` when launching from VS Code) with the required configuration:

```properties
# Database
spring.datasource.url=jdbc:postgresql://localhost:5433/mydev
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.hibernate.ddl-auto=update

# Session cookie (matches logout cleanup in SecurityConfig)
server.servlet.session.cookie.name=MYDEV_SESSION

# GitHub OAuth2
spring.security.oauth2.client.registration.github.client-id=YOUR_GITHUB_CLIENT_ID
spring.security.oauth2.client.registration.github.client-secret=YOUR_GITHUB_CLIENT_SECRET
spring.security.oauth2.client.registration.github.scope=read:user,repo

# Spring AI (OpenAI + PgVector)
spring.ai.openai.api-key=YOUR_OPENAI_API_KEY
spring.ai.vectorstore.pgvector.initialize-schema=true

# MyDev Application Settings
app.frontend-url=http://localhost:3000
app.cors.allowed-origins=http://localhost:3000
app.token-encryptor-password=YOUR_ENCRYPTOR_PASSWORD
app.token-encryptor-salt=YOUR_HEX_SALT

# Optional tuning (defaults shown)
app.github.api-delay-ms=50
app.indexing.chunk-size=800
app.indexing.max-file-bytes=102400
```

> **Note:** `app.token-encryptor-salt` is passed to Spring Security's `Encryptors.text(password, salt)` and must be a valid hex-encoded string (e.g., 16+ hex characters).

Run the backend from `backend/`:

```bash
# macOS / Linux
./mvnw spring-boot:run

# Windows (PowerShell / CMD)
.\mvnw.cmd spring-boot:run
```

The backend listens on `http://localhost:8080` by default. You can also launch `BackendApplication` directly using `.vscode/launch.json` (which loads `${workspaceFolder}/.env`).

### 4. Configure & Run the Frontend

Create `client/.env.local` if your backend is not running on the default `http://localhost:8080`:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080
```

Install dependencies and start the Next.js development server:

```bash
cd client
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## API Reference

All `/api/**` endpoints require an authenticated session except `/api/auth/login-url`.

### Auth (`/api/auth`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/auth/login-url` | Returns the GitHub OAuth2 authorization path (`/oauth2/authorization/github`) |
| `GET` | `/api/auth/me` | Returns the currently authenticated user (`UserResponse`) |
| `POST` | `/api/auth/logout` | Invalidates the session and clears `MYDEV_SESSION` (`204 No Content`) |

### Repositories (`/api/repos`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/repos?refresh=true` | Syncs repos from GitHub (when `refresh=true`) or returns stored repos (`refresh=false`) |
| `GET` | `/api/repos/{id}` | Returns details for a specific repository owned by the user |
| `POST` | `/api/repos/{id}/index` | Starts asynchronous indexing for the repository (`202 Accepted`) |
| `GET` | `/api/repos/{id}/status` | Returns current `IndexStatusResponse` (status, file counts, chunk count, errors) |

### Chat (`/api/chat`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/chat/sessions` | Creates a new chat session (`{ repositoryId, title? }`) for a `READY` repository |
| `GET` | `/api/chat/sessions?repositoryId={id}` | Lists chat sessions for a repository |
| `GET` | `/api/chat/sessions/{id}` | Returns all messages and citations for a chat session |
| `POST` | `/api/chat/sessions/{id}/messages` | Sends a user prompt (`{ content }`) and streams the reply via SSE (`user_message`, `token`, `assistant_message`, `done`) |

---

## Frontend Routes

| Route | Description |
| :--- | :--- |
| `/` | Public landing page with GitHub sign-in entry points |
| `/login` | Sign-in page handling OAuth redirect and errors |
| `/auth/callback` | OAuth callback page verifying the session and redirecting to `/dashboard` |
| `/dashboard` | Repository catalog with search, status/visibility filters, sync, and indexing controls |
| `/dashboard/overview` | Workspace statistics, status breakdown, and recently indexed repositories |
| `/dashboard/settings` | Connected GitHub profile details, theme toggle, and logout |
| `/chat/[repoId]` | Repository chat workspace with session sidebar, indexing progress view, streaming markdown replies, and GitHub citation chips |
