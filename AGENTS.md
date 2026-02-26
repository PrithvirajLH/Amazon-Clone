# AGENTS.md

## Cursor Cloud specific instructions

This is an **Amazon Clone** — a React (CRA) e-commerce frontend with a Firebase Cloud Functions (Express/Stripe) backend.

### Project structure

- `/workspace` — React frontend (CRA). Scripts in `package.json`: `start`, `build`, `test`.
- `/workspace/functions` — Firebase Cloud Functions backend (Express + Stripe). Scripts in `functions/package.json`: `lint`, `serve`.

### Dependency installation

- **Frontend**: `npm install --legacy-peer-deps` (required due to `react-currency-format` peer dep conflict with React 18).
- **Functions**: `npm install` in `functions/`.

### Running services

- **Frontend dev server**: `npm start` from repo root (port 3000).
- **Functions lint**: `cd functions && npm run lint`.
- **Frontend lint**: `npx eslint src/` from repo root.
- **Tests**: `CI=true npm test` — no test files currently exist; exits with code 1 unless `--passWithNoTests` is used.
- **Build**: `npm run build` from repo root.

### Gotchas

- The frontend's `src/axios.js` points to a deployed Cloud Functions URL, not localhost. For fully local end-to-end payment testing, you'd need to update this to point to the Firebase emulator and run `firebase emulators:start --only functions`.
- Firebase config and Stripe test keys are hardcoded in source files — no `.env` files are needed.
- All data persistence (auth, orders) uses Firebase cloud services (Auth + Firestore); no local database is required.
- `functions/package.json` specifies `"engines": { "node": "18" }` but works fine on Node 22 for local development.
