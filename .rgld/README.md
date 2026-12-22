# R-Gld fork of Uptime Kuma

Uptime Kuma's latest stable release with our changes, built and deployed automatically.

## Branches

- `master`: an exact mirror of upstream's `master` (the v3 beta in development), refreshed every night. Never commit to it.
- `main` (default): the latest stable upstream release (`2.x.y` tags) plus our changes. Changes go through pull requests on `main`.

Our files are named so they never conflict with upstream: `.github/workflows/rgld-*.yml` and `.rgld/`.

## Workflows

- **R-Gld: sync upstream** (`rgld-sync.yml`), every night at 03:17 UTC, or by hand:
  1. mirrors upstream `master`;
  2. merges a new stable release into `main` (merged by GitHub, so signed), which builds and deploys it. When it conflicts with our changes, the run fails and its summary lists the files: merge it by hand;
  3. keeps upstream's own workflows disabled (releases, issue bots, nightly builds).
- **R-Gld: build and deploy** (`rgld-build-deploy.yml`), on every push to `main`, or by hand: builds the frontend and the `release` image, pushes `ghcr.io/r-gld/uptime-kuma:<version>-rgld.<run>` and `latest`, then deploys it over SSH.

## Settings

| Kind | Name | Value |
|---|---|---|
| Secret | `SYNC_TOKEN` | Fine-grained token, this repository only: **Contents** and **Workflows** read and write |
| Variable | `DEPLOY_HOST`, `DEPLOY_USER` | The server; deployment is skipped while `DEPLOY_HOST` is unset |
| Variable | `DEPLOY_PORT`, `DEPLOY_DIR` | Default `22`, `/opt/uptime-kuma` |
| Secret | `DEPLOY_SSH_KEY` | A private key used for deploying only |
| Secret | `DEPLOY_KNOWN_HOSTS` | `ssh-keyscan -p <port> <host>` |

The deploy job uses the `production` environment: protect it (required reviewers) to approve each deployment.

## Server

`compose.yml` here goes to `DEPLOY_DIR`. The image is private unless the GHCR package is made public; otherwise `docker login ghcr.io` there with a token allowed to read packages.

## Following v3

Once v3 is stable: change `RELEASES` in `rgld-sync.yml` to `^3\.[0-9]+\.[0-9]+$`, merge the first v3 release into `main` by hand (the Dockerfile's base images change), and check the build.
