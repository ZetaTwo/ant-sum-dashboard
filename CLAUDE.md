# ant-sum-dashboard

Only the frontend follows the fullstack-webapp skill; the backend is a
single-binary axum app with in-memory state and no database, auth or REST
API.

## Releases

Changes land on `main` in their own commits first. A release is then:

1. Bump `version` in `backend/Cargo.toml` and `frontend/package.json`
   (keep them equal), then `cargo update -p ant-sum-dashboard --offline`
   in `backend/` to sync `Cargo.lock`.
2. Commit just those three files as `Release X.Y.Z`.
3. Tag it with a lightweight tag `vX.Y.Z` and `git push origin main vX.Y.Z`.

The tag push triggers `.github/workflows/release.yml`, which builds the
Linux and Windows binaries and publishes a GitHub release with generated
notes. Semver: new features bump the minor version, fixes the patch.

## Deviations from fullstack-webapp

- 2026-10-20 — No `vue-router` — a single view, nothing to route — Frontend
- 2026-10-20 — `api/ws.ts` (WebSocket with stall detection and reconnect) instead of the REST `api/client.ts` — the backend pushes state over `/ws`; there is no REST API or session to refresh — Frontend
- 2026-10-20 — No Playwright browser tests yet — the skill's setup is built around Postgres and auth, neither of which exists here; unit/component tests only for now — Frontend testing
- 2026-10-20 — Theme `dashboard` is dark only, without a light `prefers-color-scheme` variant — it runs on a dedicated screen in the training room — Frontend (Theming)
- 2026-10-20 — TypeScript pinned to `~6.0` — vue-tsc 3.3.14 (latest, checked 2026-11-10) fails to start with TypeScript 7: it loads `typescript/lib/tsc`, which TypeScript 7 no longer exports. The `create-vite` vue-ts template pins `~6.0.3` too — Frontend (Stack) (rejected for skill 2026-10-20: transitional, revisit with the next upgrade)
