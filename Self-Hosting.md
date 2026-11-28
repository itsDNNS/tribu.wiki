# Self-Hosting Guide

Everything you need to run Tribu on your own server.

## Use this guide for

- installing Tribu on your own infrastructure
- configuring environment variables, reverse proxy, and phone sync
- connecting Home Assistant through REST sensors and Tribu webhooks
- backups, updates, and troubleshooting in production-like setups

If you want the public overview, start with the [README](https://github.com/itsDNNS/tribu#readme). If you want the product tour, start with [Getting Started](Getting-Started). If you want local development workflow, tests, and PR expectations, use [CONTRIBUTING.md](https://github.com/itsDNNS/tribu/blob/main/CONTRIBUTING.md).

## First-run checklist

1. Copy `docker/.env.example` to `.env` and fill required secrets.
2. Set `TZ` to your household's time zone, for example `Europe/Berlin`.
3. Start the stack with `docker compose up -d`.
4. Register the first user. This user becomes the family admin and the instance admin.
5. Confirm login works over HTTPS. With the default `SECURE_COOKIES=auto` the auth cookies get the `Secure` flag on their own once Tribu is reached over HTTPS.
6. Add a reverse proxy and TLS if exposing Tribu beyond localhost.
7. Enable backups and download one test archive.
8. Decide whether to follow `latest` or `stable` images. See [Image tags](#image-tags).
9. Add optional integrations only after the core app is healthy: phone sync, push, SSO, Home Assistant, wall display, webhooks, AI assistants (MCP).

## Known good deployment paths

| Path | Good for | Notes |
|------|----------|-------|
| Docker Compose CLI | Linux server, VM, mini PC | Most transparent for logs and troubleshooting |
| Portainer | Users who manage stacks in a UI | Paste the Compose file and `.env` values carefully |
| Dockge or Dockhand | Homelab stack management | Use the same Compose semantics as CLI |
| NAS or external storage | Durable backups | Bind mount `/backups` to a path that survives container recreation |


## Prerequisites

- **Docker** with **Compose v2** (`docker compose`, not the legacy `docker-compose`)
- Enough memory for PostgreSQL, Valkey, the frontend, and the backend. With Valkey configured, the backend runs two worker processes of roughly 150 to 200 MB each; see [Backend workers](#backend-workers) for small machines.
- **1 GB disk** for the database volume, plus space for backups
- A **domain with TLS** if you plan to expose Tribu to the internet (see [Reverse Proxy](#reverse-proxy))

## Quick Start

The fastest path is the stack snippet in the [README](https://github.com/itsDNNS/tribu#quick-start). It works with Portainer, Dockge, Dockhand, or the CLI.

```bash
mkdir tribu && cd tribu
curl -LO https://raw.githubusercontent.com/itsDNNS/tribu/main/docker/docker-compose.yml
curl -LO https://raw.githubusercontent.com/itsDNNS/tribu/main/docker/.env.example
cp .env.example .env
# Fill in JWT_SECRET and POSTGRES_PASSWORD (see below)
docker compose up -d
```

Open [localhost:3000](http://localhost:3000) and register. The first user becomes the family admin.

The reference Compose file publishes only the frontend on port `3000`. The backend is reachable only inside the Compose network; the frontend forwards API, live shopping, DAV, and SSO callback requests to it, and renders the e-ink display picture itself. The backend container reports its health at `/health`, and the frontend starts once the backend is healthy.

## Home Assistant

Tribu ships a Home Assistant package for REST sensors, a webhook automation example, a quick-capture REST command, and a small dashboard card. See [Home Assistant integration](Home-Assistant) for setup and privacy notes.

## Configuration Reference

Configuration is done through environment variables. The reference Compose file reads them from your `.env` file.

### Required

| Variable | Description | Generate with |
|----------|-------------|---------------|
| `JWT_SECRET` | Secret key for signing JWT auth tokens | `openssl rand -hex 32` |
| `POSTGRES_PASSWORD` | PostgreSQL database password | `openssl rand -hex 16` |

The backend refuses to start if these are missing.

### Optional

The reference Compose file passes these variables from `.env` to the backend:

| Variable | Default | Description |
|----------|---------|-------------|
| `SECURE_COOKIES` | `auto` | `auto` sets the `Secure` flag on auth cookies whenever the browser reaches Tribu over HTTPS (also behind a TLS proxy that sends `X-Forwarded-Proto`). `true` always sets it, `false` never does. Older `.env` files may still say `false` from the previous example; remove that line to use `auto`. |
| `BASE_URL` | *(auto-detect)* | Public URL of your instance, for example `https://tribu.example.com`. Used for push notification payloads and absolute links. Auto-detected from request headers if not set. |
| `TZ` | UTC | IANA time zone for family calendar and task times, reminders, and quiet hours, for example `Europe/Berlin`. If unset or invalid, Tribu uses UTC. Audit and session timestamps stay in UTC. |
| `JWT_EXPIRE_HOURS` | `24` | Lifetime of the short-lived access cookie, in hours. The web app refreshes active sessions with a revocable refresh cookie. |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `30` | Lifetime of a refresh session, in days. Keep `JWT_SECRET` stable so sessions survive container updates. |
| `ALLOW_OPEN_REGISTRATION` | `false` | Enables public registration after initial setup. Keep disabled for normal self-hosted instances and invite users instead. |
| `SETUP_RESTORE_TOKEN` | empty | Required for initial setup restore. Leave empty to disable setup restore, or set a one-time secret and enter it in the restore screen. |
| `SETUP_RESTORE_MAX_BYTES` | `104857600` | Maximum setup restore archive size in bytes. |
| `CORS_ALLOWED_ORIGINS` | *(empty)* | Comma-separated exact browser origins for deployments that call the backend directly. The default allows localhost development origins only. Listed origins may also use the session cookie; requests that other sites start with the cookie are rejected. |
| `CORS_ALLOW_LAN_ORIGINS` | `false` | Set to `true` only if you deliberately expose the backend to `192.168.x.x` browser origins. |
| `TRUSTED_PROXY_CIDRS` | *(empty)* | Comma-separated reverse proxy networks whose `X-Forwarded-For` header gives the client address, for login and registration rate limits and the failed sign-in log line. Leave unset unless a trusted proxy sits in front of the backend. See [Failed sign-ins](#failed-sign-ins). |
| `MCP_ENABLED` | `true` | Set to `false` to turn off the [AI assistant (MCP) endpoint](AI-Assistants-%28MCP%29) for everyone. |
| `SUBSCRIPTIONS_ALLOW_PRIVATE_NETWORKS` | `false` | Set to `true` to let calendar feed subscriptions, recipe imports, and gift link previews fetch addresses on your local network. Leave `false` unless you trust the targets. |
| `ICS_FEED_MAX_BYTES` | `1048576` | Largest calendar feed Tribu downloads, in bytes (1 MiB by default). Raise it for big feeds, for example `5242880` for 5 MiB. |
| `ICS_MAX_EVENTS` | `500` | Most events one calendar feed sync or ICS import takes over; the rest are skipped with a warning. Raise it together with `ICS_FEED_MAX_BYTES` for big feeds. Higher limits need more memory, and adding or previewing a big feed takes longer while the page waits. |
| `WEBHOOK_ALLOWED_HOSTS` | *(empty)* | Comma-separated hosts on your local network that webhooks may reach, for example `homeassistant.lan,192.168.1.50`. List each host exactly as it appears in the webhook URL. Other private or local addresses stay blocked. |
| `VAPID_PUBLIC_KEY` | *(empty)* | VAPID public key for browser push notifications. See [Push Notifications](#push-notifications-optional). |
| `VAPID_PRIVATE_KEY` | *(empty)* | VAPID private key for browser push notifications. |
| `VAPID_CLAIMS_EMAIL` | *(empty)* | Contact email for VAPID claims, for example `mailto:admin@example.com`. |

The backend also reads the following variables, but the reference Compose file does not pass them. To use them, add them to the `environment` section of the `backend` service, for example in a Compose override file:

| Variable | Default | Description |
|----------|---------|-------------|
| `TRIBU_WORKERS` | `2` with Valkey, otherwise `1` | Number of backend worker processes. See [Backend workers](#backend-workers). |
| `NOTIFICATION_DESTINATION_SECRET_KEY` | `JWT_SECRET` fallback | Secret used to encrypt saved Apprise destination URLs. Keep it stable across upgrades and restores. |
| `NOTIFICATION_DESTINATION_ALLOWED_HOSTS` | *(empty)* | Comma-separated hostnames or IP addresses that may point to private notification destinations. Prefer this over the global private-host switch. |
| `NOTIFICATION_DESTINATION_ALLOW_PRIVATE_HOSTS` | `false` | Allows private, loopback, link-local, shared, reserved, or unresolved destination hosts for fully trusted single-household deployments. |
| `NOTIFICATION_DESTINATION_CONNECT_TIMEOUT_SECONDS` | `4` | Connect timeout for external notification delivery, clamped between 0.5 and 30 seconds. |
| `NOTIFICATION_DESTINATION_READ_TIMEOUT_SECONDS` | `4` | Read timeout for external notification delivery, clamped between 0.5 and 30 seconds. |
| `DAV_STORAGE_FOLDER` | built-in | Optional. Tribu keeps calendars and contacts in the database, not in this folder, so it does not need a persistent volume. |

`REDIS_URL` is set to `redis://valkey:6379/0` directly in the reference Compose file. Change it there if your Valkey or Redis service has a different name.

Example override that adds variables to the backend:

```yaml
# docker-compose.override.yml
services:
  backend:
    environment:
      NOTIFICATION_DESTINATION_ALLOWED_HOSTS: gotify.lan
```

## Reverse Proxy

Running behind a reverse proxy gives you TLS (HTTPS), a clean domain, and is **required** for secure cookies. With the default `SECURE_COOKIES=auto`, Tribu marks its cookies `Secure` when the proxy reports HTTPS through `X-Forwarded-Proto` (all examples below do); set `SECURE_COOKIES=true` to enforce it regardless.

> **Simplest setup:** send everything to the frontend on port `3000`, with WebSocket upgrade headers. The frontend forwards `/api/*` (without the `/api` prefix), `/ws/shopping/*`, `/dav`, `/.well-known/{caldav,carddav}`, and `/auth/oidc/*` to the backend, and serves `/display/image.png` itself. The first Nginx example below works this way with the reference Compose file.
>
> **Split setups** (the Caddy example and the second Nginx example) send some paths straight to the backend on `localhost:8000`. The reference Compose file does not publish the backend port, so publish it on the loopback interface first, for example with a Compose override:
>
> ```yaml
> # docker-compose.override.yml
> services:
>   backend:
>     ports:
>       - "127.0.0.1:8000:8000"
> ```
>
> In split setups, `/api` must reach the backend **without** the `/api` prefix, while `/dav` and `/.well-known/{caldav,carddav}` must reach it unchanged. Shopping live sync needs `/ws/*` forwarded with WebSocket upgrade headers. Keep `/auth/oidc/*` and `/display/image.png` on the frontend.
>
> The [AI assistant (MCP) endpoint](AI-Assistants-%28MCP%29) needs no extra rule: `/api/mcp` goes through the existing `/api` route, and the backend serves it as `/mcp`. It takes ordinary `POST` requests with JSON answers, without streaming, so no special buffering or upgrade settings are needed.

### Failed sign-ins

Every failed sign-in writes `Failed sign-in: ip=<address> method=<password|two-step>` to the backend log, so fail2ban, CrowdSec or similar can ban addresses that keep failing; [SECURITY.md](https://github.com/itsDNNS/tribu/blob/main/SECURITY.md#banning-repeated-failed-sign-ins) has a fail2ban filter. Behind a reverse proxy, set `TRUSTED_PROXY_CIDRS` to cover the proxy and Tribu's own frontend container (for a standard Docker setup the Docker networks, for example `172.16.0.0/12`). Otherwise every line shows the same internal address and a ban locks everyone out.

After 3 wrong passwords for an email, Tribu also makes each further attempt wait, starting at 1 second and doubling up to 5 minutes. A right password clears the count.

### Security headers

The frontend sends `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin` and `Cross-Origin-Opener-Policy: same-origin` on every response. Every page except the wall display also refuses to be framed by other sites (`frame-ancestors 'none'`, `X-Frame-Options: DENY`) and blocks plugins and foreign base URLs. `/display` stays embeddable, so a shared home display can sit inside a Home Assistant dashboard or another kiosk page. A `Content-Security-Policy` lets the browser run only Tribu's own script files and its one built-in startup script, and reports (without blocking) anything that bypasses Trusted Types. Your proxy does not need to add these headers; if it sets its own `Content-Security-Policy`, browsers apply both, so a proxy policy can only make it stricter. Make sure it does not remove Tribu's headers.

### Caddy (recommended)

Caddy handles TLS certificates automatically via Let's Encrypt.

```
tribu.example.com {
	handle_path /api/* {
		reverse_proxy localhost:8000
	}
	handle /ws/* {
		reverse_proxy localhost:8000
	}
	handle /dav {
		reverse_proxy localhost:8000
	}
	handle /dav/* {
		reverse_proxy localhost:8000
	}
	handle /.well-known/caldav {
		reverse_proxy localhost:8000
	}
	handle /.well-known/carddav {
		reverse_proxy localhost:8000
	}
	handle {
		reverse_proxy localhost:3000
	}
}
```

### Nginx

If you want the simplest setup, proxy everything to the frontend on port `3000`. Tribu's frontend already forwards `/api/*`, `/ws/shopping/*`, `/dav*`, `/.well-known/{caldav,carddav}`, and `/auth/oidc/*` to the backend.

```nginx
upstream tribu-frontend {
    zone tribu-frontend 64k;
    server 127.0.0.1:3000;
    keepalive 2;
}

map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      "";
}

server {
    listen 443 ssl;
    http2 on;
    server_name tribu.example.com;

    ssl_certificate     /etc/letsencrypt/live/tribu.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/tribu.example.com/privkey.pem;
    client_max_body_size 10M;

    location / {
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_pass http://tribu-frontend;
        proxy_read_timeout 180s;
    }
}
```

If you prefer handling backend routes directly in nginx, this split setup also works. Keep the trailing slash on `proxy_pass http://127.0.0.1:8000/;` inside `location /api/` so nginx strips the `/api` prefix before forwarding to the backend.

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name tribu.example.com;

    ssl_certificate     /etc/letsencrypt/live/tribu.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/tribu.example.com/privkey.pem;
    client_max_body_size 10M;

    location /api/ {
        proxy_pass http://127.0.0.1:8000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /ws/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location = /dav {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /dav/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location = /.well-known/caldav {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location = /.well-known/carddav {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Traefik

Add these labels to the `frontend` service in your `docker-compose.yml`:

```yaml
frontend:
  labels:
    - "traefik.enable=true"
    - "traefik.http.routers.tribu.rule=Host(`tribu.example.com`)"
    - "traefik.http.routers.tribu.entrypoints=websecure"
    - "traefik.http.routers.tribu.tls.certresolver=letsencrypt"
    - "traefik.http.services.tribu.loadbalancer.server.port=3000"
```

And for the `backend` service:

```yaml
backend:
  labels:
    - "traefik.enable=true"
    - "traefik.http.middlewares.tribu-api-strip.stripprefix.prefixes=/api"
    - "traefik.http.routers.tribu-api.rule=Host(`tribu.example.com`) && PathPrefix(`/api`)"
    - "traefik.http.routers.tribu-api.entrypoints=websecure"
    - "traefik.http.routers.tribu-api.tls.certresolver=letsencrypt"
    - "traefik.http.routers.tribu-api.middlewares=tribu-api-strip"
    - "traefik.http.routers.tribu-ws.rule=Host(`tribu.example.com`) && PathPrefix(`/ws`)"
    - "traefik.http.routers.tribu-ws.entrypoints=websecure"
    - "traefik.http.routers.tribu-ws.tls.certresolver=letsencrypt"
    - "traefik.http.routers.tribu-ws.service=tribu-api"
    - "traefik.http.routers.tribu-dav.rule=Host(`tribu.example.com`) && (PathPrefix(`/dav`) || Path(`/.well-known/caldav`) || Path(`/.well-known/carddav`))"
    - "traefik.http.routers.tribu-dav.entrypoints=websecure"
    - "traefik.http.routers.tribu-dav.tls.certresolver=letsencrypt"
    - "traefik.http.routers.tribu-dav.service=tribu-api"
    - "traefik.http.services.tribu-api.loadbalancer.server.port=8000"
```

When using Traefik, remove the frontend's `ports` section, since Traefik handles routing. The reference Compose file does not publish the backend port; Traefik reaches the backend on the Docker network, so the backend port does not need to be exposed publicly. Traefik and the Tribu services must share a Docker network. Requests that match none of the backend rules, including `/auth/oidc/*` and `/display/image.png`, go to the frontend.

## Single Sign-On (OIDC)

Tribu speaks OpenID Connect, so you can delegate authentication to an existing identity provider (Authentik, Zitadel, Keycloak, or any other OIDC-compatible stack).

### 1. Create a client at your provider

Set these values when you register Tribu as an OIDC client:

- **Redirect URI / Callback URL**: `https://<your-tribu-domain>/auth/oidc/callback`
- **Client type**: Confidential (Tribu stores a client secret).
- **Grant type**: Authorization Code with **PKCE (S256)**.
- **Scopes**: `openid profile email` (Tribu needs the `email` + `email_verified` claims to match a login to an existing family member).

Provider-specific hints:

| Provider | Issuer URL shape | Notes |
|----------|------------------|-------|
| Authentik | `https://auth.example.com/application/o/tribu/` | Copy the value of "OpenID Configuration Issuer" from the provider page. The trailing slash matters. |
| Zitadel | `https://<instance>.zitadel.cloud` | Register a "Web" application with PKCE. The issuer is your instance root URL. |
| Keycloak | `https://keycloak.example.com/realms/<realm>` | Create a confidential OIDC client in the realm hosting your users. If the client's `token_endpoint_auth_method` is pinned to `client_secret_basic`, Tribu will fall back to HTTP Basic automatically. |
| Generic | `https://idp.example.com` | Any OIDC-conformant provider with a `/.well-known/openid-configuration` document. |

### 2. Enable SSO in Tribu

Sign in as the instance admin, open **Manage your family → Single Sign-On** (from the account menu, or **Settings → Family → Single Sign-On**), and fill in:

- **Provider preset**: Pick your provider for better placeholders and the default button label.
- **Issuer URL**: From the table above.
- **Client ID / Client secret**: From your provider.
- **Scopes**: Leave at `openid profile email` unless your provider is unusual.
- **Allow new accounts via SSO**: Required only if you also share SSO-backed invitation links (see below).
- **Disable password login**: Optional. Only takes effect once SSO is fully configured so you cannot lock yourself out.

Use **Test discovery** to verify the provider is reachable before saving.

### 3. User onboarding paths

- **Matching an existing account by email.** When an SSO login arrives for an email that already belongs to a Tribu user, Tribu links the new identity and logs them in. The provider must mark the email as verified (`email_verified=true` in the ID token), otherwise Tribu refuses to link.
- **Invitation-bound signup.** If **Allow new accounts via SSO** is enabled, creating an invitation link via **Manage your family → Invitations** and sharing it with a new family member lets them finish onboarding entirely through the IdP. The link's preset role + adult flag apply on creation.
- **Local admin recovery.** Password login is preserved as long as **Disable password login** is unchecked. Even if you flip it on, Tribu's `/auth/register-with-invite` and `/auth/login` endpoints only refuse password auth when SSO is *ready* (enabled + issuer + client configured), so mis-configurations never lock out the admin.

### 4. Reverse proxy

All Tribu reverse-proxy examples in this guide already forward `/auth/oidc/*` to the Tribu frontend, which proxies it to the backend. No extra rules are needed. If you use a custom split setup that routes `/api/*` directly to the backend, do **not** route `/auth/oidc/*` directly. Keep it going through the frontend so the callback URL (`/auth/oidc/callback`) matches what your IdP has registered.

### 5. Secret storage

The client secret is stored in Tribu's `system_settings` table as plaintext, the same trust model as `JWT_SECRET` in your `.env`. Put the database volume on encrypted storage if your threat model requires it, and rotate the secret by editing the admin form and clicking **Clear secret** before pasting a new one.

## Push Notifications (Optional)

Tribu supports browser push notifications for reminders and household updates, such as event reminders, overdue tasks, birthdays, and meal reminders. See [Notifications and Push](Notifications-and-Push) for the categories and reminder buttons.

### 1. Generate VAPID Keys

```bash
# Requires Node.js
npx web-push generate-vapid-keys
```

This outputs a public key, private key, and a subject line.

### 2. Add to `.env`

```
VAPID_PUBLIC_KEY=BPxr...your-public-key
VAPID_PRIVATE_KEY=your-private-key
VAPID_CLAIMS_EMAIL=admin@example.com
```

### 3. Restart

```bash
docker compose up -d
```

Users can then enable push notifications under **Settings → My account → Notifications**. Push notifications require HTTPS (a reverse proxy with TLS). On iPhone and iPad, Web Push only works for the installed Home Screen app on supported iOS/Safari versions, not from a normal browser tab. If Settings says server push is not configured, verify all three VAPID variables are set and run `docker compose up -d` again (a plain `docker compose restart` does not apply `.env` changes).

### Reminder timing

Calendar reminders are checked once per minute in the backend's `TZ` time zone. Their push messages use high urgency, expire when the event starts, and show an absolute start time. Browser push requests time out after 10 seconds, so one unreachable device does not hold up other reminders.

A successful send means the push service accepted the message; it does not confirm when a phone showed it. When you investigate delays, compare the reminder's send time (UTC in the database) with the event's local time and the time the phone received it. For a web app installed from Chrome on Android, Chrome handles background push; if delivery is deferred only while the phone is idle, a battery optimization exception for Chrome may be needed. See Android's [Doze and App Standby guidance](https://developer.android.com/training/monitoring-device-state/doze-standby).

## Household Notification Destinations (Optional)

Admins can add Apprise-backed destinations for household reminders and notifications, such as Gotify, ntfy, Telegram, Matrix, Pushover, or email. This is separate from browser push: in-app notifications and browser push are saved first, then Tribu attempts the external destination delivery. The destination API always uses Apprise for new destinations; `provider: "apprise"` is still returned for compatibility, and any legacy `provider` value sent on create is ignored.

### Requirements

- The backend image must include the `apprise` Python package.
- The destination platform must be reachable from the backend container.
- Only household admins can create, update, test, or delete destinations.

### Setup

1. Open **Settings → Family → Household notifications**.
2. Select **Add destination** and enter a human-readable name and an Apprise URL.
3. Choose which notification events should be sent there. Shopping-specific choices are **Shopping list changed** and **Shopping item changed**.
4. Use **Send test** before relying on the destination for real reminders or shopping updates.

The `NOTIFICATION_DESTINATION_*` variables are not in the reference Compose file. Add them to the backend's environment as shown under [Optional](#optional).

Use placeholder examples in public docs and screenshots, not real tokens:

```text
ntfy://ntfy.sh/family-topic
gotify://host.example/token
```

### Privacy and reliability notes

External destinations are another place where household data is visible. Message content and delivery metadata may be stored by the destination platform, depending on that service.

Tribu stores destination URLs encrypted with `NOTIFICATION_DESTINATION_SECRET_KEY` when set, otherwise `JWT_SECRET`. Keep that secret stable across upgrades and restores. Existing legacy plaintext rows remain readable for upgrade compatibility, but newly saved or updated destinations are encrypted.

Tribu does not show saved destination URLs back in Settings after creation. Backups can include encrypted destination URLs, so protect backups like application secrets.

By default Tribu only allows destination URLs that resolve to globally routable addresses. Unresolved hostnames, loopback, link-local, private, shared, multicast, reserved, or unspecified addresses are blocked at save time and checked again during delivery. If a self-hosted Gotify, ntfy, Matrix, or SMTP server is intentionally private, allow it explicitly with `NOTIFICATION_DESTINATION_ALLOWED_HOSTS=gotify.lan,192.168.1.10` or, for fully trusted single-household deployments, `NOTIFICATION_DESTINATION_ALLOW_PRIVATE_HOSTS=true`. Prefer the host allowlist over the global switch.

If Apprise is unavailable or a destination fails, Tribu keeps in-app and browser push notifications working and records the destination delivery result for troubleshooting.

## Phone Sync (CalDAV / CardDAV)

Tribu can sync calendars, contacts, and optionally tasks with phones and DAV-compatible clients. Calendar events use **CalDAV VEVENT**, contacts use **CardDAV**, and tasks use a separate **CalDAV VTODO** collection.

### Requirements

- A running Tribu instance with a reachable public or local URL
- HTTPS if you want to connect phones outside a trusted local-only setup
- A user account that already belongs to the relevant family
- A **Personal Access Token (PAT)** for DAV login
- For Android tasks, DAVx5 plus a compatible task app such as Tasks.org or OpenTasks

### Where to find the sync details

After signing in to Tribu:

1. Open **Settings**
2. Under **My account**, open **Phone sync**
3. Copy the shared **Server URL** and your username

The server discovers the calendars, address books, and enabled task collections for every family you belong to. Select the collections you want in iOS or DAVx5.

### Authentication and opt-in task access

DAV clients use **HTTP Basic Auth** with:

- **Username:** your Tribu email address, or your username if you sign in without one
- **Password:** a Tribu Personal Access Token (PAT)

Recommended PAT scopes:

- Calendar: `calendar:read` / `calendar:write`
- Contacts: `contacts:read` / `contacts:write`
- Tasks: `tasks:read` / `tasks:write`

Use read-only scopes for subscription-style access and write scopes for two-way sync. Task sync is deliberately opt-in: the task collection appears only when the PAT contains an explicit `tasks:read` or `tasks:write` scope. An existing wildcard (`*`) token does not enable DAV task access. **Settings → My account → Phone sync** can create a dedicated two-way task token with **Enable task sync**; advanced users can create a read-only task token under **Settings → My account → API Tokens**.

### iPhone / iPad setup

For calendars:

1. Open **Settings → Apps → Calendar → Calendar Accounts → Add Account → Other → Add CalDAV Account**
2. Enter the shared Server URL from **Settings → My account → Phone sync**
3. Enter your Tribu email address and a PAT with calendar scopes
4. Save and enable the family calendars you want

For tasks in Apple Reminders, add a separate CalDAV account with the same Server URL and the dedicated task-sync PAT. Enable **Reminders** for that account and select the Tribu task lists you want. Keeping the task PAT separate makes the opt-in boundary explicit and leaves existing calendar accounts unchanged.

For contacts:

1. Open **Settings → Apps → Contacts → Contacts Accounts → Add Account → Other → Add CardDAV Account**
2. Enter the same Server URL
3. Enter your Tribu email address and a PAT with contact scopes
4. Save and enable the family address books you want

### Android setup

Use **DAVx5** for DAV discovery and sync:

1. Install DAVx5 and a compatible task app such as Tasks.org or OpenTasks
2. In DAVx5, add an account using **Login with URL and user name**
3. Enter the shared Server URL, your Tribu email address, and the appropriate PAT
4. Enable the desired calendars, address books, and task collections
5. Open the task app and enable its DAVx5 integration if required

A dedicated PAT containing `tasks:read,tasks:write` is recommended for two-way task sync.

### Task field behavior

Tribu synchronizes task title, notes, due date or due time, open/completed state, completion time, and priority. Client-only VTODO properties such as categories, URLs, relations, alarms, and non-reserved extension fields are preserved where possible, but they are not shown in the Tribu task editor.

Family, assignee, creator, reward amount, reward confirmation, and internal IDs remain Tribu-only. A DAV client cannot clear or reassign them. Tribu remains the recurrence engine: recurring tasks appear as individual VTODO resources, and completing one creates the next occurrence in Tribu. Uploaded RRULE-based VTODO recurrence is rejected instead of being accepted with different semantics.

### What to expect

Once connected, you can:

- create and edit events on your phone and see them in Tribu
- create and edit contacts on your phone, and see contact edits made in Tribu on the phone
- create, edit, complete, reopen, and delete tasks through an enabled VTODO task collection
- keep calendar, contact, and task access on separate least-privilege tokens

How sync behaves:

- **Incremental sync:** calendar, contact, and task collections support sync tokens, so clients that use them only download what changed. A client whose token is too old does one full sync again.
- **Event details from apps:** alarms, links, and other details a calendar app adds to an event are kept and returned to the app. Tribu's own fields (title, time, place, notes, repetition, participants) always win.
- **Events kept intact:** locations, multi-day all-day events, events with a duration instead of an end time, and series with a fixed number of occurrences sync without losing their shape.
- **Changed occurrences:** a series and its changed single occurrences are served as one calendar resource.
- **Contacts:** birthdays keep their year in both directions, and fields Tribu does not show round-trip unchanged.
- **Storage:** DAV data lives in the PostgreSQL database. No separate DAV volume is needed, and the database backup covers it.

### Troubleshooting

- Make sure the PAT has the literal scopes required for the DAV collection you want to use; `*` does not opt a token into task sync
- If login works in the browser but not in the DAV client, double-check that you are using the **PAT**, not your normal account password
- If task collections do not appear, confirm the account uses a PAT with `tasks:read` or `tasks:write`, then refresh collection discovery
- On Android, confirm both DAVx5 and a compatible task app are installed and connected
- If you are exposing Tribu through a reverse proxy, confirm HTTPS is working correctly and the public URL is stable
- If the client appears stale after reconnecting, force a refresh/resync in the DAV app once before troubleshooting deeper

## Backup & Restore

Tribu has a built-in backup system under **Manage your family → Backups**, available to the instance admin. For the full supported runbook, including copy/paste Docker Compose backup and restore commands, use [Backup and Restore](Backup-&-Restore).

### Automatic Backups

The instance admin configures automatic backups in **Manage your family → Backups** (from the account menu, or **Settings → Family → Backups**):

- **Schedule**: daily, weekly, or monthly
- **Retention**: how many backups to keep (oldest are deleted automatically)

### Backup Format

Each Admin backup is a `tribu-backup-YYYY-MM-DD-HHMMSS.tar.gz` archive containing:

- `database.dump`: PostgreSQL dump (`pg_dump -Fc` custom format)
- `metadata.json`: backup version, Alembic revision, PostgreSQL version, timestamp

The export is a database backup. It includes Tribu household data such as calendars, tasks, contacts, shopping lists, meal plans, recipes, rewards, gifts, families, members, and app settings stored in the database.

The dump contains the whole database. That includes secrets stored in the database: the OIDC client secret (stored in plain text) and the encrypted notification destination URLs. Treat every backup archive like a password store. The **Not included** list in the Backups section names OIDC client secrets, but the database dump does contain the secret.

It does not include deployment-level secrets or host files such as `JWT_SECRET`, `POSTGRES_PASSWORD`, `SETUP_RESTORE_TOKEN`, reverse proxy configuration, TLS certificates, or files outside the database and configured backup volume. Keep your `.env`, Compose file, and reverse proxy configuration in your normal server backup. Destination URLs can only be decrypted with the same `NOTIFICATION_DESTINATION_SECRET_KEY`, or `JWT_SECRET` when that key is not set.

### Manual Backup

Select **Create backup** under **Manage your family → Backups**. If you automate backup API calls, use an authenticated admin context and keep session cookies or tokens out of logs, screenshots, and shell history.

### Restore

Backups can be restored during the **Setup Wizard** on a fresh installation that has no users yet. Setup restore requires `SETUP_RESTORE_TOKEN`: set it in `.env` before starting the stack and enter the same value in the restore screen. Without it, Tribu refuses the upload. Tribu then restores the database and runs any pending migrations automatically. Use [Backup and Restore](Backup-&-Restore) for the operator-level Compose restore drill.

### External Backup Storage

By default, backups are stored in a Docker volume. To store them on a NAS or external drive, replace the volume with a bind mount in your `docker-compose.yml`:

```yaml
backend:
  volumes:
    - /mnt/nas/backups/tribu:/backups
```

### API Endpoints

Backup endpoints live under `/admin/backup` and require the instance admin. See [API documentation](#api-documentation) for the exact routes and schemas.

## Updating

```bash
docker compose pull
docker compose up -d
```

Database migrations run automatically on startup via Alembic. No manual migration steps are normally needed.

Before updating:

1. Read the [Changelog](Changelog) and the [release notes](https://github.com/itsDNNS/tribu/releases), especially their upgrade notes and the migrations each release adds.
2. Note the image tags you run now, so you know which version to go back to.
3. With the current version still running, create a fresh backup: **Create backup** under **Manage your family → Backups** (then download the archive), or the [Compose backup commands](Backup-&-Restore#compose-backup-commands). Copy it off the server.
4. Keep a copy of `.env`, Compose overrides, reverse proxy config, and TLS material.
5. Update during a time when the household can tolerate a short interruption.

This pre-update backup is the only supported way back if the new version adds database migrations. See [Rolling back](#rolling-back).

After updating, check the backend version under **Manage your family → System** and the app version under **Settings → About & Support**. They should match.

### Image tags

| Tag | Follows | Use it when |
|-----|---------|-------------|
| `latest` | every change merged to `main`, and every release | you want fixes and features as soon as they are merged; the reference Compose file uses it |
| `stable` | tagged releases only | you prefer to update when a release with notes is published |
| `vYYYY-MM-DD` | one release, for example `v2026-09-30` | you want to pin a version and update deliberately |

Backend and frontend must always use the same tag. Both images are published for `linux/amd64` and `linux/arm64`.

To pin a version, set both images in your Compose file to the release tag, for example:

```yaml
services:
  backend:
    image: ghcr.io/itsdnns/tribu-backend:v2026-09-30
  frontend:
    image: ghcr.io/itsdnns/tribu-frontend:v2026-09-30
```

Then run `docker compose pull && docker compose up -d`.

### Rolling back

Every backend start runs `alembic upgrade head` before Tribu starts serving. An older image only knows the migrations it shipped with. If the database was already migrated by a newer version, the older backend cannot find the database's revision, stops at startup, and Tribu does not come up. Migrations also never run backwards on start.

So **do not roll back by changing image tags alone** when the newer version added migrations. That was the case for v2026-09-27, v2026-09-29, and v2026-09-30; the [Changelog](Changelog) lists the migrations per release. Changing only the tags is fine only when both versions have the same latest migration, for example going from v2026-09-27.1 back to v2026-09-27. If you are not sure, restore the backup.

To see which migration the database is on:

```bash
docker compose exec -T postgres \
  psql -U tribu -d tribu -t -A \
  -c "SELECT version_num FROM alembic_version"
```

Safe rollback with the backup taken before the update:

1. Stop the app: `docker compose stop backend frontend`.
2. Set both images back to the tags you ran before the update, so the newer backend does not migrate the restored database again.
3. Restore the pre-update backup into the database with the [Compose restore commands](Backup-&-Restore#compose-restore-commands). For an archive created in the app, first extract its dump with `tar -xzf tribu-backup-YYYY-MM-DD-HHMMSS.tar.gz database.dump`, then restore `database.dump`.
4. Start Tribu: `docker compose up -d`.
5. Check the version under **Manage your family → System** and sign in to verify the data.

Everything the family changed after the update is lost, because the database returns to the state of the backup. Alternatively, restore the archive through the setup wizard on a fresh stack running the older images. See [Backup & Restore](Backup-&-Restore).

## API documentation

The backend serves interactive API documentation at `/docs` (Swagger UI) and `/redoc` (ReDoc), with the schema at `/openapi.json`. These paths belong to the backend itself. The reference Compose file does not publish the backend, and the frontend does not forward these paths, so `https://tribu.example.com/docs` does not open them.

To read them without exposing the backend publicly:

1. Publish the backend on the server's loopback interface only, with the Compose override shown under [Reverse Proxy](#reverse-proxy) (`127.0.0.1:8000:8000`), and run `docker compose up -d`.
2. On the server itself, open `http://127.0.0.1:8000/docs`. From your own computer, open an SSH tunnel first:

   ```bash
   ssh -L 8000:127.0.0.1:8000 user@your-server
   ```

   Then open `http://localhost:8000/docs`, `http://localhost:8000/redoc`, or `http://localhost:8000/openapi.json` in your browser.
3. Close the tunnel when you are done. Remove the override if you do not use a split proxy setup.

Do not publish port 8000 on all interfaces or route `/docs` publicly. Requests through the documentation pages act with the permissions of whatever credentials you use, so prefer a short-lived token with only the scopes you need.

The raw schema also reaches the backend through the frontend's `/api` forwarding at `/api/openapi.json`. Opening `/api/docs` does not work, because the page then looks for `/openapi.json` at the site root.

## Server health

**Manage your family → System** (instance admin only) shows the running version, the backend's memory use against the container limit, and backend processes that stopped without shutting down in the last 7 days, for example after running out of memory.

Each backend process records a heartbeat every minute. A process that stops sending it without shutting down counts as a crash within about three minutes. After three crashes within an hour, the instance admin gets a notification (and a push message if push is enabled), at most every six hours. The backend log shows the cause:

```bash
docker compose logs backend
```

## Backend workers

With Valkey configured (`REDIS_URL`, as in the reference Compose file), the backend runs two worker processes, so Tribu keeps answering while a crashed worker is restarted:

- live shopping updates and request rate limits are shared through Valkey
- only one worker runs scheduled jobs such as reminders, backups, and calendar feed refreshes; if it stops, another takes over within seconds
- backup schedule changes reach the scheduling worker within about a minute

Without Valkey, one worker runs. Set `TRIBU_WORKERS` in the backend's environment to choose the number yourself. Each worker needs roughly 150 to 200 MB of memory, so `TRIBU_WORKERS=1` can help on very small machines.


## Troubleshooting

### Container won't start

Check logs for the failing service:

```bash
docker compose logs backend
docker compose logs frontend
docker compose logs postgres
```

Common causes:
- Missing `JWT_SECRET` or `POSTGRES_PASSWORD`: Compose refuses to start and names the missing variable
- Port 3000 already in use: change the frontend's host port in `docker-compose.yml` (e.g. `"8080:3000"`)
- The frontend waits until the backend reports healthy; check `docker compose ps` and the backend log if it never starts
- The backend log shows an Alembic error such as `Can't locate revision` after you switched to an older image: the database was migrated by a newer version. Go back to the newer image, or restore the pre-update backup as described in [Rolling back](#rolling-back)

### Database connection errors

```bash
# Check if PostgreSQL is running
docker compose ps postgres

# Test connection from the backend container
docker compose exec backend python -c "from app.database import engine; engine.connect()"
```

The backend waits for PostgreSQL on startup, but if the database takes too long to initialize (first run), restart the backend:

```bash
docker compose restart backend
```

### Cookies not working behind a reverse proxy

If you can log in but get redirected back to the login page:

1. Leave `SECURE_COOKIES` at its default `auto`, or remove an old `SECURE_COOKIES=false` line from `.env`.
2. Verify your reverse proxy forwards the `X-Forwarded-Proto` header (nginx: `proxy_set_header X-Forwarded-Proto $scheme;`).
3. Confirm your browser receives the cookie with the `Secure` flag over HTTPS (DevTools > Application > Cookies).
4. Open Tribu over HTTPS only. Once a cookie was set over HTTPS, the browser does not replace it over plain HTTP under the same address.

Local setups without TLS work with `auto` as well; `SECURE_COOKIES=false` is only needed if you want to force cookies without the `Secure` flag.

### Push notifications not working

- VAPID keys must be set in `.env` **and** the backend recreated with `docker compose up -d`; `docker compose restart` does not apply `.env` changes
- Push notifications require HTTPS, so they will not work over plain HTTP
- The user must explicitly enable push under **Settings → My account → Notifications**
- Check browser permissions (Settings > Site permissions > Notifications)
- Reminders at the wrong time usually mean `TZ` is not set; see [Reminder timing](#reminder-timing)

### Rate limiting

The backend applies rate limits to auth endpoints:

| Endpoint | Limit |
|----------|-------|
| `POST /auth/register` | 10 requests/minute |
| `POST /auth/login` | 20 requests/minute |
| `POST /auth/register-with-invite` | 10 requests/minute |

If you hit rate limits during testing, wait 60 seconds. With Valkey configured, the counters are shared by all backend workers and survive a backend restart; without Valkey, restarting the backend resets them.

### The backend restarts unexpectedly

Open **Manage your family → System** to see unexpected restarts and memory use, then check `docker compose logs backend`. A backend that runs out of memory is stopped by Docker; raise the container's memory limit or reduce `TRIBU_WORKERS`. See [Server health](#server-health).


## Production checklist

- [ ] `JWT_SECRET` and `POSTGRES_PASSWORD` are unique and stored outside Git.
- [ ] `TZ` is set to the household's time zone.
- [ ] You chose `latest`, `stable`, or a pinned release tag on purpose, and both images use the same tag.
- [ ] Reverse proxy provides HTTPS and forwards `X-Forwarded-Proto`, so `SECURE_COOKIES=auto` marks cookies `Secure`.
- [ ] `/api`, `/ws`, `/dav`, and DAV well-known paths route correctly.
- [ ] Backups are enabled and one restore drill has been tested.
- [ ] `.env`, Compose overrides, reverse proxy config, TLS material, and backup mount config are covered by server backup.
- [ ] Push notifications are configured only if VAPID values are set and HTTPS works.
- [ ] SSO is tested before password login is disabled.

## Related guides

- [Getting Started](Getting-Started)
- [Settings and Administration](Settings-and-Administration)
- [Backup & Restore](Backup-&-Restore)
- [Troubleshooting](Troubleshooting)
- [Notifications and Push](Notifications-and-Push)
- [Home Assistant](Home-Assistant)
- [Webhooks](Webhooks)
- [AI Assistants (MCP)](AI-Assistants-%28MCP%29)
- [Shared Home Display](Shared-Home-Display)
