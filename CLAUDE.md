# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System demo (used in a Claude Code workshop): Vue 3 frontend, Python FastAPI backend, in-memory mock data loaded from JSON (no database). `client/CLAUDE.md` and `server/CLAUDE.md` hold additional per-side guidance.

> ⚠️ **This repository and any fork you create are PUBLIC.** Do not commit credentials, internal hostnames, or private registry URLs. `client/.npmrc` pins the public npm registry and `client/package-lock.json` is gitignored to prevent locally-configured registries from leaking into commits — leave both in place.

## Critical Tool Usage Rules

### Subagents
- **vue-expert**: Vue 3 features, UI components, styling, client-side functionality.
  - **MANDATORY RULE: ANY time you need to create or significantly modify a .vue file, you MUST delegate to vue-expert**
- **code-reviewer**: Use after writing significant code.
- **Explore**: Codebase structure and pattern searches.
- **general-purpose**: Complex multi-step tasks that fit no other agent.

### Skills
- **backend-api-test**: Use when writing or modifying tests in `tests/backend` (pytest + FastAPI TestClient).
- Project slash commands live in `.claude/commands/` (`/start`, `/stop`, `/test`, `/demo-branch`, `/reset-branch`, `/optimize`).

### MCP Tools
- **ALWAYS use GitHub MCP tools** (`mcp__github__*`) for ALL GitHub operations
  - Exception: local branches only — use `git checkout -b` instead of `mcp__github__create_branch`
- **ALWAYS use Playwright MCP tools** (`mcp__playwright__*`) for browser testing
  - Test against: `http://localhost:3000` (frontend), `http://localhost:8001` (API)

## Commands

```bash
# Both servers (macOS/Linux): logs in /tmp/inventory-{backend,frontend}.log
./scripts/start.sh
./scripts/stop.sh

# Backend (port 8001, docs at /docs)
cd server && uv sync && uv run python main.py

# Frontend (port 3000)
cd client && npm install && npm run dev
cd client && npm run build        # production build -> client/dist/

# Backend tests (pytest config is tests/pytest.ini; test deps are uv dev-dependencies in server/pyproject.toml)
cd server && uv run pytest ../tests/backend
cd server && uv run pytest ../tests/backend/test_inventory.py::TestInventoryEndpoints::test_get_all_inventory
```

There is no linter, type checker, or frontend test suite configured.

## Architecture

**Backend (`server/`)** is a single FastAPI module. `mock_data.py` loads every `server/data/*.json` file into module-level lists at import time; `main.py` imports those lists, defines Pydantic response models, and filters in memory per request. Data never persists, and a server restart reloads it from JSON. `generate_data.py` regenerates the JSON datasets.

**Filtering** is the central cross-cutting concern:
- Frontend: `client/src/composables/useFilters.js` holds filter state as module-level refs (a singleton shared by `FilterBar.vue` and every view). `getCurrentFilters()` maps the Time Period filter to a `month` param.
- `client/src/api.js` drops any filter whose value is `'all'` before building query strings. Each API method passes only the params its endpoint supports.
- Backend: `apply_filters()` (warehouse exact match; category and status case-insensitive) and `filter_by_month()` (accepts `YYYY-MM` or `Q1-2025`..`Q4-2025` via `QUARTER_MAP`, matched against `order_date`).
- Inventory has no time dimension, so the month filter never applies to it. `/api/demand`, `/api/backlog`, `/api/spending/*`, and `/api/reports/*` ignore filters.

**Endpoints:** `/api/inventory[/{id}]` (warehouse, category), `/api/orders[/{id}]` (warehouse, category, status, month), `/api/dashboard/summary` (all four), `/api/demand`, `/api/backlog`, `/api/spending/{summary,monthly,categories,transactions}`, `/api/reports/{quarterly,monthly-trends}`. `purchase_orders.json` is loaded and `PurchaseOrder`/`CreatePurchaseOrderRequest` models exist, but no purchase-order route is implemented yet; the backlog endpoint derives `has_purchase_order` from that data.

**Frontend (`client/src/`):** routes are declared in `main.js` (`/`, `/inventory`, `/orders`, `/demand`, `/spending`, `/reports`). `views/Backlog.vue` exists but is not routed; backlog appears on the Dashboard through `BacklogDetailModal`. Global styles live in `App.vue`. The API base URL is hard-coded in `api.js` as `http://localhost:8001/api`, and the backend allows all CORS origins.

**i18n:** `composables/useI18n.js` provides `t('dot.path.key')` backed by `locales/en.js` and `locales/ja.js`, falling back to English. The locale persists in localStorage (`app-locale`) and also drives currency (en → USD, ja → JPY; see `utils/currency.js`). New UI strings must be added to both locale files.

**Tests:** `tests/backend/conftest.py` adds `server/` to `sys.path`, imports `app` from `main`, and provides a `client` TestClient fixture. Tests run against the real JSON data, so changing data files can break assertions.

## Conventions and Gotchas
1. Use unique keys in `v-for` (`sku`, `month`, etc.), not `index`.
2. Validate dates before calling `.getMonth()`.
3. Update the Pydantic models in `main.py` whenever the JSON data structure changes; `response_model` validation fails otherwise.
4. Revenue goals: $800K/month for a single month, $9.6M YTD across all months.
5. Always document non-obvious logic changes with comments that explain why, not what.

## Design System
- Colors: slate/gray (#0f172a, #64748b, #e2e8f0)
- Status: green/blue/yellow/red
- Charts: custom SVG; CSS Grid for layouts
- No emojis in UI
