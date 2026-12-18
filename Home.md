# docs

The single source of truth for the cglc-main cluster: how it is built, how a change reaches production, and what to
do when something breaks. For the owner, for anyone invited to help, and for AI agents (every repo's `AGENTS.md`
points here).

| Start here | |
|---|---|
| [architecture.md](Architecture) | What runs where: nodes, network, storage, memory, high availability |
| [decisions.md](Decisions) | Why it is built this way |
| [delivery.md](Delivery) | From a commit to production: releases, Renovate, deploys, automatic revert |
| [security.md](Security) | What updates itself, what waits for a person |
| [onboarding.md](Onboarding) | Inviting someone: accounts, the mesh, kubectl |
| [access.md](Access) | Who can do what (owner, developer), GitHub environments, offboarding |
| [operations/incident.md](Runbook:-Incident) | Something broke: revert, who stops Flux, where to look, break-glass |

| Contracts (what an app needs from the cluster) | |
|---|---|
| [contracts/auth.md](Contract:-Auth) | The SSO (cglc-main/auth) |
| [contracts/site.md](Contract:-Site) | bulbashenko.com (cglc-main/bulbashenko.com) |
| [contracts/adding-a-service.md](Adding-a-Service) | Checklist for a new service |

| Services | Runbooks |
|---|---|
| [services/auth.md](Service:-Auth) | [operations/initial-release.md](Runbook:-Initial-Release) — building everything from nothing |
| [services/site.md](Service:-Site) | [operations/rebuild-node.md](Runbook:-Rebuild-Node) |
| [services/headscale.md](Service:-Headscale) | [operations/lost-node.md](Runbook:-Lost-Node) |
| [services/stalwart.md](Service:-Stalwart) | [operations/restore.md](Runbook:-Restore) — Postgres, Headscale, files, mail, etcd |
| [services/nextcloud.md](Service:-Nextcloud) | [operations/secrets.md](Runbook:-Secrets) — editing and rotating secrets |
| [services/monitoring.md](Service:-Monitoring) | [operations/storage-box.md](Runbook:-Storage-Box) |
| | [operations/r2-guard.md](Runbook:-R2-Guard) — the cap on R2's bill; switching R2 off |

## Repositories

| Repository | What it holds |
|---|---|
| [infra](https://github.com/cglc-main/infra) | OpenTofu (`tofu/`, `hosts/`), Flux (`clusters/prod/`, `components/`) and the R2 guard (`cloudflare/r2-guard/`) |
| [.github](https://github.com/cglc-main/.github) | Renovate policy, reusable workflows (release, PR titles), the Renovate runner, rulesets as code, `CONTRIBUTING.md` and the PR template for every repository |
| [auth](https://github.com/cglc-main/auth) | Single sign-on (Ory) |
| [bulbashenko.com](https://github.com/cglc-main/bulbashenko.com) | The site |
| docs | This |

A change to any of them that changes how things work changes the page here in the same pull request.
