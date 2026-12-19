# Musique Desktop

Official installers and updates for **Musique Desktop**, the desktop player for [Musique](https://musique.app).

This repository holds release assets only. It contains no source code.

## Downloads

All builds are on the [Releases](https://github.com/musique-app/musique-desktop-releases/releases) page.

| Channel | What it is | Tags |
| ------- | ---------- | ---- |
| **Stable** | Versions meant for everyday use. | `v0.0.2` |
| **Beta** | Early builds for testing, marked as pre-releases. | `v0.0.3-beta.20261219.12` |

> **Status:** Musique Desktop is in an early proof-of-concept phase. Only beta builds for macOS (Apple silicon) are published so far. Windows and Linux installers will be added here.

## Installing

1. Download the installer for your system from the latest release.
2. Open it and follow the usual steps for your system.
3. Sign in with your Musique account.

**macOS:** early builds are not yet notarized, so the first launch may be blocked. Right-click the app and choose **Open**, or run:

```sh
xattr -dr com.apple.quarantine "/Applications/Musique Desktop.app"
```

## Updates

The app checks for new versions on its own and offers to install them. Every update is signed, and the app installs an update only if its signature is valid. You do not need to download anything from this page to update.

Each app follows one channel, chosen when it was built. A beta build moves to the matching stable version once that version is released.

## About this repository

- Each release is permanent: a published version is never edited or replaced.
- `channel-beta` is a moving pointer that tells beta apps which build to fetch. It is not an installer.
- Files named `latest.json` are update manifests read by the app.

## Legal

Musique Desktop is proprietary software of Musique. Downloading an installer does not grant access to the service: signing in requires an authorized Musique account. All rights reserved.
