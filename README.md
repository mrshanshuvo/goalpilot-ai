# GoalPilot AI

Express 5 prototype for AI-assisted goal planning, daily task breakdown, and progress evaluation using OpenRouter (`openai` SDK), Swagger UI, and local JSON file persistence.

> **Project Status:** Experimental prototype. The backend REST API and Swagger UI (`/swagger`) are functional, while the static frontend (`public/index.html`) currently has a response-shape mismatch with `POST /api/analyze-goal` and no automated tests exist.

## Key Features

- **AI Goal Breakdown (`ai-agents.js` -> `analyzeGoal`)**: Calls OpenRouter (`arcee-ai/trinity-large-preview:free`) to generate a structured goal summary, achievability check, confidence score, required resources, daily tasks, obstacles, and success metrics.
- **AI Progress Evaluation (`ai-agents.js` -> `evaluateGoal`)**: Evaluates completed vs. total tasks and elapsed days to return `{ progress, status, feedback, next_steps }`.
- **JSON File Persistence (`storage.js`)**: Stores goals, tasks, and progress records in `data/goals.json`, `data/tasks.json`, and `data/progress.json`.
- **Interactive API Docs**: Serves Swagger UI at `GET /swagger` via `swagger-jsdoc` and `swagger-ui-express`.

## Technology Stack

- **Runtime & Framework**: Node.js (ESM), Express 5 (`express@5.2.1`), `cors`, `dotenv`
- **AI Client**: `openai` SDK configured for `https://openrouter.ai/api/v1` (`arcee-ai/trinity-large-preview:free`)
- **Documentation**: `swagger-jsdoc`, `swagger-ui-express`
- **Storage**: Local JSON files (`data/*.json`)
- **Frontend**: Static `public/index.html`

## Project Structure

```text
.
├── ai-agents.js       # OpenRouter LLM prompts and JSON extraction
├── server.js          # Express 5 server, REST routes, and Swagger JSDoc setup
├── storage.js         # JSON file persistence helpers (data/*.json)
├── public/
│   └── index.html     # Static HTML/CSS/JS prototype UI
└── package.json
```

## Prerequisites

- **Node.js** `18+`
- An **OpenRouter API key** (`OPENROUTER_API_KEY`)

## Installation & Setup

```bash
git clone https://github.com/mrshanshuvo/goalpilot-ai.git
cd goalpilot-ai
npm install
```

Create a `.env` file in the project root (no `.env.example` is committed):

```ini
OPENROUTER_API_KEY=your_openrouter_api_key
PORT=5000
```

## Running the Application

```bash
npm start
```

- API & UI: `http://localhost:5000`
- Swagger UI: `http://localhost:5000/swagger`

> **Note:** `package.json` defines `"dev": "nodemon server.js"`, but `nodemon` is not listed in `dependencies` or `devDependencies`. Use `npm start` or `node --watch server.js` unless `nodemon` is installed globally.

## API Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/swagger` | Interactive Swagger UI |
| `GET` | `/api/goals` | List all saved goals |
| `GET` | `/api/goals/:goalId` | Get a goal and its associated tasks |
| `POST` | `/api/analyze-goal` | Analyze `{ goalText, durationDays }`, persist goal & daily tasks, and return `{ goal, tasks }` |
| `PATCH` | `/api/tasks/:taskId` | Update task completion/fields |
| `POST` | `/api/goals/:goalId/evaluate` | Evaluate progress for a goal via LLM and persist evaluation |

## Known Limitations

- **Frontend/Backend Contract Mismatch**: `public/index.html` (`renderPlan`) expects `data.goal_summary`, `data.daily_tasks`, `data.confidence_score`, and `data.final_recommendation`, whereas `POST /api/analyze-goal` in `server.js` returns `{ goal, tasks }`.
- **UI Coverage**: `public/index.html` does not expose goal listing, task toggling, or progress evaluation views.
- **No Automated Tests**: `npm test` is a placeholder.
