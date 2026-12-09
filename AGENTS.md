# AGENTS.md — Media Stack

Guidance for AI agents working in this repository.

## What this repo is

A fully parameterized Docker Compose deployment of a media stack (qBittorrent +
port-sync sidecar behind Gluetun VPN, Prowlarr, Sonarr, Radarr, seerr,
FlareSolverr), fronted by an externally-managed Traefik. Designed so any user
can adopt it by supplying values in a `.env` file only — no edits to
`docker-compose.yaml` or `Jenkinsfile` should be necessary.

## The golden rule

**Never hardcode environment-specific values** (hostnames, domains, paths,
UIDs/GIDs, timezone, network names, credentials, cert resolver names) in
`docker-compose.yaml`, `Jenkinsfile`, or docs examples that get committed.
Everything environment-specific must flow from `.env` via `${VAR}` or
`${VAR:-default}` interpolation:

- Truly required values (hostnames, port-sync credentials) use hard-fail
  syntax: `${VAR:?Set VAR in .env}` — do not weaken these to blank defaults.
- Sensible values use defaults: `${PUID:-1000}`, `${TZ:-Etc/UTC}`,
  `${BASE_ETC:-/etc}`, `${TRAEFIK_NETWORK:-proxy}`,
  `${TRAEFIK_CERT_RESOLVER:-cloudflare}`, `${GLUETUN_CONTAINER:-gluetun}`.
- When you add a service or variable, document it in `.env.example` in the
  same commit.

## Files

| File | Purpose |
| :--- | :--- |
| `docker-compose.yaml` | Service definitions — all env-specific bits templated |
| `.env.example` | Canonical list of every variable + defaults; keep in sync |
| `.env` | User's real values — **gitignored, never commit** |
| `Jenkinsfile` | CI deploy via `tosinlab-jenkinslib`: `checkoutRepo` → `composeDeploy(envFile: qbittorrent-env-file, preDeploy: '''<host-path staging>''')` — sources the injected `.env`, provisions `${BASE_ETC}/<service>/config` with `PUID:PGID`, then `pull` + `up -d --force-recreate`; `pipelineDefaults` cleanup + Pumble alert |
| `README.md` | User-facing docs |

## Jenkinsfile gotchas

1. **The `qbittorrent-env-file` Jenkins file credential must hold the full
   variable set from `.env.example`** (hostnames, paths, identity, creds) —
   historically it only held the `QBT_*`/`GTN_*` credentials, and the `:?`
   required vars in compose will fail the deploy without the rest.
2. The deploy body is passed to the library as `preDeploy: '''...'''` — a Groovy
   triple-quoted **single**-quoted string. Bare `${BASE_ETC:-/etc}` is correct and
   expands in the shell; writing `\${...}` is a bug (the literal `\$` reaches bash
   and kills the expansion). Never use interpolated `sh """` — the old GString
   `\$`-escaping dance is gone; values cross into shell only via the sourced
   `.env` and `withEnv`.
3. **Pipeline = shared library.** `Jenkinsfile` opens with
   `@Library('tosinlab-jenkinslib') _` and composes library steps only
   (`checkoutRepo`/`composeDeploy`/`pipelineDefaults`); no inlined deploy,
   credential, cleanup, or alert code. Missing capability → change the library
   (`~/Projects/jenkins-shared-library`; contract change).
4. **Docs move with the code, same change set.** Any change to compose vars,
   defaults, pipeline behaviour, or credentials updates `README.md` **and this
   `AGENTS.md`** in the same change set, before handoff.

## External prerequisites (not managed by this repo)

- A running `gluetun` container (name configurable via `GLUETUN_CONTAINER`);
  qBittorrent and the port-sync sidecar join its network namespace.
- A pre-existing external Docker network for Traefik (name via
  `TRAEFIK_NETWORK`, default `proxy`). Never make this network
  project-scoped.
- DNS for the four `*_HOST` FQDNs pointing at the Traefik host.

## Verifying changes

Always validate after editing, with a throwaway env file (do **not** use a
real `.env`):

```bash
docker compose --env-file .env.example config --quiet
```

This parses the YAML, resolves every interpolation, and fails on unset
required (`:?`) variables. Do not run `up`/deploy — this deploys to real
infrastructure.

## Safety

- Never print, commit, or echo values from a real `.env`; only
  `.env.example` is safe to touch.
- Jenkins deploys to live infrastructure; do not trigger builds.
- Don't change external network names, Jenkins credential IDs
  (`qbittorrent-env-file`, `jenkins-job-webhook-url`, `github-access-token`),
  or `COMPOSE_PROJECT_NAME` without explicit instruction — they're wired into
  the server.
