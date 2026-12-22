# Project memory: rae-attendance-system-v2

| Field | Value |
|-------|-------|
| project_id | rae-attendance-system-v2 |
| status | active (security hardening PR open) |
| as_of | 2026-12-22 |
| repo | https://github.com/numtip/RAE-Attendance-System-V2 |
| local | `G:\ProjectAI\rae-attendance-system-v2` |

## Facts

- Node.js monorepo: `backend/` (Express `/api/v1/`), `frontend/` (Vue 3 + Vite + TS), `agent/` (Agent Core adapter), `database/`, `deploy/`, `docs/`.
- Local `main` was fast-forwarded to `origin/main` `ff4c81f` (PR #163, 2026-12-21; 131 commits ahead of the old local `5f292f3`). Repo is now 583 tracked files, 95 backend test files.
- Audit 2026-12-22 found and fixed: missing security headers (`helmet`), no per-IP login rate limit, missing `trust proxy`, dependency advisories (`mysql2`, `body-parser`, `vite`, `vue-tsc`), untracked personnel CSV not ignored.
- PR #164 (`fix/security-headers-login-rate-limit`, commit `069313c`) adds: helmet + nginx headers, per-IP `POST /auth/login` limiter (`LOGIN_RATE_LIMIT_MAX` / `LOGIN_RATE_LIMIT_WINDOW_MS`, in-memory per process), optional `TRUST_PROXY`, dependency bumps, tests.
- Verification on `ff4c81f` + audit: backend 735 pass / 31 skip (766 tests); frontend build ok + 32 tests pass; agent 12 pass; root script suites 44 + 30 pass; `contract:smoke` ok (32 paths); `secret-scan` pass (583 files); `npm audit` 0 / 0 / 0.

## Open

- PR #164 awaiting CI, review, and merge.
- Login rate limiter is in-memory single-process; multi-instance needs a shared store.
- Local-only untracked docs (`.ai/`, `docs/unified/*`, audit docs, PDFs, `PROMPT_CLAUDE_CODE_MJU_SSO.md`) were not included in the PR.
- Audit findings not fixed yet: refresh token stored in localStorage, login timing enumeration, 6-character password minimum, 500 errors not logged, `CORS_ORIGIN` unused.

## Links

- PR #164: https://github.com/numtip/RAE-Attendance-System-V2/pull/164
- Session: [2026-12-22 RAE Attendance V2 audit](../sessions/2026/2026-12-22-rae-attendance-v2-security-audit.md)
