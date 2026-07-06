# tasktracker — self-host / deploy

**tasktracker** is a self-hosted, agent-first unified **task + knowledge** system: one
centralized source of truth that AI agents (e.g. Claude Code on several machines) and humans
share. Tasks are an ephemeral state machine with atomic claim + lease; knowledge is immutable,
append-only notes/ADRs linked to tasks. Interfaces: a remote **MCP** server (primary, for
agents) and a responsive React web UI (secondary, for humans, works on desktop and phone).

This repository is the **deployment guide only** — the application source is proprietary and
closed. You do not need a source checkout to run it: the app ships as a prebuilt container
image and TLS is automatic (Caddy).

## What to pull from where

| Artifact | Where | Notes |
| --- | --- | --- |
| App image | `ghcr.io/ekuznetski/tasktracker:latest` | Private — request read access (below) |
| Deploy guide | [`DEPLOY.md`](./DEPLOY.md) | Agent-runnable, zero decisions, top to bottom |

The image is **private**. Before you can `docker pull` it, the maintainer must grant your
GitHub account read access to the package, and you mint a GitHub token with `read:packages`
(both steps are spelled out in `DEPLOY.md`). To request access, open an issue here or contact
the maintainer (`@ekuznetski`).

## Deploy

Follow **[`DEPLOY.md`](./DEPLOY.md)** top to bottom. You only supply three values:

| Placeholder | Meaning |
| --- | --- |
| `DOMAIN` | DNS A-record already pointing at your Linux server (ports 80/443 open) |
| `ADMIN_EMAIL` | The account that becomes admin on first sign-in |
| `GHCR_TOKEN` | GitHub token (classic) with `read:packages` only |

**One instance hosts many projects** — deploy once, create projects inside it. Updates:
`docker compose pull app && docker compose up -d app`.

## License

Proprietary. All rights reserved. Deployment/use is by maintainer grant (pilot). The deploy
instructions in this repo are public so a self-hosting agent can run the published image; they
do not license the software itself.
