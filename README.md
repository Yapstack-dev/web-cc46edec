# web

A single-page expense tracker. A form submits an amount and category via POST /expenses, and a list shows per-category totals from GET /expenses/totals, refreshed after each submission.

## Usage

    API_URL=http://localhost:4000 npm start

Open http://localhost:3000. The server proxies every request under `/api/` to `API_URL` (prefix stripped). `GET /health` returns `{"ok":true}`.

Environment: `API_URL` (required), `PORT` (default 3000).
