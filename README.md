# CartMate

CartMate helps adults find company for short outings in Katowice and the surrounding GZM area. Participants agree on an activity and a meeting point. The app does not certify venues, process payments or dispatch emergency responders.

The project is preparing for a closed pilot. Hosted CI has passed. Private HTTPS, an Android build connected to the staging backend, and the human and device checks are still required before inviting participants. The existing debug APK targets an older backend. See the [release checklist](LAUNCH_READINESS.md) and [pilot specification](context/feature-specs/001-zero-cost-private-web-pilot.md).

## Codebase

- `frontend/`: React 19, TypeScript, Vite 8 and Tailwind client.
- `backend/`: FastAPI, SQLite WAL persistence, WebSockets, SMS OTP and safety policy.
- `qa/`: isolated Playwright browser journeys.
- `ops/`: backup, restore and invite tools.
- `staging/` and `render.yaml`: parked paid Render/SMS rehearsal path; not the current no-cost pilot plan.
- `context/` and `AGENTS.md`: architecture, development conventions and feature specifications.

## Local development only

Use a disposable SQLite database, not `backend/cartmate.db`. From `backend/`, install `requirements.txt` in a virtual environment and run `python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000` with `CARTMATE_ENV=development`, `OTP_PROVIDER=console`, and `CARTMATE_DATABASE_PATH` pointing to your disposable file. From `frontend/`, run `npm ci` then `npm run dev`; the Vite client runs on `http://localhost:5280` and proxies `/api` and `/ws` to localhost:8000. Development demo accounts and codes must never be exposed on a shared host.

Before backend checks, install frontend dependencies (`npm ci` from `frontend/`): RT-17 requires Node and the local TypeScript package. Use the isolated database/environment settings in the [current retest](qa/CODEX_MVP_COMPLETION_RETEST_2.md), then run `python -m pytest -q` from `backend/`, `npm run build` and `npm run lint` from `frontend/`. Follow [QA instructions](qa/README.md) for browser tests. Legacy audit tests need credential-free shadow mode; the private pilot keeps Jev disabled. The release board records observed evidence and remaining gates.

Do not commit `.env` files, SQLite databases, OTPs, gateway keys, document data, Android signing keys or private backups. The root `.gitignore` excludes common local artifacts, but review every first commit and hosted secret separately.
