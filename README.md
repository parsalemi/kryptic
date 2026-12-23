# Kryptic

Kryptic is an end-to-end encrypted chat application made of two Git
sub-projects kept in this repository:

- [`kryptic-frontend/`](kryptic-frontend/README.md) - Angular 22 single-page app
  that encrypts messages and files in the browser.
- [`kryptic-backend/`](kryptic-backend/README.md) - Express 5, Socket.IO and
  PostgreSQL service that stores only ciphertext and public keys.

A root [`docker-compose.yml`](docker-compose.yml) starts PostgreSQL, the
backend and the frontend together, and [`.env.example`](.env.example) documents
the configuration used by Compose.

## What the app does

Kryptic lets users register with only a username and password, enable
Google Authenticator (TOTP) two-factor authentication, and exchange real-time
encrypted messages and attachments. The browser generates each user's RSA key
pair at registration; the public key is sent to the backend and the private key
never leaves the browser (it is stored in IndexedDB). Message content and file
bytes are encrypted client-side with AES-256-GCM using per-message/per-file
session keys, and the session keys are wrapped with the recipient's RSA public
key (plus a sender copy so users can read their own history). The backend
cannot read message content or attachments.

Other features include:

- Encrypted media attachments (images, video, audio and files, up to 50 MB and
  up to 10 attachments per send) with access restricted to conversation
  participants.
- Message retention: read messages are permanently deleted 30 minutes after
  being read, unread messages 7 days after being sent, along with their
  attachment files.
- Resend requests so a recipient who no longer has the original private key can
  ask the sender to re-encrypt a message for their current public key.
- Admin roles with a single bootstrap `super_admin` configured through
  environment variables.
- A client-side crypto toolbox at `/crypto` for encrypting and decrypting
  messages and files.
- Themes, animated backgrounds, and English/Farsi (LTR/RTL) localization.

## Repository layout

```text
kryptic/
├── docker-compose.yml     # PostgreSQL + backend + frontend (nginx)
├── .env.example           # Compose environment template
├── kryptic-backend/       # Git submodule: Express + Socket.IO + PostgreSQL
└── kryptic-frontend/      # Git submodule: Angular app
```

## Prerequisites

- **Docker path:** Docker Desktop or Docker Engine with Docker Compose v2.
- **Local development path:** Node.js 22+ and npm, plus PostgreSQL 16 running
  locally.
- **Git:** clone with submodules (or initialize them after cloning).

## Quick start with Docker Compose

1. Make sure the submodules are checked out:

   ```sh
   git clone --recurse-submodules <repository-url> kryptic
   cd kryptic
   # If you already cloned without submodules:
   git submodule update --init --recursive
   ```

