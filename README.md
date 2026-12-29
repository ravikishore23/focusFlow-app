# Focus Flow

Focus Flow is a study and productivity workspace for the browser and desktop. It brings focus timers, tasks, notes, scheduling, media tools, and the Fox AI assistant into one study room.

The project was previously named CleverFox. Some existing database names and local storage paths retain that name for compatibility.

## Features

- **Focus timer:** configurable focus sessions and breaks.
- **Tasks:** subtasks, priorities, deadlines, and progress tracking.
- **Notes:** search, categories, tags, pinned notes, and favorites.
- **Calendar:** create and manage scheduled events.
- **Fox AI:** chat, saved conversations, and agent tools for study and local workflows.
- **Media tools:** music, Spotify integration, video sessions, and image or video backgrounds.
- **Desktop workspace:** an Electron wrapper with local file and process integrations.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite 7, Chakra UI, Mantine, Tailwind CSS |
| Backend | Node.js, Express, TypeScript |
| Database | MongoDB with Mongoose |
| Real-time communication | Socket.IO |
| Desktop | Electron |
| AI | Ollama-compatible chat completion API |

## Prerequisites

- Node.js **22.12 or newer in the 22.x release line**, with npm.
- A running local or remote MongoDB instance for tasks, notes, calendar events, and saved conversations.
- An Ollama-compatible endpoint and an available model for Fox AI. The workspace can be started without AI credentials.

## Getting started

Run these commands from the project root.

### 1. Install dependencies

The frontend and Electron dependencies are managed at the root. The backend requires a separate installation.

```sh
npm install
npm --prefix backend install
```

### 2. Create environment files

In PowerShell:

```powershell
Copy-Item client/.env.example client/.env
Copy-Item backend/.env.example backend/.env
```

On macOS or Linux:

```sh
cp client/.env.example client/.env
cp backend/.env.example backend/.env
```

Skip copying any file you have already configured. Environment files belong in `client/` and `backend/`; the root `.env.example` only points to these templates.

Set the database connection in `backend/.env`:

```dotenv
PORT=3001
FRONTEND_ORIGIN=http://127.0.0.1:5173
MONGODB_URI=mongodb://127.0.0.1:27017/cleverfox
```

Keep the default API address in `client/.env`:

```dotenv
VITE_API_BASE_URL=http://127.0.0.1:3001
```

### 3. Start the application

```sh
npm run dev
```

This starts **both** the Vite frontend and backend API.

- Study room: <http://127.0.0.1:5173>
- API health check: <http://127.0.0.1:3001/health>

The browser opens directly into the study room. The Electron app starts on the landing page.

## Fox AI configuration

The active provider factory in `backend/src/ai/providers/index.ts` uses the Ollama adapter. Although the backend environment template mentions `AI_PROVIDER=mock` and `OPENAI_API_KEY`, those settings do not switch the active provider.

For the default hosted endpoint, add the following to `backend/.env`:

```dotenv
OLLAMA_BASE_URL=https://ollama.com/v1
OLLAMA_API_KEY=your-api-key
OLLAMA_MODEL=deepseek-v3.1:671b-cloud
```

Use a model available to your provider account. For a local Ollama server, set `OLLAMA_BASE_URL=http://127.0.0.1:11434/v1` and set `OLLAMA_MODEL` to an installed model. The adapter accepts an optional API key.

The backend recognizes the model aliases `deepseek`, `qwen`, and `gpt`. Override their model IDs with `OLLAMA_MODEL_DEEPSEEK`, `OLLAMA_MODEL_QWEN`, and `OLLAMA_MODEL_GPT`, respectively. A model selected by a request takes precedence over the default.

The client template also contains `VITE_FOX_AI_MODELS` and `VITE_FOX_AI_DEFAULT_MODEL`. Its example keys `gwen` and `gpt_model` do not match the backend aliases; align any configured model keys with the backend mappings.

## Optional integrations

### Spotify

Set `VITE_SPOTIFY_CLIENT_ID` in `client/.env` to your Spotify application's client ID. Register the exact frontend origin you use, such as `http://127.0.0.1:5173`, as the redirect URI in your Spotify app settings. The frontend uses authorization code flow with PKCE.

