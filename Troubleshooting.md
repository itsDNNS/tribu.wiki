# Troubleshooting

Use this page as the first stop when Tribu does not behave as expected.

## Before asking for help

Collect these details and redact private values:

- install method: Docker Compose, Portainer, Dockge, Dockhand, or other
- Tribu version or release tag
- reverse proxy: Caddy, Nginx, Traefik, or none
- whether frontend, backend, PostgreSQL, and Valkey containers are running
- browser and device for UI problems
- logs with secrets removed

Never share tokens, passwords, private URLs, real family data, webhook IDs, VAPID keys, JWT secrets, database URLs, or screenshots containing credentials.

## First checks

```bash
docker compose ps
docker compose logs backend
docker compose logs frontend
docker compose logs postgres
```

Expected baseline:

- backend is running and healthy on port 8000 inside the stack
- frontend is running on port 3000 and is the only service the reference Compose file publishes
- PostgreSQL is internal only
- Valkey is internal only
- reverse proxy routes public traffic to the correct services
- backend and frontend use the same image tag

Instance admins can also check **Manage your family → System** for the running version, memory use, and unexpected restarts.

## Install and container startup

### Backend exits immediately

Common causes:

- missing `JWT_SECRET`
- missing `POSTGRES_PASSWORD`
- invalid `DATABASE_URL`
- PostgreSQL not ready during first initialization

Try:

```bash
docker compose logs backend
docker compose restart backend
```

### Frontend does not start

The frontend waits until the backend reports healthy. Check `docker compose ps` and the backend log first.

### Backend restarts again and again

- Open **Manage your family → System** to see unexpected restarts and memory use.
- Check `docker compose logs backend` for the cause, for example running out of memory.
- Raise the container's memory limit, or reduce the number of workers with `TRIBU_WORKERS`. See [Self-Hosting: Backend workers](Self-Hosting#backend-workers).

### Frontend opens but API calls fail

- Confirm `/api/*` reaches the backend.
- If proxying through the frontend, confirm the frontend can reach the backend.
- Check browser DevTools network errors.

## Login and cookies

If login succeeds but you return to the login page:

1. Keep `SECURE_COOKIES` at its default `auto` (remove an old `SECURE_COOKIES=false` line).
2. Confirm your proxy forwards `X-Forwarded-Proto`.
3. Confirm the browser receives the cookie with the expected flags.
4. Use HTTPS only; a cookie set over HTTPS is not replaced over plain HTTP under the same address.

### Too many wrong passwords

After 3 wrong passwords for an email, sign-in asks you to wait before the next try: 1 second, then 2, 4 and so on up to 5 minutes. Wait and try again; a right password clears the count. Passwords set before v2026-11-24 keep working, new ones need at least 12 characters.

### Forgot the admin password

A family admin can reset a member's password under **Manage your family → Members**. If the only admin forgot their own, run this on the server and type a temporary password when asked:

```bash
docker exec -it tribu-backend python -m app.reset_password <email>
```

`tribu-backend` is the container name from the default Compose file; `docker ps` shows yours. The account is signed out everywhere and must choose a new password at the next sign-in. After you replace the temporary password, Tribu takes you back to the sign-in screen. Sign in with the new password you just chose.

## Reverse proxy paths

These paths matter:

| Path | Target |
|------|--------|
| `/api/*` | backend, usually with `/api` stripped if proxying directly |
| `/ws/*` | backend with WebSocket upgrade headers |
| `/dav` and `/dav/*` | backend |
| `/.well-known/caldav` | backend |
| `/.well-known/carddav` | backend |
| `/auth/oidc/*` | frontend, which forwards to backend |
| `/display/image.png` | frontend, which renders the e-ink picture |
| everything else | frontend |

Sending everything to the frontend also works: it forwards `/api/*`, `/ws/shopping/*`, `/dav*`, the DAV well-known paths, and `/auth/oidc/*` to the backend. See [Self-Hosting: Reverse Proxy](Self-Hosting#reverse-proxy).

## Something looks different after an update

In September 2026, Tribu replaced the dashboard with **Today** and reorganised navigation into **Today**, **Plan**, **Lists**, and **Family**. Settings and admin moved behind your avatar. See [Today and Navigation](Today-and-Navigation) and [Settings and Administration](Settings-and-Administration).

If an area is missing for everyone, a family admin may have switched it off under **Settings → Family → Areas**.

## Phone sync

If DAV sync fails:

- use the URL from **Settings → My account → Phone sync**
- use your Tribu email as username
- use a Personal Access Token as password
- confirm token scopes; task sync needs a literal `tasks:read` or `tasks:write` scope
- verify `/dav` and well-known DAV paths in the reverse proxy
- if a client seems stale, force one full resync in the client

## Push notifications

If browser push fails:

- set all three VAPID variables
- recreate the backend with `docker compose up -d` after changing them (`docker compose restart` does not apply `.env` changes)
- use HTTPS
- check browser notification permissions
- run push diagnostics in **Settings → My account → Notifications**
- on iOS, use the installed Home Screen app on supported versions

If reminders arrive at the wrong time, set `TZ` for the backend. If they arrive late on Android, see [Notifications and Push: Reminders arrive late on Android](Notifications-and-Push#reminders-arrive-late-on-android).

## Offline check-offs

A shopping check-off or finished task showing **Waiting for network** is sent once the connection returns, as long as Tribu stays open. A task deleted offline also waits, without that marker. Other changes need a connection. If a task or product is back after you closed or reloaded Tribu while offline, repeat the action. See [Install Tribu as an App: Offline behavior](Install-Tribu-as-a-PWA#offline-behavior).

## Shared Home Display

If display mode fails:

- create a new pairing link under **Manage your family → Displays**
- open the pairing link on the display device once
- confirm the token is removed from the URL after first load
- do not expect a normal user session to authenticate `/display`
- if removed, pair the display again
- if the screen says Tribu is not answering or reports a server error, check the server; the display retries every 15 seconds and keeps its last data
- if the weather card is empty, choose a place under **Weather on displays**

## Home Assistant and webhooks

If Home Assistant cannot reach Tribu:

- confirm the Home Assistant container/host can resolve and reach the Tribu URL
- use `!secret` values instead of raw tokens in YAML
- check Home Assistant automation traces
- use Tribu's webhook test button before adding real automations

## Backups and restores

If backup creation fails:

- check backend logs
- confirm the `/backups` mount is writable by the backend container
- check disk space

If restore fails:

- confirm the archive is a Tribu backup archive
- for setup wizard restore, set `SETUP_RESTORE_TOKEN` and enter the same value; restore is refused without it, and only works before any user exists
- use a fresh stack when testing restore drills
- keep `.env`, Compose overrides, reverse proxy config, and TLS material in your normal server backup

If the backend does not start after switching to an older image, the database was migrated by a newer version. See [Self-Hosting: Rolling back](Self-Hosting#rolling-back).

## Where to ask

- Setup help: [Discussions Q&A](https://github.com/itsDNNS/tribu/discussions/categories/q-a)
- Ideas: [Discussions Ideas](https://github.com/itsDNNS/tribu/discussions/categories/ideas)
- Show your setup: [Discussions Show and tell](https://github.com/itsDNNS/tribu/discussions/categories/show-and-tell)
- Reproducible bugs: [Issues](https://github.com/itsDNNS/tribu/issues)
- Security: [Security Policy](https://github.com/itsDNNS/tribu/blob/main/SECURITY.md)
