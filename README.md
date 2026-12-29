# Tapedeck Plugins

Third-party extensions for [Tapedeck](https://github.com/Mindus1/tapedeck), the self-hosted stream recorder. This repository holds the install guide and the public issue tracker for the plugins distributed through the catalog below.

## Install

You need Tapedeck 0.2.0 or later on Linux (`x86_64` or `arm64`, such as the Docker image). Live chat requires a Tapedeck version with extension chat support.

1. In Tapedeck, open **Settings › Extensions**.
2. Under **Catalogs**, add `https://tapedeck-catalog.pheromir.workers.dev/catalog.json`.
3. Under **Available**, install the plugins you want.

Updates show up in the same place and apply without restarting Tapedeck.

## Included plugins

Every plugin records public rooms, viewer counts, room titles and live chat without an account, and supports an optional HTTP or SOCKS5 proxy. Optional session cookies or tokens unlock paid shows that your logged-in account already has access to, and mark transitions between public and paid modes as chapters.

| Plugin | Channel format examples | Optional cookie / token |
|---|---|---|
| Chaturbate (18+) | `cb:username`, `https://chaturbate.com/username` | `sessionid` cookie for ticket, group or private shows your account can access |
| Stripchat (18+) | `sc:username`, `https://stripchat.com/username` | `stripchat_com_sessionId` cookie for ticket, group or private shows your account can access |
| CamSoda (18+) | `cs:username`, `https://camsoda.com/username` | Session cookie for paid shows your account can access |
| CAM4 (18+) | `c4:username`, `https://cam4.com/username` | Session cookie for paid shows your account can access |
| BongaCams (18+) | `bc:username`, `https://bongacams.com/username` | `bonga20120608` cookie for private, group or ticket shows your account can access |
| MyFreeCams (18+) | `mfc:username`, `https://app.myfreecams.com/room/username` | `username:passcode` cookies for Club Shows your account has access to (per-minute shows are never joined automatically) |

## Issues and feedback

Use the [Issues](https://github.com/Pheromir/Tapedeck-Plugins/issues) tab for bug reports, broken sites or requests for additional platforms.

When reporting a bug, include the plugin name and version, your Tapedeck version, and the relevant log output. Remove any cookies, session tokens, passcodes or proxy credentials before posting logs.

These plugins are unofficial and are not affiliated with Tapedeck or any of the listed services.
