# web

A single-page expense tracker. A form submits an amount and category via POST /expenses. The page shows a list of expenses (amount and category) from GET /expenses and per-category totals from GET /expenses/totals. Both are refreshed after each submission.

## Usage

    API_URL=http://localhost:4000 npm start

Open http://localhost:3000. The server proxies every request under `/api/` to `API_URL` (prefix stripped). `GET /health` returns `{"ok":true}`.

Environment: `API_URL` (required), `PORT` (default 3000).
