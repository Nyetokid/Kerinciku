# Deploying Jelajah Kerinci

This repository ships the children's game and its [anonymous counter](telemetry.md).
A push to `main` runs CI. It does not publish a release, update production or replace
the demo on [staging](#staging). The [3D benchmark](../game/README.md) is a separate
build and is not part of the release archive.

## Releasing

Release only when the maintainer requests it. The workflows in `.github/workflows/`
are the source for build and deployment steps.

1. Check the latest `main` CI run and the latest published version. Choose a patch
   for a fix or a change players will not notice, a minor version for a visible change.
2. Tag the checked revision on up-to-date `main`, substituting the chosen version:

   ```sh
   git switch main && git pull --ff-only
   git tag -a vX.Y.Z -m "Jelajah Kerinci X.Y.Z"
   git push origin vX.Y.Z
   ```

3. [Release](../.github/workflows/release.yml) validates the tag and its presence on
   `main`, runs the checks and creates a **draft** with `kerinciku-site-X.Y.Z.tar.gz`,
   `kerinciku-collector-X.Y.Z.tar.gz` and `SHA256SUMS`. A draft is not a deployment.
4. Review the files. Write the release notes in Indonesian for players and parents,
   keep the full changelog link, then publish. GitHub Releases is the changelog.
5. Check the [Deploy](../.github/workflows/deploy.yml) run. Verify from outside that
   [the live version](https://kerinciku.web.id/js/version.js) matches the published
   version and commit. Do not treat a completed build as a successful deploy.

`package.json` stays at `0.0.0`. A release build carries `X.Y.Z+<sha7>`, a non-release
CI build `0.0.0-dev+<sha7>` and an unlabelled local build `dev`. `scripts/build.mjs`
stamps `js/version.js` and the release worker.

## What a deploy does

The production job accepts a published version tag, not a branch or draft. It downloads
the published files rather than rebuilding them, checks the hashes and tag, and verifies
that both archives contain the expected files. Old releases without the collector
archive cannot be redeployed by this workflow.

The job uploads the site and collector to fresh `releases/<UTC time>-<sha7>/` folders.
`deploy/remote.sh` checks completeness, switches the collector's `current` link and
waits for the new release to report healthy. The collector detects the link change
and systemd restarts it. If it fails to come up, the old collector is restored and the
site is not switched. Otherwise the site switches atomically, the old targets become
`previous`, and the newest five releases plus the active and previous ones are kept.

The smoke test checks the page, static assets, labels, security policy, beacon and
protected statistics. A failed smoke test triggers rollback and fails the job.

## Repository secrets and variables

Production uses `DEPLOY_SSH_KEY`, `DEPLOY_KNOWN_HOSTS` and `DEPLOY_HOST` as secrets.
The workflow reads `DEPLOY_USER`, `DEPLOY_PORT`, `DEPLOY_PATH` and `DEPLOY_ENABLED`
from settings. The `production` environment is for release tags only. The workflow
validates the settings before upload. Never include real settings, credentials or
server details in issues, logs or commits.

## Rollback

To redeploy a compatible previous published release through Actions:

```sh
gh workflow run deploy.yml --ref vX.Y.Z
```

Check the run and the live version again. Fix the problem on `main` and release a
new version; do not rewrite a published tag. An application rollback does not restore
a database or a player's local data.

## Staging

[dev.kerinciku.web.id](https://dev.kerinciku.web.id/) serves a separate browser demo.
It opens at `/` without a visitor login. `/#uji` is its measurement mode. The site
is marked `noindex`, which is not access control. Its `version.txt` identifies the
served build. Neither the site nor its version comes from this repository's `game/`.

The workflow named [Staging](../.github/workflows/staging.yml) here is retained for
the earlier benchmark. Its build can still run, but its deploy job is disabled.
**Keep `STAGING_ENABLED=false` in this repository.** Do not use that workflow to
publish or roll back the current demo. Use `npm run game:build` and
`npm run game:preview` for a local benchmark. The production release flow is independent.

## Changing the server config

Releases do not install nginx rules or systemd units. `deploy/nginx/` contains
reference includes, not full virtual hosts. Its roots and password file are example
paths. The site rules belong in their respective HTTPS server blocks, the rate limit
zones at HTTP level. `scripts/site.mjs` and `npm run check` check policy consistency;
CI tests the includes with `nginx -t`. Neither check changes a running server.

Coordinate changes to the deployment script, remote commands, service, security
policy or headers with the operator **before** changing the deployment contract.
Use a separate, reviewed installation with a dated backup and configuration validation
before reload. Do not install a reference file verbatim over a live virtual host.

## Offline updates

The production service worker and page must revalidate. A release changes the worker
label and file inventory. The browser prepares the new cache, then the game can reload
on the title screen or map, not midway through a mini-game. A new server version does
not prove that an already open tab has switched. Preserve existing saves and test an
upgrade from an installed build. The current production worker removes other caches
on its origin; keep the staging demo on its own origin.
