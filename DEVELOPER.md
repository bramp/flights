# DEVELOPER.md — Developer Guide & Best Practices

## Prerequisites
- **Python:** 3.12+ (managed via [`uv`](https://docs.astral.sh/uv/))
- **SQLite3:** Built into Python standard library (`sqlite3`)
- **Node.js:** 20+ and npm for the Playwright UX tests

## Quick Start

### 1. Install Dependencies
```bash
uv sync
npm ci
npx playwright install chromium
```

The development dependencies include `httpx2` for Starlette's test client and
the pytest-playwright `base-url` extra for its supported URL fixture.

### 2. Run the Application Server
```bash
uv run uvicorn backend.app.main:app --reload --port 8000
```
Then open **http://127.0.0.1:8000** in your browser.

If you run without `--reload`, restart the server after Python changes. Static
frontend files can update while the running backend still has the old API.
Dependency updates require a restart even when `--reload` is enabled.
Optimization responses carry an `api_version`; the frontend rejects mismatched
versions with restart instructions instead of rendering incompatible results.
Keep the response version and frontend version check aligned when changing this
contract.

### 3. Run Formatting, Linting & Tests
```bash
uv run ruff format .
uv run ruff check --fix .
node --check backend/app/static/app.js
uv run pytest
npm run test:ux
```

Pytest runs doctests in all Python modules under `backend/` and `tests/`. To run
only the backend examples, use `uv run pytest --doctest-modules backend/`.
During pytest doctests, a fixture blocks `socket.socket.connect`, `connect_ex`,
`socket.getaddrinfo`, and fast-flights' live client. This protects those paths;
it is not a general network sandbox. Use offline providers or mocked transports
in examples. `FARESPLIT_TESTING=1` enables the simulator but does not block live
providers. Ordinary tests are not subject to this fixture, and running
`python -m doctest` directly does not activate it.
Pytest can also supply setup through `getfixture("name")`, but examples that
use it cannot run with Python's standalone doctest runner.

The Playwright suite serves the real frontend on port **8765** and mocks every
`/api/` request. It does not start the FastAPI backend, contact flight providers,
or consume API quota. Keep port 8765 free when running it.

Tests run in desktop and mobile Chromium, covering Optimize submissions and
loading states, results and ticket details, strategy selection, stale results,
HTTP/network errors and retry, trip editing, saved state, reset, and cache clearing.
Uncaught browser errors and unexpected API requests fail the tests. Failed tests
save screenshots and traces under `test-results/`.

The API and real-backend browser tests use temporary SQLite databases and never
clear the application's `flights_cache.db`. Importing the ASGI application does
not create a cache; the default cache is opened when the server starts. Set
`PLAYWRIGHT_TEST_OUTPUT_DIR` to change the browser artifact directory when existing
test results need to be preserved.

Provider regressions feed synthetic upstream HTML through the actual fast-flights
parser, covering missing result groups, unpriced itineraries, malformed data,
retries, fallback, and repeated JSON/streaming optimization requests. The
fast-flights dependency is pinned to the upstream parser fix for those response
shapes. External fetches are mocked; these tests consume no quota.

The server saves compressed raw provider responses after parser failures under
`data/cache/provider-responses/`. To record successful responses too, set
`FARESPLIT_RECORD_PROVIDER_RESPONSES=1` in `.env` and restart the server. These
local recordings are gitignored and contain the provider response and search
details without redaction. The live providers omit their request keys from the
recorded search details, but response bodies may contain sensitive data. Handle
recordings accordingly. Replay saved responses without network access with
`uv run python -m backend.app.providers.replay_provider_recordings`. Pass a
directory as an argument to replay recordings from another location.

Use `npm run test:ux:ui` for the interactive test runner. For a fresh CI machine,
install the browser and OS dependencies with `npx playwright install --with-deps chromium`
after `npm ci`.

### Test-Only Simulation

Normal servers never generate simulated flights, even when live providers fail or
reach their query limit. `provider_mode="offline"` requests are rejected unless
the server explicitly has `FARESPLIT_TESTING=1`.

```bash
FARESPLIT_TESTING=1 uv run uvicorn backend.app.main:app --host 127.0.0.1 --port 8001
```

This reveals a **Simulated data (testing)** checkbox. Simulation is exclusive of
live data and bypasses flight-search cache reads/writes. Ticket fare estimates
are not cached. Do not enable this
flag on a deployed server. Tests that need the real simulation engine opt in via
scoped environment fixtures; mocked browser tests do not require the flag.

Cache initialization removes old simulated flight entries. Existing live flights
and lifetime usage counters are retained.

### 4. Pre-Commit Hooks
Pre-commit hooks are configured in `.pre-commit-config.yaml` and installed into `.git/hooks/pre-commit`:
```bash
uv run pre-commit install
uv run pre-commit run --all-files
```
Every commit automatically runs:
1. `ruff check --fix` (Python linting & import sorting)
2. `ruff format` (Python code formatting)
3. `node --check` (Frontend JavaScript syntax validation)
4. `pytest -q` (Unit & API test suite)
5. `npm run test:ux` (Mocked-backend desktop & mobile browser tests)

---

## Codebase Structure

```text
flights/
├── README.md                        # End-user guide & quick start
├── DESIGN.md                        # Problem formulation & solver architecture
├── DEVELOPER.md                     # Developer setup, directory layout & tooling
├── AGENTS.md                        # Coding standards for AI agents
├── pyproject.toml                   # Project metadata, dependencies, ruff & pytest config
├── backend/
│   └── app/
│       ├── main.py                  # FastAPI routes, static UI hosting, API endpoints
│       ├── models/
│       │   └── schemas.py           # Pydantic v2 models for inputs, flights, tickets, results
│       ├── data/
│       │   ├── airlines.json        # Editable airline codes, names, alliances & bag fee estimates
│       │   ├── airlines.py          # Airline loading & validation (defines MAJOR_ALLIANCES)
│       │   ├── airports.json        # Editable airport records, coordinates & nearby alternatives
│       │   └── airports.py          # Airport loading, metro areas, search & distance helpers
│       ├── cache/
│       │   └── sqlite_cache.py      # SQLite cache (leg_search_cache, granular_flights)
│       ├── providers/
│       │   ├── base.py              # Abstract FlightSearchProvider + CachedFlightProvider wrapper
│       │   ├── google_flights.py    # Live Google Flights / SerpApi parser & composite provider
│       │   ├── pricing_engine.py    # Test-only flight simulation & ticket fare estimates
│       │   ├── provider_recordings.py # Save raw provider responses for investigation
│       │   └── replay_provider_recordings.py # Replay recorded responses without network access
│       ├── solver/
│       │   ├── cabin.py             # Per-leg and duration-threshold cabin class resolver
│       │   ├── route_dag.py         # Sampled city orders, stay profiles & date-window schedules
│       │   ├── hub_splitter.py      # Heuristic hub splitting with an assumed transfer buffer
│       │   ├── partitioner.py       # Five heuristic ticket-partition strategies
│       │   ├── pareto.py            # Generalized cost scoring & Pareto dominance frontier
│       │   └── optimizer.py         # End-to-end orchestrator
│       └── static/
│           ├── index.html           # Compact timeline matrix & comparison UI
│           ├── styles.css           # Responsive styling
│           └── app.js               # State management, cookie persistence & interactive date grid
└── tests/
    ├── test_airports_and_cabin.py
    ├── test_cache.py
    ├── test_route_dag.py
    ├── test_partitioner.py
    └── test_api.py
```

---

## Key Implementation Details

- **Airport Directory:** Edit `backend/app/data/airports.json` to add or update airports. Each record contains `code` (unique IATA code), `name`, `city`, `country` (two-letter code), `region` (`NA`, `EU`, `ASIA`, `ME`, `OC`, or `SA`), `lat`, `lon`, `metro_code`, `is_major_hub`, and `nearby_codes` (an array of airport codes). Airports in the same metropolitan area share a `metro_code`; nearby alternatives may belong to different metros. Restart the server after editing the file. Display-specific country names, city distances, and metro groupings remain in `airports.py`.
- **Airline Directory:** Edit `backend/app/data/airlines.json` to add or update airlines. Each record contains `code` (unique two-character IATA code), `alliance` (`Star Alliance`, `Oneworld`, `SkyTeam`, `LCC`, or `Non-Aligned`), and optionally `name` (used to match carriers by name in live responses) and `bag_fee_usd` (estimated fee per checked bag). The loader rejects unknown alliances, duplicate codes, and files that omit any alliance in `MAJOR_ALLIANCES`. Synthetic simulation parameters (regions, hubs, price factors) for test carriers remain in `pricing_engine.py`; each simulated carrier needs a `name` and `bag_fee_usd` in `airlines.json`.
- **SQLite Caching (`backend/app/cache/sqlite_cache.py`):** Stores complete leg search results in `leg_search_cache` and individual flight legs in `granular_flights` inside `flights_cache.db`. Ticket fare estimates are calculated from candidate-leg fares and are not cached as quotes.
- **Flight Searches:** Providers and the cache accept a normalized `LegSearch` with ordered origin/destination airport tuples, date, and cabin. Repeated searches are reused within one optimization run. The **Refresh flight data** checkbox sends `force_refresh=true`, restricting persistent cache reuse to unexpired searches less than one hour old; older searches are fetched and eligible results are saved. Persistent search entries also include the provider mode and effective transport layover limit. Pre-existing entries without that scope are retained but are not reused.
- **Search Outcomes:** Providers return a `SearchResult` with options, a `complete`, `partial`, or `failed` status, and explicit issues. Only complete, nonempty live searches are persisted. Fast-Flights and Auto modes search every selected airport pair unless the live-query budget is exhausted. A successful fallback completes the search; recovered provider failures are logged but omitted from user warnings. Programming errors still propagate. Earlier search cache versions are retained but ignored because they did not prove completeness.
- **Client-Side Persistence (`backend/app/static/app.js`):** Automatically saves user state to the `faresplit_trip_state_v1` browser cookie and `localStorage` on every change.
