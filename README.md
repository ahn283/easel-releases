# Easel for macOS

[Easel](https://easel.eodin.app) is the IDE for working with many agents: run Claude Code and Codex side by side, let sessions talk to each other, and see what needs you, all in one macOS window.

This repository holds signed, notarized Easel downloads only. It contains no source code.

## Download

**[Download Easel for Mac](https://github.com/ahn283/easel-releases/releases/latest/download/Easel.dmg)**

Open the disk image and drag Easel to Applications. Earlier versions are listed under
[Releases](https://github.com/ahn283/easel-releases/releases).

## System requirements

- A Mac with Apple silicon (M1 or later)
- macOS 12 Monterey or later

## Updates

Easel updates itself after install. You do not need to come back here for new versions.

## Verify your copy

Every build is signed with an Apple Developer ID and notarized by Apple. After installing, check it with:

```sh
spctl -a -vv /Applications/Easel.app
```

The output should say `accepted`, `source=Notarized Developer ID` and `origin=Developer ID Application: Eodin (6SQKAJ22B7)`.

Each release also lists the SHA-256 of its update zip in the release notes (`sha256:` line):

```sh
shasum -a 256 Easel-<version>-darwin-arm64.zip
```

## What each release contains

| Asset | Use |
|-------|-----|
| `Easel.dmg` | The same disk image under a fixed name, so the download link above always points at the newest release |
| `Easel-<version>.dmg` | The disk image for that version |
| `Easel-<version>-darwin-arm64.zip` | The update package Easel downloads when it updates itself |

Releases are immutable: once published, a release's files cannot be changed.
