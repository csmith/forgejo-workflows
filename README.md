# Forgejo workflows

This repository contains workflows I use on a personal, private Forgejo instance.
They're not intended to be generally useful, but might be handy as a reference.

They use some of my own actions (`public/actions` in the workflows), which are
mirrored to GitHub in my [actions](https://github.com/csmith/actions) repo.

## Arch packages

`arch-package.yml` builds the calling repository's `PKGBUILD` in an Arch Linux
container and publishes the package(s) to the `main` group of the `packages`
org's Arch registry with the `forgejopackage` action, skipping any already
published. Call it on pushes to master and on version tags:

```yaml
name: build arch package
on:
  push:
    branches:
      - master
    tags:
      - v*

permissions:
  contents: read
  packages: write

jobs:
  package:
    uses: meta/workflows/.forgejo/workflows/arch-package.yml@master
    runs-on: docker
    secrets: inherit
```

The `pkgbuild` input gives the PKGBUILD's path within the repository, and
defaults to `PKGBUILD`.

The PKGBUILD builds from the checked-out repository rather than downloading
anything: leave `source` empty and work in `$startdir` (the PKGBUILD's
directory). Its `pkgver()` must derive the version from git, so that every build
is newer than the last: `<last tag without v>.r<commits since>.g<hash>`, or
`0.r<commit count>.g<hash>` before the first tag. Set `arch` to `x86_64`, or
`any` if nothing is compiled. Dependencies in `depends` and `makedepends` are
installed from the Arch repositories before building.

A minimal Go example:

```bash
pkgname=hello
pkgver=0
pkgrel=1
pkgdesc='Says hello'
arch=('x86_64')
url='https://git.yak-wall.ts.net/chris/hello'
license=('MIT')
makedepends=('git' 'go')

pkgver() {
  cd "$startdir"
  if tag=$(git describe --long --tags --abbrev=7 2>/dev/null); then
    sed 's/^v//;s/\([^-]*-g\)/r\1/;s/-/./g' <<< "$tag"
  else
    printf '0.r%s.g%s' "$(git rev-list --count HEAD)" "$(git rev-parse --short=7 HEAD)"
  fi
}

build() {
  cd "$startdir"
  export CGO_ENABLED=0 GOFLAGS='-trimpath -mod=readonly -modcacherw'
  go build -o "$srcdir/hello" .
}

package() {
  install -Dm755 "$srcdir/hello" "$pkgdir/usr/bin/hello"
}
```

Add `src/`, `pkg/` and `*.pkg.tar.*` to `.gitignore` so local `makepkg` runs
don't leave untracked files.

To install the packages, trust the registry's signing key:

```bash
curl -o forgejo.gpg https://git.yak-wall.ts.net/api/packages/packages/arch/repository.key
sudo pacman-key --add forgejo.gpg
sudo pacman-key --lsign-key 'packages@noreply.git.yak-wall.ts.net'
```

Then add the repository to `/etc/pacman.conf`:

```ini
[packages.main.git.yak-wall.ts.net]
SigLevel = Required
Server = https://git.yak-wall.ts.net/api/packages/packages/arch/main/$arch
```

## iOS apps

`ios-app.yml` builds the calling repository's [xtool](https://github.com/xtool-org/xtool)
project in the `swift-ci` image, signs it for ad-hoc distribution, and publishes
it to the `packages` org's generic registry, named after the repository. Call it
on pushes to master and on version tags:

```yaml
name: build ios app
on:
  push:
    branches:
      - master
    tags:
      - v*

permissions:
  contents: read
  packages: write

jobs:
  app:
    uses: meta/workflows/.forgejo/workflows/ios-app.yml@master
    runs-on: docker
    secrets: inherit
```

The `directory` input gives the xtool project's path within the repository, and
defaults to `.`.

Signing needs these Actions secrets:

- `IOS_DISTRIBUTION_P12`: the distribution certificate and key as a `.p12`, base64-encoded;
- `IOS_DISTRIBUTION_PASSWORD`: the `.p12`'s password;
- `IOS_ADHOC_PROFILE`: the ad-hoc provisioning profile, base64-encoded.

Encode the files with `base64 -w0`.

The profile is embedded in the app and in each of its app extensions, so it
must cover the extensions' bundle IDs too (e.g. with a wildcard app ID).

The app and its extensions are each signed with their own bundle ID rather than
the profile's wildcard, and the build fails before publishing if the signed IPA
doesn't match. New keychain items go in the target's own access group.
Extensions can also use their app's group, so what the app saves is shared with
them, but the app can't see what an extension saves. Every target can still use
the `<prefix>.*` group, where builds signed with the wildcard kept their items.

Publishing uses the `forgejopackage` action. A `v1.2.3` tag publishes version
`1.2.3`, and a push to the default branch publishes `dev`, replacing the previous
dev build; other refs aren't published. Each version has the signed `.ipa` and a
`manifest.plist` for installing over the air, at
`https://git.yak-wall.ts.net/api/packages/packages/generic/<repo>/<version>/`. The job's output ends with the
`itms-services://` link to open on the device. The manifest takes the app's
title, bundle ID and version from its `Info.plist`.

If the xtool project directory has an `Assets.xcassets` with an
`AppIcon.appiconset`, it's compiled with `actool` for iPhone and the app's
minimum iOS version, and the compiled icon replaces xtool's `iconPath` icon.
This allows dark and tinted variants, which xtool can't build.

Every build sets the app's `CFBundleVersion` to the workflow's run number, so
each build is numbered higher than the last. `CFBundleShortVersionString` is
left as the project sets it.
