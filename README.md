# rumahl update bot

Deployment units and bootstrap for the rumahl app update bot. The bot checks
upstream releases for the apps in `rumahl/apps`. The app catalog, release
scripts and `upstream.json` remain in the apps repository; this repository owns
the deployment configuration.

There are two modes:

1. **Dispatch mode (recommended).** The update host detects a new upstream
   release, runs the compatibility gate and sends a `repository_dispatch` to
   `rumahl/apps`. GitHub Actions resolves the exact version and digest, signs
   the package and catalog, validates and pushes. **No signing key is stored on
   the update host.**
2. **Direct publish mode.** The update host also signs and pushes the release.
   This keeps the whole release independent of GitHub Actions, but the signing
   keys live on the update host.

The rest of this file uses dispatch mode unless it says otherwise. The dispatch
timer checks upstream releases every 5 minutes. With `CATALOG_GITHUB_TOKEN`
set on store.rumahl.com, the storefront sees the new catalog within about a
minute of the push; without it the raw CDN can add five minutes.

## What it updates

`upstream.json` decides which apps are checked and how their release tag maps to
the image tag. The default configuration covers Home Assistant, Immich,
AdGuard Home, Nextcloud, Nginx Proxy Manager, Hermes Agent, Ollama, Open WebUI,
Paperless-ngx, Tailscale, Mealie, Actual Budget, FreshRSS, linkding and
Jellyfin. It also covers the standalone services PostgreSQL and Valkey.

Pi-hole is deliberately disabled: its app version (`6.6.0`) and Docker image tag
(`2026.11.0`) use different release trains. Update that listing manually.

`allowMajor: false` keeps the current major line. Patches and minor releases in
that line continue automatically; a new major is logged as needing review and
is not published. The same applies to service packages such as PostgreSQL and
Valkey.

### Services

Standalone service packages use the same `upstream.json` entry as an app. The
image mapping key is the service id from the manifest (`postgres`, `cache`),
not the package id:

```json
"service.postgresql": {
  "source": {
    "type": "docker-tag",
    "repository": "docker.io/library/postgres",
    "tagPattern": "^\\d+\\.\\d+$",
    "versionSuffix": ".0"
  },
  "images": {
    "postgres": {"repository": "docker.io/library/postgres", "tag": "{major}.{minor}"}
  },
  "allowMajor": false,
  "lines": ["17", "18", "19"]
}
```

`lines` lists the majors that stay available side by side. The updater
publishes the newest release of every line and the history inside those lines;
the recommended version stays on the current major. A new line is added by
extending `lines` and declaring it in `lineInfo` in the listing. A new service
package becomes automatic by adding its source and image mapping here. The
workflow signs the service manifest and publishes it like any app; no separate
service release process is needed.

The service package version is also the provider version. A consumer app can
declare `minVersion` or `fixedVersion` in its runtime service; the OS keeps
service majors side by side and selects a compatible provider. See the app
package docs for the manifest fields.

### Release history

The workflow runs the updater with `--history`. It publishes every stable
upstream release since `historySince` (default `2026-08-01`) that has no signed
package yet, so the store's version history has no gaps. Releases whose image
tag no longer exists are skipped with a warning; the newest release still fails
loudly.

Seed or repair the history once with:

```sh
cd /srv/rumahl/apps
sudo -u rumahl env $(grep -v '^#' /etc/rumahl/update-bot-dispatch.env | xargs) \
  node scripts/auto-update.mjs --backfill
```

`--backfill` dispatches every app that is missing a release. It does not
download images or sign anything itself.

Apps can keep several maintained lines and channels at the same time. The
catalog derives them from `releaseMeta` and `lineInfo` in each listing; rumahl
OS follows the installed line for automatic updates and treats a move to
another line as a major upgrade. See the catalog docs for the exact fields.

## Compatibility gate

An upstream release is not published just because the image tag resolves. Before
a release is signed, the updater runs `scripts/check-compatibility.mjs` against
the new manifest:

- the image index must contain every platform in
  `RUMAHL_REQUIRED_PLATFORMS` (`linux/amd64` and `linux/arm64` by default);
- the image config must be Linux and match the requested architecture;
- the image must have an entrypoint or command, unless the manifest supplies
  one;
- the endpoint port and declared volumes are compared with the image config;
- the manifest must fit the runtime features declared in `RUMAHL_OS_FEATURES`.

`RUMAHL_OS_FEATURES=container,container-services` matches the multi-service
container stack runtime. `container-services` is the feature added on
`feat/app-runtime-external` (commit `510dfaf` or later). If the device still
runs a single-container-only image, set `RUMAHL_OS_FEATURES=container`; the
updater will then block stack updates instead of publishing an install that
cannot start.

A blocked release writes `compatibility-report.json` and is not dispatched,
signed or pushed. Other apps can still update. Run the check alone with:

```sh
node scripts/check-compatibility.mjs
node scripts/check-compatibility.mjs --app io.home-assistant.app --strict
RUMAHL_OS_FEATURES=container node scripts/check-compatibility.mjs
```

This is a static gate. For a major upgrade, still install the package on a test
rumahl OS device before treating it as production-ready; a running container
can fail for reasons that no registry inspection sees.

## Recommended: dispatch mode

The update host needs:

- Node.js 22.14 or newer
- `git` and `tar`
- a checkout at `/srv/rumahl/apps`
- a fine-grained token or GitHub App installation token with **Contents:
  write** on `rumahl/apps` (for `repository_dispatch`)