2. Create the Compose environment file from the template:

   ```sh
   cp .env.example .env
   # Windows PowerShell: Copy-Item .env.example .env
   ```

   Edit `.env` before the first start. At minimum set strong values for:

   - `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`
   - `JWT_SECRET`, `JWT_REFRESH_SECRET` (long random values, 32+ chars)
   - `CORS_ORIGIN` (for example `http://127.0.0.1:8080` locally, or
     `https://kryptic.example.com` behind an HTTPS reverse proxy)
   - `ADMIN_USERNAME` (3-50 chars) and `ADMIN_PASSWORD` (8+ chars) - the
     bootstrap `super_admin` account created on backend start
   - Optionally token lifetimes, database pool sizes, and the optional
     `JWT_2FA_SECRET` / `JWT_RESET_SECRET` / `RECOVERY_CODE_PEPPER`.
   - `DB_HOST=postgres` and `DB_PORT=5432` for the backend inside Compose;
     `DB_USER` / `DB_PASSWORD` / `DB_NAME` default to the `POSTGRES_*` values
     above when omitted.
   - Optionally `FRONTEND_PORT` (default `8080`) for the loopback port the
     frontend is published on.

   Compose loads `.env` with `env_file`; it does not define environment
   variables inline. `NODE_ENV=production` and `PORT=3000` are fixed in the
   backend Dockerfile. The frontend container serves HTTP on port 80 and is
   published only on server loopback (`127.0.0.1:8080` by default) for a
   reverse proxy; see [Serving over HTTPS with a reverse proxy](#serving-over-https-with-a-reverse-proxy).

   Never commit the real `.env`.

3. Build and start the stack from the `kryptic/` folder:

   ```sh
   docker compose up -d --build
   ```

   Compose builds both app images, starts PostgreSQL first and waits for its
   health check, then starts the backend (which applies database migrations and
   creates/updates the bootstrap super admin), then starts the frontend nginx
   container. Only the frontend port is published, bound to `127.0.0.1`; its
   nginx proxies `/api`, `/uploads`, `/socket.io` and `/health` to the backend
   on the internal network.

4. Open `http://127.0.0.1:8080` locally (or `https://your-domain` through your
   reverse proxy). Sign in with the `ADMIN_USERNAME` / `ADMIN_PASSWORD` from
   `.env` to access the initial super-admin account.

5. Useful lifecycle commands, run from `kryptic/`:

   ```sh
   docker compose ps          # container status
   docker compose logs -f     # follow logs
   docker compose down        # stop the stack, keep database and uploads
   docker compose down -v     # stop and delete database/uploads volumes
   ```

### Updating the Docker stack

After pulling new code or editing `.env`, re-run from `kryptic/`:

```sh
docker compose up -d --build
```

- `docker compose up -d` recreates containers so updated `.env` values take
  effect. `docker compose restart` does not reload `.env`.
- A changed `ADMIN_PASSWORD` updates the bootstrap admin's password on the next
  backend start and invalidates its old sessions.
- `POSTGRES_PASSWORD` is only applied when the database volume is first created.
  To change it on an existing volume, wipe the data with
  `docker compose down -v` or update the role password inside PostgreSQL first.

### Serving over HTTPS with a reverse proxy

The Compose stack serves HTTP only. On a shared server, keep HTTPS on the
server's existing reverse proxy (nginx, Caddy, Traefik, etc.) and forward a
dedicated subdomain to the Kryptic frontend:

```text
Browser --HTTPS :443--> host reverse proxy --HTTP--> 127.0.0.1:8080 -> frontend container :80
```

The frontend container's nginx already proxies `/api`, `/uploads`,
`/socket.io` and `/health` to the backend, so the host reverse proxy only needs
to forward all paths to `http://127.0.0.1:8080`.

1. Point a DNS record such as `kryptic.example.com` at the server.
2. Set `CORS_ORIGIN=https://kryptic.example.com` in `.env` and recreate the
   stack with `docker compose up -d`. If host port `8080` is already used, set
   another `FRONTEND_PORT` in `.env`.
3. Add a reverse-proxy server block. Example for host nginx:

   ```nginx
   server {
       listen 80;
       listen [::]:80;
       server_name kryptic.example.com;

       location /.well-known/acme-challenge/ {
           root /var/www/certbot;
       }

       location / {
           return 301 https://$host$request_uri;
       }
   }

   server {
       listen 443 ssl http2;
       listen [::]:443 ssl http2;
       server_name kryptic.example.com;

       ssl_certificate /etc/letsencrypt/live/kryptic.example.com/fullchain.pem;
       ssl_certificate_key /etc/letsencrypt/live/kryptic.example.com/privkey.pem;

       # Kryptic allows uploads up to 50 MB; its container nginx uses 55m.
       client_max_body_size 60m;

       location / {
           proxy_pass http://127.0.0.1:8080;
           proxy_http_version 1.1;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;

           # Socket.IO / WebSocket support.
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection "upgrade";
           proxy_read_timeout 300s;
           proxy_send_timeout 300s;

           # Avoid buffering large encrypted uploads.
           proxy_buffering off;
           proxy_request_buffering off;
       }
   }
   ```

4. Obtain/reload the TLS certificate (for example with Certbot) and reload the
   reverse proxy.

Use a subdomain rather than a path prefix: the Angular app and its nginx config
expect to be served from `/`. If the reverse proxy runs in another Docker
container, attach the Kryptic frontend to that proxy's network and remove the
published port instead of using `127.0.0.1`.

## Local development without Docker

Use this path when running the Angular dev server and backend directly on the
host. The backend needs a PostgreSQL server reachable from the host
(`localhost:5432` by default); the Compose `postgres` service is internal-only,
so use a local PostgreSQL instance or run the full stack with Compose.

1. Start PostgreSQL locally and create the database (for example `kryptic`),
   making sure you know the username and password to use.

2. Set up and start the backend:

   ```sh
   cd kryptic-backend
   npm install
   # Create .env.dev in this folder (see kryptic-backend/README.md)
   npm run migrate
   npm run dev
   ```

   The API listens on `http://localhost:3000`. `GET /` returns a small JSON
   health response.

3. In a second terminal, install and start the frontend:

   ```sh
   cd kryptic-frontend
   npm install
   npm start
   ```

   The Angular dev server listens on `http://localhost:4200` and proxies
   `/api` and `/socket.io` to `http://localhost:3000`.

4. Open `http://localhost:4200`.

### Production builds without Docker

Each sub-project can also be built and run locally; see the component READMEs
for the exact `.env.production` and build/start steps:

- Backend: `npm run prod` (runs `npm run build`, then `npm start`; requires
  PostgreSQL and `.env.production`).
- Frontend: `npm run build` produces the static bundle in
  `dist/chat-frontend/browser`; the included Dockerfile serves it with nginx and
  proxies API/socket requests to the backend.

## Configuration overview

- **Docker Compose:** loads `kryptic/.env` through `env_file`. All postgres
  and backend variables (database credentials, JWT secrets, bootstrap admin
  login and optional overrides) come from that file; see `.env.example`. The
  frontend is published only on server loopback (`127.0.0.1:${FRONTEND_PORT:-8080}`)
  for a reverse proxy; `FRONTEND_PORT` defaults to `8080`.
- **Local backend:** `.env.dev` is preferred for `npm run dev` /
  `npm run migrate` (legacy `.env.development` is still accepted as a fallback),
  and `.env.production` is used for the compiled `npm start` / `npm run prod`.
  Existing environment variables are never overridden by dotenv. All these
  files live in `kryptic-backend/` and are git-ignored.
- **Frontend:** API and Socket.IO paths are relative (`/api`, `/socket.io`),
  configured in `kryptic-frontend/src/app/core/config/app-config.ts`; the dev
  proxy and production nginx config handle forwarding.

Do not commit `.env` files or real credentials. Use `.env.example` and the
component READMEs as the reference.

## Component documentation

- [kryptic-backend/README.md](kryptic-backend/README.md) - backend setup, all
  run methods (Docker, local dev, compiled production), environment variables,
  scripts, API/socket overview and retention/admin notes.
- [kryptic-frontend/README.md](kryptic-frontend/README.md) - frontend setup,
  local dev (`npm start`), Docker usage, production build, tests, features and
  project structure.
