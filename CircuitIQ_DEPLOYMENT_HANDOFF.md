# CircuitIQ Cross-Account Deployment Handoff

## Current published status

The CircuitIQ checkpoint was published successfully at:

**https://circuitiq-xqviypbs.manus.space**

The current publication visibility is **owner-only**. When an account that is not the WebDev project owner or an accepted project collaborator selects its verified Manus account, the platform returns:

```text
permission_denied: insufficient permissions to access this website
```

This happens before the CircuitIQ application login page or `/api/v1/auth/callback` is reached. It is a Manus project visibility/access setting, not a bad CircuitIQ password or a failed application OAuth exchange.

To use the existing publication with another account, either:

1. add that account as an accepted collaborator/member with access to the original WebDev project; or
2. change the published site's visibility to `public` if it is acceptable for anyone to open the site. Keep CircuitIQ's application-level OAuth enabled so private learner data remains authenticated and owner-scoped.

For a separate account, the safest route is to import the source ZIP into a new WebDev project and configure that project's own managed OAuth/database values.

## Included source

`CircuitIQ-updated-source.zip` is the existing project source, not a rebuilt starter. It includes the React/Vite frontend, FastAPI backend, SQLAlchemy models, Alembic migration, curriculum, authored question banks, audit/validation scripts, Dockerfile, ESP32 firmware, hardware UI, ELIX integration, deployment documentation, and the focused Vite Preview host correction.

The ZIP intentionally excludes `.git`, `node_modules`, `.venv`, generated frontend `dist`, Python caches, and all secret values. Dependencies are restored using the lockfiles and requirements file.

## Import into another Manus account

1. Create or open a WebDev project under the destination Manus account and import/extract the source ZIP. Do not replace it with a starter project.
2. Enable the managed **Server** and **Database** capabilities.
3. Use the project directory as the repository root. The existing development command is:

   ```bash
   pnpm dev
   ```

   It serves Vite on port `3000` and starts FastAPI on port `8000`; Vite proxies `/api` requests to FastAPI.

4. Configure the destination project's managed runtime values through the protected configuration surface. Do not paste them into source files, the frontend, a committed `.env`, or a public chat.
5. Use the existing deployment declaration: `Dockerfile`, unauthenticated health path `/health`, and container listener from `PORT` with a default of `3000`.
6. Publish only after the destination project has its own checkpoint and its own runtime configuration.

## Required managed runtime names

The application expects these names in the destination managed environment:

- `MANUS_PROJECT_ID`
- `MANUS_OAUTH_PORTAL_URL`
- `MANUS_OAUTH_API_URL`
- `MANUS_JWT_SECRET`
- `DATABASE_URL`
- `MANUS_API_URL`
- `MANUS_API_KEY`

`MANUS_API_URL` and `MANUS_API_KEY` are needed for live Manus/ELIX AI behavior. If no ELIX provider is configured, the application must remain clearly labelled as using its fallback behavior. Do not copy the original project's JWT secret, database URL, API key, or OAuth values into the new account. Use the destination project's managed values.

For local-only development, copy `.env.example` to `.env` and use SQLite. `CIRCUITIQ_DEV_AUTH=1` is strictly loopback-only and must never be enabled on a shared Preview or published site.

## Restore and validate

From the repository root:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
pnpm install
pnpm audit:curriculum
pnpm validate:curriculum
pnpm test:backend
pnpm typecheck
pnpm build
```

For a configured database:

```bash
PYTHONPATH=backend .venv/bin/alembic -c backend/alembic.ini upgrade head
PYTHONPATH=backend .venv/bin/alembic -c backend/alembic.ini current
```

The application startup also runs the committed migration chain before readiness. Never run destructive DDL against shared data without an approved backup/recovery plan.

## Authentication acceptance test

On the destination Preview or published HTTPS site:

1. Open `/login`.
2. Select **Continue with secure sign in**.
3. Complete the destination project's real Manus OAuth authorization.
4. Confirm `/api/v1/auth/me` returns an authenticated user.
5. Refresh and open another private route to verify session persistence.
6. Create a private circuit configuration/result and ELIX conversation.
7. Log out and confirm private API calls reject access.
8. Test a second account and verify that the first account's subjects, resources, progress, circuit history, uploads, and conversations are not visible.

The original project has not claimed these authenticated production checks as complete because the owner-only platform gate prevented the provider callback from reaching the application.

## Physical ESP32 acceptance test

Physical validation still requires an ESP32 DevKit V1, data-capable USB cable, ArduinoJson 7, firmware flashing, safe wiring, and desktop Chrome/Edge Web Serial access. Flash:

```text
hardware/esp32/circuitiq_serial_bridge.ino
```

Then run the guided GPIO input, GPIO output, ADC, mismatch, timeout, disconnect, and JSON history tests in Circuit Lab. The UI intentionally does not simulate an attached board.

## Evidence from the delivered checkpoint

- 66 backend tests passed.
- Curriculum audit passed for 19 topics and 1,140 questions with all requested quality detectors at zero.
- Curriculum validation passed.
- Python compilation passed.
- TypeScript typecheck passed.
- Frontend production build passed.
- All declared Preview route shells returned HTTP 200.
- The managed production container health check returned HTTP 200 after publication.
- Real physical ESP32 behavior, live ELIX provider responses, and completed authenticated callback remain external validation steps.