The backend's `/spotify/status` endpoint currently returns HTTP 501. The backend `SPOTIFY_*` template variables do not provide a complete backend OAuth implementation.

### Local agent paths

The backend accepts `OBSIDIAN_VAULT_PATH` for notes and `CODE_WORKSPACE_PATH` for generated code. On Windows, these default to `Documents/CleverFox_Notes` and `Documents/CleverFox_Code` under the user profile.

`LOCAL_AGENT_ENABLED` defaults to `true` and controls the `/ai/agent/propose`, `/ai/agent/execute`, and `/ai/agent/stream/:id` routes. Other AI routes are mounted separately. Agent features include local file and command operations; review proposed actions before executing them.

## Development commands

Run these commands from the project root:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the frontend and backend together. |
| `npm run dev:all` | Start the frontend and backend together, like `dev`. |
| `npm run dev:web` | Start only the frontend on port 5173. |
| `npm run dev:client` | Alias for `dev:web`. |
| `npm run dev:api` | Start only the backend in watch mode. |
| `npm run dev:electron` | Start or reuse development servers, then launch Electron. |
| `npm run electron:dev` | Build Electron code and launch it against an existing Vite server. |
| `npm run electron:build` | Compile Electron main and preload code. |
| `npm run build` | Build Electron code, check referenced TypeScript projects, and build the frontend. |
| `npm run lint` | Run ESLint on `client/src`. |
| `npm run preview` | Preview the built frontend. |
| `npm --prefix backend run build` | Compile the backend separately. |
| `npm --prefix backend start` | Run the compiled backend. |

`npm run dev:reset` stops stale Vite processes and forcibly frees port 5173 before starting the frontend. The Electron development launcher can invoke this command when it needs to start Vite.

## Build and preview

```sh
npm run build
npm --prefix backend run build
```

Build output is written to:

- `client/dist-react/`: frontend assets.
- `electron/dist/`: Electron main and preload bundles.
- `backend/dist/`: compiled backend.

To preview the frontend with the compiled backend, run these commands in separate terminals from the project root:

```sh
npm --prefix backend start
```

```sh
npm run preview
```

The root build does not compile the backend or create a distributable desktop installer. No desktop packaging command is currently defined.

## Project structure

```text
focusFlow-app/
|-- client/
|   |-- public/                 Static assets
|   |-- src/
|   |   |-- components/ui/      Pages and study room tools
|   |   `-- lib/                Spotify and YouTube helpers
|   |-- .env.example
|   `-- vite.config.ts
|-- backend/
|   |-- src/
|   |   |-- ai/                 Providers and agent orchestration
|   |   |-- config/             Environment configuration
|   |   |-- db/                 MongoDB connection
|   |   |-- models/             Mongoose models
|   |   |-- realtime/           Video session signaling
|   |   |-- routes/             REST and AI endpoints
|   |   `-- index.ts            API entry point
|   |-- .env.example
|   `-- package.json
|-- electron/                  Desktop main process and preload bridge
|-- scripts/                   Build and development utilities
`-- package.json               Frontend, desktop, and orchestration scripts
```

## Troubleshooting and current limitations

- **API requests fail:** verify that the backend is running and `/health` responds. Fox AI currently uses `http://localhost:3001` directly, while other tools read `VITE_API_BASE_URL`; changing that variable alone does not move all API traffic.
- **Database features fail or time out:** check that MongoDB is reachable and `MONGODB_URI` or its supported alias, `MONGODB_URL`, is set. A successful health check only confirms that the HTTP server is running.
- **Port 5173 is occupied:** stop the conflicting process. Vite is configured to require that port.
- **Environment changes do not appear:** restart the relevant development server after editing its `.env` file.
- **AI requests fail:** verify the Ollama endpoint, credentials, and selected model. Setting `AI_PROVIDER=mock` does not enable a mock provider in the current implementation.
- **Missing backgrounds or media:** some media and `client/public/background-images/` are excluded from version control. Add local assets or select an available background in the UI.
- **Authentication:** login and signup screens use placeholder callbacks in `client/src/App.tsx`; they do not implement account authentication.
