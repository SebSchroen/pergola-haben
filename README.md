# pergola-haben

Deployment of [Haben](https://github.com/Speicherstadt/haben) (German
accounting / bookkeeping app) on [Pergola](https://pergola.cloud).

The original repo ships a `compose.yml` that orchestrates prebuilt Docker Hub
images (`tristanteu/haben`, `tristanteu/haben-db`) behind a Caddy reverse
proxy with a restic backup sidecar. On Pergola the platform handles TLS and
ingress, so Caddy is dropped; this repo adds a `pergola.yaml` manifest that
maps the same stack onto Pergola components.

## Architecture

```
                     https://app-haben-dev.apps.pergola.cloud
                                   │
                          Pergola ingress (TLS)
                                   │
              ┌────────────────────┴───────────────────┐
              │ app  (tristanteu/haben:latest)         │
              │  :3000  · OIDC SSO (Pocket-ID)         │
              │  storage: belege, eric, eric-log       │
              └────────────────────┬───────────────────┘
                                   │ DATABASE_URL → db:5432
              ┌────────────────────┴───────────────────┐
              │ db   (tristanteu/haben-db:latest)      │
              │  :5432  · PostgreSQL 19                │
              │  storage: pgdata                       │
              └────────────────────────────────────────┘
```

Two components, no Caddy:

- **`app`** — the Haben web app on port 3000, exposed via a Pergola ingress.
  Persistent volumes for `belege` (document storage), `eric`, and `eric-log`
  (ELSTER / ERiC, unused for now but mounted so it can be enabled later
  without a migration).
- **`db`** — PostgreSQL with the haben-db auto-upgrade image, persistent
  `pgdata` volume.

The backup component from `compose.yml` is intentionally omitted for now; it
can be added later as a scheduled job.

## Configuration

All secrets and environment values live in Pergola **config-data** on the
stage, never in the repo. The manifest binds them via `config-ref`:

| Key | Purpose |
|---|---|
| `DB_PASSWORD` | PostgreSQL password (used by both `app` and `db`) |
| `AUTH_SECRET` | Better-auth session secret |
| `ENCRYPTION_KEY` | Haben data-encryption key |
| `BETTER_AUTH_URL` | Public app URL (the ingress host) |
| `OIDC_ONLY` | `true` — SSO-only mode |
| `OIDC_ISSUER` | OIDC issuer URL (Pocket-ID) |
| `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET` | OIDC client credentials |
| `OIDC_DISPLAY_NAME` | Label shown on the login button |
| `OIDC_GROUPS_CLAIM` | Claim name carrying group names (`groups`) |
| `OIDC_SCOPES` | `openid profile email groups` |
| `OIDC_GROUP_INHABER` | Group name mapping to the *Inhaber* role |
| `OIDC_GROUP_STEUERBERATUNG` | Group name mapping to the *Steuerberatung* role |

`DATABASE_URL` is assembled at runtime from the `db` component-ref and the
`DB_PASSWORD` config-ref:

```yaml
- name: DB_HOST
  component-ref: db
- name: DB_PASSWORD
  config-ref: DB_PASSWORD
- name: DATABASE_URL
  value: postgres://haben:$(DB_PASSWORD)@$(DB_HOST):5432/haben
```

The order matters: the referenced vars must appear before the `$(...)`
interpolation — see the gotchas below.

## OIDC / SSO with Pocket-ID

SSO is provided by a Pocket-ID instance on the same Pergola account. Setup
in the Pocket-ID admin UI:

1. **Create two user groups** (Administration → User Groups) whose **names**
   match the values of `OIDC_GROUP_INHABER` and `OIDC_GROUP_STEUERBERATUNG`.
   Pocket-ID exposes the group *name* (not the friendly display name) in the
   `groups` claim.
2. **Assign users** to those groups.
3. **Create an OIDC client** for Haben (Administration → OIDC Clients) with
   redirect URL `https://app-haben-dev.apps.pergola.cloud/api/auth/callback/oidc`.
4. On the client's **Access** tab, select *Selected user groups* and tick the
   two groups.
5. The app requests the `groups` scope, so Pocket-ID includes the `groups`
   claim in the ID token and userinfo response.

## Deploy workflow

```sh
# Validate, commit and push a manifest change
pergola validate manifest pergola.yaml
git add pergola.yaml && git commit -m "..." && git push origin main

# Build (prebuilt images, so this is fast)
pergola push build -p haben --branch main
pergola list build -p haben          # wait for status "succeeded"

# Release to dev
pergola push release -p haben -s dev -b main_bN -c default
pergola list component -p haben -s dev
```

Config-data changes (e.g. rotating a secret) take effect on the next release:

```sh
set -a; source .env; set +a
pergola add config-data default -p haben -s dev --env "KEY=$VALUE"
pergola push release -p haben -s dev -c default   # reuse last build
```

## Gotchas learned during bring-up

- **`$(...)` interpolation needs ordered env vars.** A `value` that
  references `$(OTHER_VAR)` only resolves if `OTHER_VAR` is declared
  *earlier* in the same component's `env` list. Putting `DATABASE_URL` before
  `DB_HOST` / `DB_PASSWORD` produced the literal string `$(DB_HOST)` and a
  DNS crash.
- **Every `config-ref` must be backed by config-data.** The release
  validator rejects unfulfilled `config-ref` keys, even with an empty
  `value` fallback. Don't declare env entries whose config-data you can't
  set — drop them from the manifest until they have real values.
- **Pergola rejects blank config-data values.** Keys that are empty in
  `.env` can't be pushed; omit them entirely until they have a value.
- **No `--when-ready` on this CLI version.** `pergola push build` returns
  immediately; poll `pergola list build` for `succeeded` before releasing.
- **Caddy is not needed.** Pergola's ingress terminates TLS and forwards to
  the app port; keep Caddy only if you need its request-body or header
  rules (the original `compose.yml` set `max_size 250MB` for uploads — if
  large uploads fail on Pergola, raise that via the platform or an
  intermediary, not Caddy).

## Not yet enabled

- [ ] Backup component (restic, scheduled)
- [ ] ELSTER / ERiC tax submission
- [ ] Enable Banking / FinTS account fetching
- [ ] AI extraction (`ANTHROPIC_API_KEY` / `EXTRACTION_*`)
