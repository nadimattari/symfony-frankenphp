# Symfony-FrankenPHP

> [!WARNING]
> **This repository is no longer maintained.**
> It is kept for historical reference only. For all new and future projects, use **[nadimattari/SymfonyVueJS](https://github.com/nadimattari/SymfonyVueJS)** instead.

This repository was a starting point for projects using the Symfony framework with FrankenPHP.

## Comparison with SymfonyVueJS

[nadimattari/SymfonyVueJS](https://github.com/nadimattari/SymfonyVueJS) supersedes this repository as the active starter template. Notably, this repository uses **Webpack Encore** (which is in maintenance mode) for frontend assets, whereas **SymfonyVueJS** uses **Symfony Reprise** with Vite.

The tables below compare resolved versions from each repository's lock files (`composer.lock`, `package-lock.json`) and Dockerfiles.

### Core stack versions

| Component | SymfonyFrankenPHP (this repo, v1.0.0) | [SymfonyVueJS](https://github.com/nadimattari/SymfonyVueJS) |
|---|---|---|
| **PHP** | `>=8.2` (8.2.36 in container, `composer.json` platform 8.2.35) | `8.4.*` (container `dunglas/frankenphp:1-php8.4-bookworm`) |
| **Symfony** | `7.4.*` LTS (`framework-bundle` `7.4.21`) | `7.4.*` LTS (`framework-bundle` `7.4.24`) |
| **FrankenPHP** | `dunglas/frankenphp:1-php8.2` (1.x, Caddy + Mercure, worker mode in prod) | `dunglas/frankenphp:1-php8.4-bookworm` (1.x, Caddy + Mercure, worker mode in prod) |
| **Asset bundler** | **Webpack Encore** `4.7.0` / Webpack `5.91.0` (`symfony/webpack-encore-bundle` `2.4.2`) | **Symfony Reprise** `1.5.0` / Vite `8.4.0` (`@vitejs/plugin-vue` `6.0.11`) |
| **Vue.js** | `3.5.46` (`vue-router` `4.3.0`) | `3.5.46` (`vue-router` `5.5.3`) |
| **PrimeVue** | `5.0.5` Community (`@primevue/core` `5.0.5`, `@primeuix/themes` `3.1.1`, `primeicons` `7.0.0`) | `5.0.5` Community (`@primevue/core` `5.0.5`, `@primeuix/themes` `3.1.1`, `primeicons` `8.0.2`) |
| **SakaiVue** | Upstream Sakai Vue `5.0.0` (`ec6b6ef`), full TypeScript + Encore port (not an npm package) | Sakai Vue 5 demo subset (27/28 primary routes + catch-all) ported to JS + Vite + Tailwind 4 with accessibility fixes (not an npm package) |

### Other notable differences

| Area | SymfonyFrankenPHP (this repo) | [SymfonyVueJS](https://github.com/nadimattari/SymfonyVueJS) |
|---|---|---|
| **Node.js** | Node 20 (`node:20-alpine`) | Node 22 (`node:22-bookworm`) |
| **Database** | MariaDB `11.3.2` | PostgreSQL `19.0` (`postgres:19.0-trixie`) |
| **API Platform** | `4.4.6` (`^4.2`) | `5.0.9` (`^5.0`) |
| **Doctrine** | ORM `3.7.5`, DBAL `3.10.6`, DoctrineBundle `2.19.2`, Migrations `3.7.1` | ORM `3.8.0`, DBAL `4.6.0`, DoctrineBundle `3.4.2`, Migrations `4.0.1` |
| **Frontend language & state** | TypeScript `5.9.3` (`vue-tsc` `3.3.14`), Pinia `2.2.8` | JavaScript (ESM; TypeScript deferred to a later version, no Pinia in V1) |
| **Styling & icons** | Tailwind CSS `4.3.5`, `tailwindcss-primeui` `0.6.1`, Sass `1.75.0`, FontAwesome 6, Material Symbols, Chart.js `4.4.2` | Tailwind CSS `4.3.5`, `tailwindcss-primeui` `0.6.1`, PrimeIcons `8.0.2` (no Sass, Chart.js, FontAwesome, or Material Symbols) |
| **Testing & quality gates** | PHPUnit `9.6.38` (via `simple-phpunit`), ESLint `8.57.1`, Prettier `3.2.5` | PHPUnit `11.5.58`, PHPStan `2.3.7` (level 6), PHP-CS-Fixer `3.95.32`, ESLint `10.16.0`, Prettier `3.10.1`, GitHub Actions CI |
| **PHP package installer** | Composer 2 | Composer 2 (dev) + PicoPHP `v0.1.0` (`pico install --frozen` in prod image) |
| **Environments & scope** | Dev + Prod; includes JWT auth, Mailer/Mailpit, and nonce CSP | Dev + UAT + Prod (3-environment matrix); clean V1 starter (auth and mail deferred) |

## What it contains

- Symfony 7.4.x (LTS)
- Doctrine ORM
- API Platform
- Symfony's Mailer
- Debug & Profiler Bundle
- Maker Bundle
- WebPack Encore
    - Sass/SCSS loader
    - Tailwind 4 via PostCSS
    - TypeScript via `ts-loader`
    - Vue loader
- VueJS 3.5 (required by PrimeVue 5)
    - PrimeVue 5 (Community license key required)
    - PrimeIcons
    - FontAwesome
    - MaterialIcons
    - Chart.js
    - ChartDataLabels
- SakaiVue templates
- ESLint, Prettier, SASS, etc
- Docker
    - MariaDB 11.3.2
    - FrankenPHP (Caddy) + Mercure
    - Node 20 (separate container)
    - Mailer - Mailpit (dev only)

## Commands

Run frontend commands in `sf-node` (Node 20); the host does not need Node or npm installed.

| Task                           | Command                                                                |
|--------------------------------|------------------------------------------------------------------------|
| Start/build containers (dev)   | `docker compose up -d`                                                 |
| Stop containers                | `docker compose down`                                                  |
| Production stack               | `docker compose -f compose.yaml -f compose.prod.yaml up -d --build`    |
| Install frontend dependencies  | `docker compose exec sf-node npm ci`                                   |
| Compile JS/CSS (dev)           | `docker compose exec sf-node npm run dev`                              |
| Watch JS/CSS                   | `docker compose exec sf-node npm run watch`                            |
| Production asset build         | `docker compose exec sf-node npm run build`                            |
| Typecheck (`vue-tsc --noEmit`) | `docker compose exec sf-node npm run typecheck`                        |
| Frontend service/guard tests   | `docker compose exec sf-node npm run test:fetch`                       |
| Lint (`eslint`)                | `docker compose exec sf-node npm run lint`                             |
| Run tests                      | `docker compose exec -e APP_ENV=test sf-php vendor/bin/simple-phpunit` |

Run the frontend gates in order before committing asset changes:

```bash
docker compose exec sf-node npm ci
docker compose exec sf-node npm run test:fetch
docker compose exec sf-node npm run typecheck
docker compose exec sf-node npm run build
docker compose exec sf-node npm run lint
```

`npm run lint` currently reports Prettier formatting warnings but exits successfully with 0 errors.

### PrimeUI license key

PrimeVue 5 needs a PrimeUI license key. Set it only in the gitignored `.env.local` (or as a real environment variable in deployment):

```dotenv
PRIMEUI_LICENSE_KEY=your-key-here
```

The container defines an empty default for this variable, so an unset key does not break tests. The key is exposed to the frontend through Twig and may appear in the built JavaScript bundle; that is expected for PrimeUI licenses. Do not commit it. The held Community key has 4 seats and must be renewed before **2027-11-14**. With an empty key, PrimeUI logs `[PrimeUI] PrimeUI license is not configured.` and displays an `Invalid PrimeUI License` banner. An invalid key shows the same banner; add the real key to `.env.local` to clear it.

### Authentication

The SPA uses a short-lived RS256 access token in `localStorage` and an opaque refresh token in an httpOnly cookie. Endpoints:

| Endpoint | Purpose |
|----------|---------|
| `POST /api/login` | JSON `{username, password}` → `{token, expiresIn, data:{name, roles}}`, sets refresh + CSRF cookies |
| `POST /api/token/refresh` | Requires the refresh cookie and `X-CSRF-Token`; rotates both cookies and returns a new token |
| `POST /api/logout` | Revokes the refresh token, clears cookies, returns 204 |
| `GET /api/me` | Bearer-authenticated example endpoint |

Set up keys per environment (never commit them):

```bash
docker compose exec -T sf-php php bin/console lexik:jwt:generate-keypair
# put the passphrase in gitignored .env.local (JWT_PASSPHRASE=...)
# CI/tests likewise need gitignored .env.test.local or an equivalent env var
```

`ACCESS_TOKEN_TTL` defaults to 3600 seconds. Authentication endpoints are rate limited: `/api/login` allows 10 failed attempts per 15 minutes per IP + username (plus a broader IP-wide counter), while `/api/token/refresh` and `/api/logout` each allow 30 attempts per 15 minutes per hashed client IP. Counters live in the MariaDB-backed `cache.rate_limiter` pool so all PHP workers share them. Exceeding a limit returns `429` JSON with `Retry-After` and rate-limit headers. This is application-level abuse protection, not DoS protection.

The Caddy layer adds a partial abuse posture: request bodies are capped at 1 MiB (oversized bodies get `413`), and stalled reads/writes are bounded at 10s/30s with 16 KiB write chunks for non-Mercure requests. Mercure SSE streams are excluded from the write timeout. The bundled FrankenPHP v1.14.0 / Caddy v2.11.9 image has no native rate-limit or connection-limit handler, so there is no proxy request-rate or connection cap. These limits complement the Symfony limits above but do not replace them; they are not a WAF, a DDoS service, or a complete answer to the DoS risk in [ADR 0003](docs/adr/0003-auth-architecture.md).

A strict nonce-based `Content-Security-Policy` is emitted on every main response: `default-src 'self'; script-src 'self' 'nonce-<nonce>'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self' data:; connect-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; object-src 'none'`. A fresh 18-byte base64url nonce is generated per request and applied to the only inline script (the Twig-provided license key globals); Encore assets load from the same origin. `script-src` permits no `'unsafe-inline'`, `'unsafe-eval'` or remote host. `style-src 'unsafe-inline'` is an accepted residual for PrimeVue/Sakai inline styles and injected style tags. In `dev`, WebProfilerBundle adds its own nonce and `'unsafe-inline'` to the displayed header; the exact enforced policy is asserted by functional tests with the toolbar off. See [spec/SPEC-csp-headers.md](spec/SPEC-csp-headers.md).

API Platform docs are registered only in `dev`; other `/api` routes require `ROLE_USER`, except the intentionally public `/api/demo/*` fixtures. The Caddy host fallback serves the SPA shell for direct links such as `/auth/login` and `/pages/crud` in both dev and prod, while leaving `/api/*`, `/build/*` and Mercure untouched.

The accepted XSS trade-off, verification results and residual risks (non-revocable access tokens, `style-src 'unsafe-inline'`, dev dependency advisories) are recorded in [ADR 0003](docs/adr/0003-auth-architecture.md). The full dev/build toolchain audit decisions are in [npm-audit-triage.md](docs/security/npm-audit-triage.md); production dependencies remain clean. Do not expose this authentication setup to untrusted content until the remaining items are resolved.

### Mail

Mail settings come from environment variables. Put real values in the gitignored `.env.local` (or the deployment environment), never in tracked files.

| Variable | Default | Purpose |
|----------|---------|---------|
| `MAILER_DSN` | `smtp://sf-mailer:1025` (`.env`), `null://null` (`.env.test`) | Transport; override in real deployments |
| `MAIL_FROM` | empty | From address; the dispatcher falls back to `no-reply@example.test` |
| `MAIL_REPLY_TO` | empty | Optional `Reply-To` header |
| `MAIL_REDIRECT_TO` | empty | When set, all messages go here, with `[TEST] ... (for <original>)` subject and `X-Original-Recipient` header |
| `MAIL_THROTTLE_SECONDS` | `0` | Integer pause between consecutive messages |

Two bearer-authenticated endpoints are available:

| Endpoint | Purpose |
|----------|---------|
| `GET /api/mail/settings` | `{from, replyTo, redirectTo, throttleSeconds, isRedirecting, testMode}`; drives the `TEST MODE` banner |
| `POST /api/mail/test` | Optional `{recipient}`; sends one message and returns `{runId, status, recipient, effectiveRecipient, message}` |

To verify delivery in dev (start Mailpit with `docker compose up -d sf-mailer` if the `dev` profile service is not running):

```bash
TOKEN=$(curl -sS -X POST http://localhost:8180/api/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"<dev-user>","password":"<dev-password>"}' | jq -r .token)
curl -sS -H "Authorization: Bearer $TOKEN" http://localhost:8180/api/mail/settings
curl -sS -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"recipient":"someone@example.test"}' http://localhost:8180/api/mail/test
```

Open http://localhost:8125 to see the captured message. With no redirect configured the recipient is used as given; omitting it sends to `test@example.test`. Dev uses Mailpit and `test` uses the null transport, so both are safe without a redirect. In any other environment `/api/mail/test` returns `503` unless `MAIL_REDIRECT_TO` is set; enable it there only with a real `MAILER_DSN`, `MAIL_FROM` and a dedicated redirect inbox. Sends are synchronous — there is no detached worker. Report, invoice and pricing mail endpoints are intentionally not ported; see [ADR 0004](docs/adr/0004-mail-architecture.md).

## Releases

`main` is released as **v1.0.0** (2026-11-25): the auth rate-limiting and CSP blockers are closed, the post-gate cleanup is applied, and the annotated tag has been created and pushed. The previous tagged release is **v0.2.0** (PrimeVue 5 / Sakai 5 / TypeScript / Tailwind 4 plus auth and mail). The starter baseline is frozen on branch `release/v0.1` and tagged **v0.1.0** (commit `84550eb`); it is not receiving further changes. The older `pre-migration` tag (`c2e19cd`) is historical only.

- [CHANGELOG.md](CHANGELOG.md) — human-readable release notes, including the v1.0.0 entry.
- [docs/releases/version-inventory.md](docs/releases/version-inventory.md) — resolved framework, library and infrastructure versions for each tagged release, including v1.0.0.
- [ADR 0005](docs/adr/0005-release-and-branch-strategy.md) — why the baseline is a frozen branch, why `main` was fast-forwarded instead of rewritten, and the 2026-11-25 gate note.

## Services

### Development

| Service     | Host URL / port          | Container port |
|-------------|--------------------------|----------------|
| `sf-php`    | http://localhost:8180    | 80             |
| `sf-php`    | https://localhost:8443   | 443            |
| `sf-db`     | localhost:3381           | 3306           |
| `sf-mailer` | http://localhost:8125    | 8025           |
| `sf-node`   | -                        | -              |

Dev HTTPS uses Caddy's internal CA, so the certificate is not publicly trusted (use `curl -k` or accept the browser warning).

### Production

| Service  | Host URL / port         | Container port |
|----------|-------------------------|----------------|
| `sf-php` | http://localhost (80)   | 80             |
| `sf-php` | https://localhost (443) | 443            |

Production exposes **only** ports 80 and 443. The database and Mailpit are not published; Mailpit is not started at all in production. `sf-node` is only run through the `build` profile to compile assets.

## Notes

- Webpack Encore is in maintenance mode. Symfony Reprise is the modern replacement but requires PHP 8.4+, Node 22.18+/24.11+ and Symfony 7.4 or 8; this project stays on Symfony 7.4 LTS / PHP 8.2 / Node 20 for now. Symfony 8 has no LTS branch available yet (8.4 LTS is due in November 2027), so Reprise re-evaluation is targeted for **November 2027** — see ADR 0001 and Task 35.
- Authentication decisions, verification results and residual risks are in ADR 0003 (`docs/adr/0003-auth-architecture.md`).
- FrankenPHP worker mode is enabled in production via `docker/caddy/Caddyfile.prod`.
- Production HTTPS currently uses Caddy's internal CA (`tls internal`). Replace it with a publicly-trusted certificate (or a real domain) before deploying.
