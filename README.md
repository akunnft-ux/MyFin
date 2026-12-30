# MyFin — Finance Tracker (Pure HTML+JS+CSS · Turso · GitHub Pages)

Single-user, no login. Ideal for personal use.

## 1. Structure
```
MyFin/
├── index.html
├── css/styles.css
├── js/turso.js   (libSQL HTTP /v2/pipeline client library)
├── js/app.js     (CRUD + daily/weekly/monthly reports + date click)
├── sql/schema.sql
├── docs/PRD.md
├── docs/architecture.md
└── .github/workflows/deploy.yml
```

## 2. Turso Setup (5 minutes)
1. Install the CLI: `curl -sSf https://get.tur.so/install.sh | bash`
2. `turso auth login` (or sign up at dashboard.turso.com)
3. `turso db create myfin`
4. `turso db show myfin --url` → get `https://xxx.turso.io`
5. `turso db tokens create myfin` → get a token
6. Apply the schema: `turso db shell myfin < sql/schema.sql`
   or paste `sql/schema.sql` in Dashboard > SQL Editor.
7. Run locally: `python3 -m http.server 8000` inside the `MyFin/` folder, then open `http://localhost:8000`
   (open over http, not `file://`, so `fetch('sql/schema.sql')` works for the Init button).
8. In the web app > Turso Settings: paste the URL + token → Save & Test Connection.
   The token is stored only in the browser's localStorage and is never committed to git/Pages.

## 3. Deploy to GitHub Pages
1. `git init` in this folder (or copy it to a new repo), commit, and push to the `main` branch on GitHub.
2. Repo > Settings > Pages > Source: **GitHub Actions**.
3. Push → the `Deploy to GitHub Pages` workflow runs automatically.
4. Open the Pages URL and enter your Turso URL + token in Settings (per device/browser).

> Manual alternative without Actions: Settings > Pages > Deploy from branch > `main` / root.

## 4. Features
- Add income/expenses (amount, date, category, note).
- Edit (Edit button per row → form populated → Update / Cancel Edit) and delete (with confirmation).
- Summary: net for today, net for the period (daily/weekly Monday–Sunday/monthly), total balance.
- Period table + type filter + search; click a row → date breakdown.
- Automatic local mode when Turso is not configured (data stored in localStorage).

## 5. Security (important)
- No login + static Pages = the Turso token lives in the user's browser. This is fine for
  **single-user personal use**; do **not** use it for multi-user or shared sensitive data.
- Never hardcode the token in `js/*.js` or HTML. Never commit a token.
- For future multi-user support: add a proxy (Cloudflare Worker) + authentication and keep the Turso token server-side.

## 6. Limitations
- `fetch('sql/schema.sql')` requires http(s) and does not work on `file://`. You can also initialize the schema via the CLI (step 6).
- Default query limit of the last 2000 rows — sufficient for personal finance.
