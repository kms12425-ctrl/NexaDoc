**English** | [简体中文](./README.zh-CN.md)

# NexaDoc

> Real-time collaborative document editor built with React + TipTap, Yjs CRDT, Express/WebSocket, and MongoDB.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![TipTap](https://img.shields.io/badge/TipTap-2-0EA5E9)
![Yjs](https://img.shields.io/badge/Yjs-CRDT-FF6B35)
![MongoDB](https://img.shields.io/badge/MongoDB-7-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 🌟 Why NexaDoc

NexaDoc is more than a text editor — it is a collaboration-first workspace built around four ideas:

- **Real-time by design** — Yjs CRDT keeps every keystroke conflict-free, with live cursors, typing indicators, and presence.
- **Two editors, one workspace** — rich-text documents and Markdown documents share the same home, permissions, and deployment; Markdown adds live split preview, tags, full-text search, wiki links, backlinks, and multi-format export.
- **Your data stays yours** — MongoDB + IndexedDB persistence, self-hosted via Docker, with RBAC, comments, and version snapshots.
- **Production-ready from day one** — single-origin Express deployment, split nginx deployment, health checks, and graceful shutdown.

> New to the project? Start with [Features](#-features) or jump to [Quick Start](#-quick-start).

---

## ✨ Features

| Category | Description |
|---|---|
| **Real-time collaboration** | Conflict-free concurrent editing powered by Yjs CRDT; changes sync instantly across all online users |
| **Presence awareness** | Collaborator avatars (excluding yourself), typing indicator, and named cursors with user colors; cleared immediately when a user leaves |
| **Document title sync** | Renaming a document in the editor title bar is broadcast to every open tab through Yjs awareness |
| **Rich text editing** | 13 font families, 15 font sizes (8 pt – 72 pt), bold/italic/underline/strikethrough, text color and highlight, alignment, ordered/unordered lists, indentation, hyperlinks |
| **Markdown editing** | Left source + right live preview, GFM, wiki links and backlinks, tags, full-text search, and export to Markdown/HTML/PDF/DOCX |
| **Document management** | Create (with a custom name, shown immediately in the editor), rename, search, and delete — all through inline modals (no browser `prompt()`) |
| **Offline support** | Local persistence via `y-indexeddb`; reconnects and syncs automatically after going offline |
| **Export** | One-click export to PDF (`html2pdf.js`) and DOCX (`file-saver`) |
| **Word count** | Live word and character counts in the editor status bar |
| **Responsive UI** | Works on desktop, tablet, and mobile |

---

## 🏗️ Architecture

```mermaid
graph TD
    subgraph Browser ["Browser (client)"]
        UI["React UI\n(DocsPage / Editor)"]
        TT["TipTap editor\n(rich text)"]
        YJ["Yjs CRDT\n(y-prosemirror binding)"]
        IDB["IndexedDB\n(y-indexeddb)"]

        UI --> TT
        TT <--> YJ
        YJ --> IDB
    end

    subgraph Server ["Node.js server process (:3001)"]
        EX["Express\n(REST API / /health)"]
        YWS["Yjs WebSocket server\n(/yjs)"]
        NTF["Notification service\n(/ws)"]
    end

    YJ <-->|"WebSocket /yjs"| YWS
    UI <-->|"WebSocket /ws"| NTF
    UI <-->|"REST /api"| EX

    subgraph Storage ["Persistence"]
        MONGO["MongoDB\n(documents / users / permissions / snapshots / comments)"]
    end

    EX --> MONGO
    YWS --> MONGO
```

> **Single-process server**: the backend is one Node.js process (port 3001) that provides:
> - Express REST API (`/api/*`) and the `/health` health-check route
> - Yjs WebSocket sync service (`/yjs`) built on y-websocket for real-time CRDT sync
> - Notification WebSocket service (`/ws`) for real-time events such as share invitations
> - MongoDB persistence (document CRDT state, users, permissions, snapshots, comments)

---

## 🚀 Quick Start

The main implementation lives in `client/` (React + Vite + TipTap) and `server/` (Express + ws + MongoDB).

### Option 1: Docker (recommended)

```bash
cp .env.example .env      # optional: override ports and JWT secret
# PowerShell: Copy-Item .env.example .env
docker compose up --build # → http://localhost:3001
```

- Single-image, same-origin deployment: Express serves the built frontend together with `/api`, `/yjs`, and `/ws` (see `server/src/server.ts`)
- Health check: `curl http://localhost:3001/health` → `{"status":"ok",...}`
- Data is stored in the Docker volume `mongo-data`; `docker compose down -v` removes it
- If host port 3001 is already in use: `APP_PORT=8080 docker compose up --build`

### Option 2: Local development (hot reload)

```bash
# 1) MongoDB (install locally or run a container)
docker run -d --name mongo -p 27017:27017 mongo:7

# 2) Backend on :3001
cd server && npm ci && npm run dev

# 3) Frontend on :5173 (Vite proxies /api, /yjs, /ws to :3001)
cd client && npm ci && npm run dev
```

Open <http://localhost:5173>.

### Tests

```bash
cd server && npm test          # Vitest (mongodb-memory-server, does not touch your local DB)
cd client && npm test          # Vitest + Testing Library
cd client && npm run test:e2e  # Playwright (starts both dev servers automatically)

# Run e2e against a deployed stack:
#   bash: PLAYWRIGHT_BASE_URL=http://localhost:3001 npx playwright test
#   PowerShell: $env:PLAYWRIGHT_BASE_URL="http://localhost:3001"; npx playwright test
docker compose -f compose.yml -f compose.e2e.yml run --rm e2e   # or run inside containers
```

### Split deployment (optional)

```bash
docker compose -f compose.split.yml up --build   # nginx(:8080) + node(:3001) + mongo
```

> If Docker Desktop was just restarted, image pulls or dependency installs may fail because
> Windows system proxy settings are inherited. Temporarily disable the system proxy and restart
> Docker (`docker info` should show the internal proxy `http.docker.internal:3128`).

---

## 📁 Project Structure

```
nexadoc/
│
├── client/                         # Vite + React frontend
│   ├── index.html                  # Application entry HTML
│   ├── vite.config.ts              # Vite config (including /api proxy)
│   ├── package.json
│   └── src/
│       ├── main.tsx                # React DOM entry
│       ├── App.tsx                 # Routes: / → DocsPage, /document/:id → Editor
│       ├── index.css               # Design system (CSS variables, fonts, editor styles)
│       │
│       ├── types/index.ts          # Shared types (RBAC roles, document interfaces, etc.)
│       │
│       ├── components/
│       │   ├── DocsPage.tsx        # Home page — document list, search, create/delete modals
│       │   ├── Editor.tsx          # Editor — TipTap + Yjs binding, toolbar, export
│       │   ├── EditorToolbar.tsx   # Editor toolbar
│       │   ├── LoginPage.tsx       # Login page
│       │   ├── RegisterPage.tsx    # Registration page
│       │   ├── CommentPanel.tsx    # Comment panel
│       │   ├── ShareModal.tsx      # Share modal
│       │   └── VersionHistoryModal.tsx  # Version history modal
│       │
│       ├── contexts/
│       │   └── AuthContext.tsx     # Auth context (login/register/logout state)
│       │
│       ├── services/
│       │   ├── api.ts              # REST API wrapper
│       │   ├── yjsProvider.ts      # Yjs document + IndexedDB + WebSocket provider
│       │   └── storage.ts          # localStorage helpers
│       │
│       ├── extensions/
│       │   └── FontSize.ts         # Custom TipTap font-size extension
│       │
│       └── utils/
│           └── generateId.ts       # Deterministic slug ID from a document name
│
├── server/                         # Node.js + Express + ws + Yjs backend
│   ├── src/
│   │   ├── server.ts               # Main service — Express, Yjs WS, static hosting, graceful shutdown
│   │   ├── db.ts                   # MongoDB connection management
│   │   ├── auth.ts                 # JWT signing and verification
│   │   ├── rbac.ts                 # RBAC roles and ability contract (getAbilities)
│   │   ├── persistence.ts          # Yjs document persistence (MongoDB reads/writes)
│   │   ├── notifications.ts        # Real-time notification service
│   │   ├── docId.ts                # docId encoding and normalization
│   │   ├── types.ts                # Shared type definitions
│   │   └── routes/
│   │       ├── documents.ts        # Document CRUD routes
│   │       ├── sharing.ts          # Sharing and permission routes
│   │       ├── snapshots.ts        # Version snapshot routes
│   │       └── comments.ts         # Comment routes
│   └── package.json
│
├── docs/                           # Project documentation
│   ├── 选题提案.md                  # Course project proposal (archive)
│   ├── UPGRADE_PLAN.md             # Upgrade plan
│   ├── 阶段一/                      # Phase 1 docs (architecture upgrade plan and changelog)
│   ├── 阶段二/                      # Phase 2 docs (persistence/sharing/comments plan)
│   └── 阶段三/                      # Phase 3 docs (testing/containerization/CI plan)
│
├── Dockerfile                      # Unified multi-stage build (client build + server runtime)
├── compose.yml                     # One-command startup: app + mongo
├── compose.split.yml               # Split deployment: nginx + node + mongo
├── compose.e2e.yml                 # e2e test container
└── .env.example                    # Environment variable template
```

---

## ⚙️ Requirements

| Tool | Minimum version |
|---|---|
| Node.js | 18.x |
| npm | 9.x |

---

## 🌍 Environment Variables

### Client (`client/`)

Create `client/.env.local` for local development:

```env
VITE_API_URL=http://localhost:3001
VITE_YJS_URL=ws://localhost:3001/yjs
```

Production example:

```env
VITE_API_URL=https://your-domain.com
VITE_YJS_URL=wss://your-domain.com/yjs
```

### Server (`server/`)

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3001` | Server listening port |
| `MONGO_URI` | `mongodb://localhost:27017` | MongoDB connection string |
| `DB_NAME` | `nexadoc` | MongoDB database name |
| `JWT_SECRET` | `dev-secret-change-in-production` | JWT signing secret (must be changed in production) |
| `CLIENT_ORIGIN` | `http://localhost:5173` | Frontend origin allowed by CORS |
| `CLIENT_DIST` | unset | Frontend static assets directory (set to `/app/public` for same-origin production deployment) |
| `MARKDOWN_SHARING_ENABLED` | `true` | Invite-based Markdown sharing. When set to `false`, only the owner can access Markdown documents. |
| `MARKDOWN_COLLAB_ENABLED` | `true` | Real-time Markdown collaboration. When set to `false`, Markdown uses REST autosave. |

Local startup and Docker Compose enable Markdown sharing and real-time collaboration by default. If an older environment explicitly set these flags to `false`, remove the overrides and restart the application.

---

## 🔄 Real-time Sync Flow

```
User types in the TipTap editor
      ↓
TipTap emits an update event
      ↓
Yjs CRDT merges the change locally (conflict-free)
      ↓
y-websocket sends the update to the server (:3001/yjs)
      ↓
Server broadcasts the update to all clients in the same document room
      ↓
Other clients apply the change via Yjs (and update IndexedDB)
      ↓
TipTap re-renders the document
```

---

## 🧩 Core Modules

### `client/src/components/Editor.tsx`
The core application component, responsible for:
- Rich text editing with TipTap, including the custom font-size extension
- Binding TipTap to Yjs CRDT through `y-prosemirror` for real-time collaboration
- Managing Yjs `awareness` for collaborator cursors and typing presence
- Title sync — title changes are broadcast to every open tab through `awareness`
- Top bar with back navigation, editable title, collaborator avatars, connection status, mode switch, and export buttons
- Live word and character counts

### `client/src/components/DocsPage.tsx`
The document home page, responsible for:
- Listing owned and shared documents
- Full-text search by document name
- Creating documents through an inline modal (instead of `window.prompt`)
- Delete confirmation modal
- Colorful document cards with relative timestamps

### `client/src/services/yjsProvider.ts`
Creates and configures the Yjs collaboration stack:
- `Y.Doc` — the shared CRDT document
- `IndexeddbPersistence` — local offline persistence
- `WebsocketProvider` — real-time sync through y-websocket

### `server/src/server.ts`
The main Express + Yjs WebSocket service:
- `/health` health-check endpoint (including database connection status)
- `/api/*` REST API routes (documents, sharing, snapshots, comments)
- `/yjs` Yjs WebSocket sync service (with JWT authentication and permission checks)
- `/ws` notification WebSocket service
- Serves frontend static assets in production
- Supports graceful shutdown on SIGTERM/SIGINT (flushes document state before closing connections)

### `server/src/rbac.ts`
RBAC permission model:
- Role hierarchy: reader → commenter → editor → administrator → owner
- `getAbilities(role)` returns an ability contract (canView / canEdit / canDelete / canShare / canComment / canViewHistory)
- The frontend consumes these booleans directly to show or hide UI

---

## 🖥️ Supported Fonts

Font sizes range from **8 pt to 72 pt** (standard document pt units), with 15 selectable sizes.

| Font | Category |
|---|---|
| Arial | Sans-serif |
| Times New Roman | Serif |
| Roboto | Sans-serif |
| Open Sans | Sans-serif |
| Lato | Sans-serif |
| Montserrat | Sans-serif |
| Poppins | Sans-serif |
| Raleway | Sans-serif |
| Ubuntu | Sans-serif |
| Playfair Display | Display serif |
| Merriweather | Serif |
| Source Code Pro | Monospace |
| Nunito | Rounded sans-serif |

---

## 🔧 Available Scripts

### Client (`client/`)

| Script | Description |
|---|---|
| `npm run dev` | Start the Vite dev server (hot reload) |
| `npm run build` | Build the production bundle |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm test` | Run Vitest unit tests |
| `npm run test:e2e` | Run Playwright e2e tests |

### Server (`server/`)

| Script | Description |
|---|---|
| `npm run dev` | Start the development server (hot reload) |
| `npm start` | Start the production server |
| `npm test` | Run Vitest unit and API tests |
| `npm run build` | Compile TypeScript to `dist/` |

---

## 🚧 Known Limitations & Roadmap

- **Server modularization** — `server/src/` is currently a flat structure and can later be split by domain into `modules/`
- **Link sharing** — currently invite-by-username only; link sharing and "anyone with the link" access can be added later
- **CI/CD** — `.github/workflows/` is reserved for lint/test/build pipelines
- **Internationalization** — frontend copy is hard-coded Chinese; `react-i18next` can be introduced later
- **Dark mode** — CSS variables are in place; a theme toggle can be added later

---

## 🤝 Contributing

1. Fork this repository
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Commit your changes: `git commit -m 'feat: add your feature'`
4. Push: `git push origin feat/your-feature`
5. Open a Pull Request

Please follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.

---

## 📄 License

[MIT](./LICENSE)
