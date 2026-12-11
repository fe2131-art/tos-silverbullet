# SilverBullet for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[SilverBullet](https://silverbullet.md/) — an open-source Markdown
note-taking application and personal knowledge base: notes live as
plain `.md` files in a folder (a "space"), with wiki links, backlinks,
live queries and Lua scripting — for TerraMaster NAS devices running
TOS 7.0+.

SilverBullet is a single-server web application (installable as a
PWA) served by one Rust binary; the whole space — notes, settings,
accounts and the search index — lives in the mounted data folder, so
no external database is needed. Packaged from the official
SilverBullet Docker image (MIT license). There is no default account:
on first run with an empty data folder the server shows a setup
wizard in the web UI that creates the first (admin) account and the
first space; there is no default password and no environment variable
to pre-create an account in v3.

## Package contents

The submitted package (`silverbullet-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application Development
Guide, Chapter 9 (Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `silverbullet-fe2131art.lang` | Multilingual listing text (26 languages) |
| `silverbullet-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`zefhemel/silverbullet:3.0.1` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image runs as root
by design and its own entrypoint drops privileges to the data folder
owner's UID/GID before starting the server; the space is stored as
plain Markdown files under `/data`, mounted from the app's data
folder. The image ships its own healthcheck
(`curl --fail "http://localhost:$SB_PORT/.instance"`); `/.instance`
answers 200 as soon as the server is up, before any login.

Web UI port: **18101** (host) → 3000 (container).

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/silverbullet/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-silverbullet#privacy-policy

## Licence

Upstream licence: MIT (full text in `upstream-LICENSE.txt`).
This packaging is not affiliated with or endorsed by the upstream project; all trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
