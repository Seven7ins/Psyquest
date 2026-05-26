# AGENTS.md

## Cursor Cloud specific instructions

### Overview

PsyQuest is a vanilla PHP + MySQL + HTML/JS PWA for psychological group therapy sessions.
There is no package manager, no build step, and no framework — all files are served directly.

### Running the dev environment

1. **Start MySQL:**
   ```
   sudo mysqld --user=mysql &
   ```
   Wait ~3 seconds for startup. The database `psyquest` must exist (created during setup); tables are auto-created by `api/index.php` on first request.

2. **Start PHP dev server:**
   ```
   php -S 0.0.0.0:8080 -t /workspace
   ```
   The app is then available at `http://localhost:8080/`.

3. **Verify backend health:**
   ```
   curl http://localhost:8080/api/index.php?action=health
   ```
   Should return `{"ok":true,"data":{"status":"ok","driver":"wamp-mysql",...}}`.

### Key caveats

- The PHP built-in server is single-threaded; concurrent requests block. This is fine for dev/testing.
- Database credentials are in `api/config.php` (root, no password, localhost:3306, database `psyquest`).
- The frontend has three backend modes configured in `backend-config.js`: `wamp` (default, PHP+MySQL), `firebase` (legacy cloud), `demo` (in-memory, no server). For development, use `wamp`.
- No linter or test suite is included in the repo. Validation is done via the API health endpoint and manual testing.
- The service worker (`service-worker.js`) caches aggressively. During development, disable it or force-reload to see changes.

### Testing the API

All API actions use `?action=<name>` query parameter. Key actions:
- `health` — GET, returns server status
- `session_create` — POST JSON `{sessionId, payload}`
- `session_get` — GET `?sessionId=X`
- `bundle_get` — GET `?sessionId=X` (session + players + chat + notes)
- `player_upsert` — POST JSON `{sessionId, uid, playerPatch}`
- `chat_add` — POST JSON `{sessionId, message}`
- `contribution_apply` — POST JSON `{sessionId, uid, avatarName, contribution}`
