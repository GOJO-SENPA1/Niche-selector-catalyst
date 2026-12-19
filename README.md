# Catalyst 2026: Niche selector

Participant-facing form: a team submits its **team name**, **2–4 members**, and **one niche** from the Catalyst 2026 niche guide. Organisers see every submission in a password-protected **admin dashboard** with search, track/niche filters, CSV export and delete (to free a team name for a resubmission).

Zero npm dependencies. Needs only **Node.js 22.13+ or 24 LTS** (uses built-in `node:sqlite`, unflagged since 22.13, plus `node:crypto`, `node:http`). Storage is a local SQLite file at `data/niches.db`, so the deployment needs a **persistent filesystem or volume**.

## Run

```bash
cd Niche-selector
ADMIN_PASSWORD='use-a-long-random-password' npm start
```

- Participant form: `http://127.0.0.1:3000/`
- Admin dashboard: `http://127.0.0.1:3000/admin`

If you do not pass `ADMIN_PASSWORD`, the server generates a random password on first boot, stores only its scrypt hash, and prints the password once in the terminal. That hash persists across restarts. To reset it, start with `ADMIN_PASSWORD=...` (must be at least 10 characters).

### Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3000` | Port to listen on |
| `HOST` | `127.0.0.1` | Set `0.0.0.0` to accept teams on the venue LAN |
| `ADMIN_PASSWORD` | generated once | Admin dashboard password (min 10 chars). Stored as scrypt hash only |
| `DB_PATH` | `data/niches.db` | SQLite file location |
| `SECURE_COOKIES` | off | Set `1` when served over HTTPS (adds `Secure` cookie flag + HSTS) |
| `TRUST_PROXY` | off | Set `1` only behind a trusted reverse proxy (uses `X-Forwarded-For` / `X-Forwarded-Proto`) |
| `PUBLIC_ORIGIN` | off | Exact public origin, e.g. `https://niches.example.com` (no trailing slash/path). Pins the Origin allowlist when a platform proxy rewrites `Host` |

### Deploying to Netlify

**Live deployment:** https://niche-selector-catalyst.netlify.app (site `niche-selector-catalyst`, built from `GOJO-SENPA1/Niche-selector-catalyst` branch `main` via Netlify Functions v2 + Blobs).

Netlify cannot run the long-lived Node/SQLite server. This repo includes a Netlify Functions v2 port:

- `public/` is served statically by Netlify (with CSP and security headers from `netlify.toml`).
- `netlify/functions/api.mjs` handles every `/api/*` route and stores teams, members, admin sessions and the admin password hash in **Netlify Blobs** (store `catalyst-niches`, strong consistency).
- `netlify.toml` publishes `public/`, bundles the function, rewrites `/admin` to `/admin.html`, and sets the security headers.
- Set the site environment variable `ADMIN_PASSWORD` (10+ chars) in Netlify. `SECURE_COOKIES` and `PUBLIC_ORIGIN` are optional; the function detects HTTPS and the request host automatically.

Netlify builds from the connected Git branch with no build command. Node 22 is selected via `NODE_VERSION = "22"` in `netlify.toml`.

Note: rate limits are per warm function instance, and Netlify Blobs replaces SQLite transactions. Team-name uniqueness uses a create-only (`onlyIfNew`) lock blob, so concurrent duplicate submissions are still rejected with 409.

### Deploying (self-hosted SQLite server)

- Mount a persistent volume and set `DB_PATH` inside it (e.g. `DB_PATH=/data/niches.db`), and set `HOST=0.0.0.0` so the platform proxy can reach the server.
- Behind HTTPS (Railway, Fly, Render, Cloudflare Tunnel, VPS + Caddy): set `SECURE_COOKIES=1`, `TRUST_PROXY=1`, and `PUBLIC_ORIGIN=https://<your-public-domain>`.
- Run exactly one instance (SQLite single writer).

### LAN at the venue

```bash
HOST=0.0.0.0 ADMIN_PASSWORD='...' npm start
```

For a public deployment, put it behind an HTTPS reverse proxy (Caddy/nginx) and run with `SECURE_COOKIES=1 TRUST_PROXY=1 HOST=127.0.0.1`.

## What's stored

- `teams`: team name, normalised team name (UNIQUE), track, niche code, UTC timestamp
- `members`: member names in order (2–4 per team)
- `sessions`: SHA-256 hash of admin session token, CSRF token, expiry
- `meta`: admin password scrypt hash

No passwords, IPs or emails are stored for participants. Submitted data is visible to whoever can access the admin dashboard and the CSV export; back up `data/niches.db` and keep the admin password private.

## Security measures

- **No third-party packages**: nothing from npm, no supply-chain surface.
- **SQL injection**: every query uses prepared statements with bound parameters.
- **XSS**: strict CSP (`default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self'; frame-ancestors 'none'`), no inline scripts or styles, and the frontend never uses `innerHTML`. All user/DB values go through `textContent`.
- **Auth**: admin password hashed with scrypt + random salt, verified with `timingSafeEqual`; random 256-bit session tokens stored only as SHA-256 hashes; 8-hour expiry; login rate-limited to 5 attempts per 15 minutes per IP.
- **Session cookie**: `HttpOnly; SameSite=Strict; Path=/`, plus `Secure` when `SECURE_COOKIES=1`.
- **CSRF**: SameSite=Strict cookie, `Origin` / `Sec-Fetch-Site` checks on every state-changing request, and a per-session `X-CSRF-Token` header required for delete and logout.
- **Input validation (server-side)**: whitelist of 13 niches, strict track/niche rules (AI Marketing requires a track), 2–4 unique members, 2–60 character names, rejects control/bidi/invisible characters, 16 KB body limit, JSON content-type required.
- **Uniqueness / duplicates**: normalised (NFKC, lowercase, collapsed whitespace) unique team name → duplicate submissions get 409; no double-submit race due to DB UNIQUE constraint inside a transaction.
- **Rate limiting**: 200 submissions / 10 min per IP (generous because venue WiFi NATs many teams onto one IP), 5 failed admin logins / 15 min per IP.
- **Admin mutations**: delete requires a valid session AND CSRF token; deleting frees the team name so the team can resubmit.
- **CSV export**: properly quoted, and leading `= + - @` neutralised against spreadsheet formula injection.
- **No path traversal**: static files served from a fixed in-code whitelist; unknown paths 404.
- **Headers**: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Permissions-Policy` locked down, COOP/CORP same-origin, `Cache-Control: no-store` on API responses.
- **Resource limits**: request timeout 15s, headers timeout 10s, max 50 headers, 16 KB body cap.

### Known operational notes

- The app is HTTP by default for localhost/LAN. Admin login over plain HTTP on an untrusted network can be sniffed. Use HTTPS for anything public. `Secure` cookies require HTTPS (`SECURE_COOKIES=1`).
- Rate limits are in-memory per process, so they reset on restart. Run one process only (SQLite handles a single writer; WAL mode is enabled).
- `data/niches.db` should be backed up during the event and removed before sharing the folder.
# Niche-selector-catalyst