- network access to GitHub, Docker Hub and GHCR

To create the token: GitHub → Settings → Developer settings → Personal access
tokens → Fine-grained tokens → repository access only `rumahl/apps` →
**Contents: Read and write**. A 90-day expiry is enough.

It does **not** need the package-signing key or the catalog-signing key. The
`Upstream release` workflow uses the repository secrets
`CURATED_SIGNING_KEY` and `CATALOG_SIGNING_KEY`.

### Install

The bootstrap script creates the service account, clones the apps repository,
writes `/etc/rumahl/update-bot-dispatch.env` and enables the timer:

```sh
git clone https://github.com/rumahl/update-bot.git /srv/rumahl/update-bot
cd /srv/rumahl/update-bot
sudo bash bootstrap.sh
# paste the dispatch token at the hidden prompt
```

Passing `RUMAHL_DISPATCH_TOKEN=...` as an environment variable also works, but
then the token is in the shell history.

Or do it manually:

```sh
git clone https://github.com/rumahl/update-bot.git /srv/rumahl/update-bot
cd /srv/rumahl/update-bot

sudo install -m 0600 dispatch.env.example /etc/rumahl/update-bot-dispatch.env
sudo editor /etc/rumahl/update-bot-dispatch.env

sudo cp rumahl-update-bot-dispatch.service /etc/systemd/system/
sudo cp rumahl-update-bot-dispatch.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now rumahl-update-bot-dispatch.timer
```

Adjust `User=`, `Group=` and `WorkingDirectory=` in the service if your checkout
or account uses different values. The service runs `git pull --ff-only` before
the check; remove that line if the checkout is read-only.

### Migrating from the old app-repository deployment

If the host still has the old deployment units from the apps repository, run
`bootstrap.sh` from this repository. It fetches and resets the
apps checkout to `origin/main`, copies an existing dispatch environment from
`/etc/rumahl/apps-dispatch.env`, disables the old `rumahl-apps-*` timers and
installs the `rumahl-update-bot-*` timer.

```sh
git clone https://github.com/rumahl/update-bot.git /srv/rumahl/update-bot
cd /srv/rumahl/update-bot
sudo bash bootstrap.sh
```

A rewritten catalog history cannot be fast-forwarded. The reset in the service
and bootstrap is deliberate: it keeps the bot checkout on the published catalog
and discards only bot-generated local changes.

### Check and trigger manually

```sh
cd /srv/rumahl/apps
sudo -u rumahl env $(grep -v '^#' /etc/rumahl/update-bot-dispatch.env | xargs) \
  node scripts/auto-update.mjs --check

sudo systemctl start rumahl-update-bot-dispatch.service
journalctl -u rumahl-update-bot-dispatch.service -f
```

`--check` only resolves versions and image digests; it writes nothing.

A single app can be checked with `--app`:

```sh
node scripts/auto-update.mjs --check --app io.home-assistant.app
```

### What the update host sends

For every accepted update the update host calls:

```text
POST /repos/rumahl/apps/dispatches
event_type: upstream-release
client_payload: { app, version }
```

The workflow ignores caller-supplied image data. It reads `upstream.json` from
the trusted `main` branch and resolves the release and digest itself.

An optional vulnerability feed on the update host may add a security payload:

```text
client_payload: {
  app,
  security: { advisory, severity, summary }
}
```

The feed is a local JSON file, by default
`/var/lib/rumahl/security-advisories.json`, keyed by app id:

```json
{
  "com.example.app": {
    "advisory": "CVE-2026-1234",
    "severity": "high",
    "summary": "Fixes an authentication bypass"
  }
}
```

The update host writes the file; set `RUMAHL_SECURITY_FEED` to use another
path. The bot attaches the entry to the next release it publishes for that app.
The workflow records the advisory on that release and the store labels it as a
security patch. A finding alone does not relabel an already published version:
the label belongs to a release that was actually published with the advisory.
The feed itself and its credentials stay on the update host and are not part of
this repository.

## Alternative: direct publish mode

Use this only if you accept signing keys on the update host. The update host
needs an SSH deploy key with write access to `rumahl/apps` and:

```sh
sudo install -d -m 0700 /etc/rumahl/keys
sudo install -m 0600 rumahl-curated-2026-1.pem /etc/rumahl/keys/
sudo install -m 0600 rumahl-catalog-2026-1.pem /etc/rumahl/keys/

sudo install -m 0600 direct.env.example /etc/rumahl/update-bot-direct.env
sudo editor /etc/rumahl/update-bot-direct.env

sudo cp rumahl-update-bot-direct.service /etc/systemd/system/
sudo cp rumahl-update-bot-direct.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now rumahl-update-bot-direct.timer
```

In this mode the update host signs the package and catalog, rebuilds the
generated files and pushes with `[skip catalog]`.

## Security notes

- Dispatch mode never puts the signing keys on the update host.
- The dispatch token can trigger a workflow but cannot sign a package.
- The private keys must never be committed. Direct publish mode keeps them in
  `/etc/rumahl/keys` with mode `0600`.
- `ProtectSystem=strict` keeps the rest of the host read-only; only the
  checkout is writable.
- A GitHub App token is preferred over a long-lived personal token.

## Rotation

The updater uses the same keys as the manual release process. Rotate them with
the normal trust-store procedure; see `docs/signing-keys.md` and
`docs/release-automation.md` in the apps repository. In dispatch mode, only the
GitHub Actions secrets contain the signing keys; in direct publish mode, rotate
`/etc/rumahl/keys` as well.
