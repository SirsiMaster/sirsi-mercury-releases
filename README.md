# Sirsi Mercury releases

Public download home for **Sirsi Mercury**'s signed macOS installer packages, so Homebrew
(`brew install --cask sirsimaster/tools/sirsi-mercury`) and any Sirsi Mac can download Mercury
without a GitHub login.

This repository holds **release assets only**. Mercury's source code is private and is not here:
no source, no build scripts, no secrets.

## What each release contains

- `sirsi-mercury-X.Y.Z.pkg` — the installer (Apple silicon, macOS 27 or later)
- `sirsi-mercury-X.Y.Z.pkg.sha256` — its SHA-256 checksum

## Verify a download

```sh
shasum -a 256 -c sirsi-mercury-X.Y.Z.pkg.sha256
pkgutil --check-signature sirsi-mercury-X.Y.Z.pkg
spctl --assess --type install -vv sirsi-mercury-X.Y.Z.pkg
xcrun stapler validate sirsi-mercury-X.Y.Z.pkg
```

`pkgutil` must report `Developer ID Installer: Sirsi Technologies Inc. (9D382WV988)` with a chain
to Apple; `spctl` must say `accepted` with `source=Notarized Developer ID`; `stapler` confirms the
notarization ticket is stapled. Do not install a package that fails any of these checks.

Every release is a preview until Mercury's stable bar is met. Use is governed by the EULA shown in
the installer (Sirsi Technologies, Inc.).
