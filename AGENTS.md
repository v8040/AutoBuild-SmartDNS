# AGENTS.md

## Project

CI/CD-only repo. No source code. No local build, test, or lint commands

## Build

- Workflow: `.github/workflows/build.yml`
- Trigger: `workflow_dispatch` only (manual, no push/PR)
- Produces: 7-arch statically-linked SmartDNS binaries → Docker image + GitHub Release

## Dockerfile Contract

- Expects binaries at `bin/${TARGETARCH}/${TARGETVARIANT}/smartdns`
- Expects config at `etc/smartdns.conf`
- These are staged by the `Prepare Docker context` action

## Architecture Mapping (CI matrix → Docker platform)

| CI arch | Docker dir | Notes                   |
| ------- | ---------- | ----------------------- |
| x86_64  | bin/amd64  |                         |
| x86     | bin/386    |                         |
| aarch64 | bin/arm64  |                         |
| armel   | bin/arm/v5 |                         |
| armhf   | bin/arm/v7 |                         |
| mipsel  | —          | Release only, no Docker |
| mips    | —          | Release only, no Docker |

## Secrets

- `GITHUB_TOKEN` — used by `gh api` (GitHub API calls), release management, GHCR login
- `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` — Docker Hub push

## Runner

All tools are pre-installed on `ubuntu-latest`. No `apt-get` required

- GitHub API: `gh api --jq` (replaces `curl | jq`)
- Download/file ops: `curl`, `tar`, `git` (pre-installed)

## Upstream Dependencies

- SmartDNS: `pymumu/smartdns` (cloned at build time, latest HEAD)
- OpenSSL: `openssl/openssl` (latest 3.4+ release via `gh api`, statically compiled)
- Toolchain: Bootlin (musl, stable, auto-resolved latest)

## Jobs (build.yml)

| Job       | Needs   | Description                                                                                          |
| --------- | ------- | ---------------------------------------------------------------------------------------------------- |
| `Build`   | —       | Cross-compiles SmartDNS for all 7 architectures via matrix; uploads per-arch artifacts               |
| `Docker`  | `Build` | Downloads artifacts, stages `bin/` and `etc/`, builds & pushes multi-arch image to Docker Hub + GHCR |
| `Release` | `Build` | Fetches upstream SmartDNS release tag, creates/updates GitHub Release with 7 binary artifacts        |

## Custom Actions

- `.github/actions/init-runner` — sets runner timezone and NTP
- `.github/actions/prepare-sources` — fetches SmartDNS, OpenSSL and the Bootlin toolchain, and exports `OPENSSL_LATEST`, `CROSS_PREFIX` and `PATH`
- `.github/actions/prepare-docker-context` — stages binaries and config into the Docker build context
- `.github/actions/release` — Composite action wrapping `gh release` (create/edit/upload with retry, artifact replacement, `makeLatest`/`prerelease` support). Used by `Release` job

## Housekeeping

- `Clean up releases and runs` step (Release job): Uses `ophub/delete-releases-workflows@main` to auto-remove old releases (keeps 5 latest) and workflow runs (keeps 2 days)

## Repository conventions

- Keep `.gitignore` comment-free and whitelist-based: exact rules for fixed files, path patterns for grouped sources, and only repository runtime or build directories excluded at the end, with unlisted paths ignored by the leading `*` rule
- Keep root documentation to `README.md` for users in Chinese and `AGENTS.md` for agent and contributor rules in English; put extended reference in `docs/` only when needed, state each fact once and link instead of duplicating
- Run `tb code format`, `tb code style --fix` and `tb code lint` on changed files, then run the repository gates before committing
- Write commits in English Conventional Commits as `type(scope): subject` with optional scope, use `init: subject` for the initial commit, and keep every commit to one line with no body
- Never force push or rewrite remote history; local history rewrites require explicit user approval
