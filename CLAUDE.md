# JobBoardApplication

Proprietary, view only ("all rights reserved"). See LICENSE.

## Stack

- `client/`: Vue 3 + Vite + Vue Router + axios
- `server/`: Node.js (ESM) + Express 4 + Sequelize 6 + sqlite3 (`server/posts.db`, gitignored, recreated on start)

## Commands

Each folder is its own npm project; run commands inside it.

| Task | client/ | server/ |
| --- | --- | --- |
| Install | `npm ci` | `npm ci` |
| Dev | `npm run dev` | `npm run dev` (http://localhost:3000) |
| Build | `npm run build` | none |
| Test / typecheck / lint | none | none (`npm test` is a placeholder that fails) |

No CI and no deploy setup yet.

## Layout (server)

`app.js` (Express entry), `database.js` (Sequelize setup), `models/`, `repository/`, `routes/`, `DTOs/`, `Helpers/`.
API: `GET /posts`, `GET /posts/:id`, `POST /posts`.

## Gotchas

- `server/package.json` pins `tar` to v8 through `overrides` to fix CVE-2026-140245 (Dependabot). tar 8 is a new API: sqlite3's and node-gyp's
  build-from-source paths still call the v7 API, so they would fail. Normal installs use sqlite3's prebuilt binary and do not hit them.
  Remove the override once sqlite3/node-gyp depend on tar 8.
- npm 11's `allowScripts` blocks sqlite3's install script, so `npm ci` leaves it without a binary. Fetch it with
  `node_modules/.bin/prebuild-install -r napi` run inside `node_modules/sqlite3`, or approve it with `npm install-scripts approve sqlite3`.
