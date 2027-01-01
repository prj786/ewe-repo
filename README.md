# ewe-repo

The pacman repository for the [ewe desktop](https://github.com/prj786/ewe).
The rolling **x86_64** release of this repo is the repository: `ewe.db` plus
every package, rebuilt by the `publish` workflow.

## Use it

Append to `/etc/pacman.conf` (ewe's `install.sh` does this for you):

```ini
[ewe]
SigLevel = Optional TrustAll
Server = https://github.com/prj786/ewe-repo/releases/download/x86_64
```

Then:

```sh
sudo pacman -Syu        # updates the DE like any other package
sudo pacman -S ewe      # or: pull the whole desktop onto a fresh Arch install
```

`pacman -S ewe` installs the payload to `/usr/share/ewe` and every dependency
(the full package lists from the ewe repo, plus Komble, ewe-settings,
ewe-sync, ewe-cast, ewe's cursors and Web — the browser since ewe 0.54 —, plus
prebuilt copies of the AUR packages listed in `aur-packages.txt`). The payload
carries the account tools — `ewe-cloud` for the user's own Nextcloud
(RFC-005), `ewe-caldav`, `ewe-mail`, `ewe-conf` with its WebDAV sync — and
**no Google client**: Google is optional and needs the user's own OAuth client
file. Per-user
deployment is `ewe-setup`; system setup (greeter, plymouth, hibernate) is
`/usr/share/ewe/install.sh`. After that, the session refreshes itself at login
whenever pacman has delivered a newer payload.

## Publish

The `publish` workflow (manual `workflow_dispatch`, a `repository_dispatch` of
type `publish`, or the Monday cron) rebuilds everything from the latest
releases and AUR PKGBUILDs and recreates the x86_64 release. Run it after any
ewe / komble-arch / ewe-settings / ewe-sync / ewe-cast / ewe-web / ewe-apps /
ewe-mail / ewe-calendar / ewe-safe / ewe-companion / ewe-mobile / ewe-shell / ewe-cursors / eep
release. `ewe` depends on ewe-mail (Mail) since 0.51, so its release must exist
before an ewe 0.51 publish; likewise ewe-cursors (package `ewe-cursor-theme`) since 0.62
and ewe-calendar (Calendar) since 0.63; likewise ewe-web (Web) since 0.54 — its release carries a
`.pkg.tar.zst` made on the owner's machine (`tools/package.sh`: Firefox does
not build in CI). The Electron ewe-browser is retired since ewe 0.57.1: the
`ewe` package replaces it (`pacman -Syu` removes it) and the repo no longer
carries it; the publish refuses an `ewe` that does not replace it.

Packages are currently unsigned (`SigLevel = Optional TrustAll`); repo signing
is planned before the standalone-distro release.

## Opt-in apps

Nothing depends on these; install them by name (or from Komble), and
`pacman -Syu` keeps them current from then on:

```sh
sudo pacman -S ewe-safe      # Safe, the password manager
sudo pacman -S ewe-companion # Shaun, the desktop companion
sudo pacman -S ewe-mobile    # Mobile, your phone in one window (pulls kdeconnect)
```
