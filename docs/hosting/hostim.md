# Deploying Sure on Hostim.dev

[Hostim.dev](https://hostim.dev) is a managed container-hosting platform that runs
Sure with a managed PostgreSQL database, managed Redis, persistent storage, and
automatic HTTPS — no server to provision or maintain.

## One-click template

Sure is available as a one-click template. It provisions the Rails web server, the
Sidekiq background worker, PostgreSQL, and Redis for you, and generates
`SECRET_KEY_BASE` automatically.

1. Open the [Sure template](https://console.hostim.dev/dashboard?preview=1&modal=1&template=sure).
2. Choose a resource plan.
3. Click **Deploy**.
4. Open the generated domain and create your first account.

A full walkthrough is in the [Hostim.dev Sure guide](https://hostim.dev/docs/templates/sure).

## Manual setup

To configure the app yourself, create an app from the `ghcr.io/we-promise/sure:stable`
image and set the following environment variables:

| Variable | Value |
| --- | --- |
| `SECRET_KEY_BASE` | a long random hex string (keep it stable across restarts) |
| `DB_HOST` / `DB_PORT` | your PostgreSQL host and port |
| `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` | database credentials |
| `REDIS_URL` | `redis://<host>:<port>/1` |
| `SELF_HOSTED` | `true` |

Run the web server and a Sidekiq worker from the same image, both sharing the same
`SECRET_KEY_BASE`. Run `bin/rails db:prepare` before the web server starts so
migrations are applied — for example with a start command like
`sh -c "./bin/rails db:prepare && (bundle exec sidekiq &) && exec ./bin/rails server -b 0.0.0.0"`.

Mount a persistent volume at `/rails/storage`. Sure stores uploaded files (such as
imported statements) there via Active Storage's local disk service by default;
without a persistent volume they are lost when the container is replaced, while the
database still references them.

## Deploying a fork from Git (single app)

Use this when you run a fork with your own changes, so neither the template nor the
`ghcr.io/we-promise/sure` image contains your code. Hostim builds the image from the
repository's `Dockerfile`, so no GitHub Actions or container registry is needed.
Web and Sidekiq run in one app.

### 1. Create the data services

In the project, create a **Postgres** and a **Redis** resource first (for example
`sure-postgres` and `sure-redis`). Their connection details then appear under
**Environment Variables** when you create the app, and you reference them as
`$(VARIABLE_NAME)`. The variable names are built from the resource name, so check the
names shown in the form rather than copying the ones below.

### 2. Create the app

| Setting | Value |
| --- | --- |
| Deployment Type | Git (Source: GitHub, or Manual with the repo's HTTPS URL) |
| Repo and branch | your fork, `main` |
| Dockerfile Path | `Dockerfile` |
| Replicas | `1` (more would run migrations and scheduled jobs several times) |
| Plan | 1 GB works for light use; 2 GB gives headroom for imports and syncs |
| Volume | one volume mounted at `/rails/storage` |
| Command Override | `sh -c "./bin/rails db:prepare && (bundle exec sidekiq &) && exec ./bin/rails server -b 0.0.0.0"` |

The override has to run `db:prepare` itself: `bin/docker-entrypoint` only does so when
the container starts with exactly `./bin/rails server`.

### 3. Environment variables

```txt
SECRET_KEY_BASE=<openssl rand -hex 64>
ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY=<openssl rand -hex 32>
ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY=<openssl rand -hex 32>
ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT=<openssl rand -hex 32>
SELF_HOSTED=true
RAILS_ASSUME_SSL=true
DB_HOST=$(<postgres host variable>)
DB_PORT=$(<postgres port variable>)
POSTGRES_DB=$(<postgres database variable>)
POSTGRES_USER=$(<postgres user variable>)
POSTGRES_PASSWORD=$(<postgres password variable>)
REDIS_URL=redis://$(<redis host variable>):$(<redis port variable>)/$(<redis db variable>)
```

- Generate the four secrets once, before the first start, and store them in a password
  manager. Changing them later makes existing encrypted data unreadable; see
  [Encrypting sensitive data](docker.md#encrypting-sensitive-data).
- `RAILS_ASSUME_SSL=true` because Hostim terminates HTTPS and forwards plain HTTP.
- If the app cannot reach Redis, write `REDIS_URL` with the literal host and port
  instead of references.
- Password-reset emails need `APP_DOMAIN`, `EMAIL_SENDER` and the `SMTP_*` variables;
  see [Sending email](docker.md#sending-email-smtp).

### 4. First start

Open the generated domain, register the first account (it becomes the super admin), then
set sign-ups to **Closed** under Settings > Self-Hosting > Onboarding. In the app log you
should see `db:prepare` finish, Sidekiq start and Puma listen on port 3000.

### 5. Updating

Hostim does not redeploy when you push. After pushing to the branch, open the app and
click **Rebuild**. The Overview page shows the deployed commit, which should match
`git rev-parse --short origin/main`.

- Postgres and the volume are separate resources and are not touched by a rebuild.
- Pending migrations run on start through `db:prepare`.
- Take or verify a Postgres backup first. With one replica the app is briefly
  unavailable during the rebuild.

### Limits of the single-app setup

- Sidekiq runs in the background of the web container and nothing restarts it if it
  crashes: syncs and imports stop silently until the container restarts. Check the
  worker log (or Settings > Background jobs) from time to time. Two apps, one running
  `bundle exec sidekiq` as its Command Override with the same variables and volume,
  avoid this if Hostim lets them share the volume.
- The `backup` service from `compose.example.yml` does not apply here. Use Hostim's
  Postgres backups, and back up the `/rails/storage` volume if you store uploads there.
- The server runs in UTC, so its dates can read one day ahead of Mexico City or other
  western timezones in the evening. Set the display timezone per family under
  Settings > Preferences, not with a `TZ` variable.
