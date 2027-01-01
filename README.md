<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://tapedeck-catalog.pheromir.workers.dev/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://tapedeck-catalog.pheromir.workers.dev/banner-light.svg" />
    <img alt="Tapedeck Plugins" src="https://tapedeck-catalog.pheromir.workers.dev/banner-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://github.com/ferrichrome/tapedeck"><img alt="Tapedeck 0.6.0+ | edge" src="https://img.shields.io/badge/Tapedeck-0.6.0%2B%20%7C%20edge-1f2937?style=flat-square" /></a>
  <img alt="Linux x86_64 and arm64" src="https://img.shields.io/badge/Linux-x86__64%20%7C%20arm64-1f2937?style=flat-square" />
  <img alt="Windows x86_64" src="https://img.shields.io/badge/Windows-x86__64-1f2937?style=flat-square" />
  <img alt="Plugins" src="https://tapedeck-catalog.pheromir.workers.dev/badge-plugins.svg" />
  <a href="https://github.com/Pheromir/Tapedeck-Plugins/issues"><img alt="GitHub Issues" src="https://img.shields.io/github/issues/Pheromir/Tapedeck-Plugins?style=flat-square&color=ef4444" /></a>
</p>

Third-party extensions for [Tapedeck](https://github.com/ferrichrome/tapedeck), the self-hosted stream recorder. This repository holds the install guide and the public issue tracker for the plugins distributed through the catalog below.

## Install

Copy the catalog URL (with the pinned signing key):

```text
https://tapedeck-catalog.pheromir.workers.dev/catalog.json#key=sha256:Cbr3yTKx9YluTEiFR564cNcOOSyFX7kxCdXWcrhKx_A
```

1. In Tapedeck, open **Settings › Extensions**.
2. Under **Catalogs**, paste the URL above and add it.
3. Under **Available**, install the plugins you want.

> [!TIP]
> Updates appear in the same place and apply without restarting Tapedeck. You need Tapedeck `edge` (0.6.0 or later) on Linux (`x86_64` or `arm64`, such as the Docker image) or Windows (`x86_64`) to install and verify this ML-DSA-65 signed catalog.
>
> **Catalog signature:** Every release in this catalog is signed with a post-quantum ML-DSA-65 key (fingerprint `sha256:Cbr3yTKx9YluTEiFR564cNcOOSyFX7kxCdXWcrhKx_A`, rotated from `ed25519:ewxPoSwZffJjEWTEIzekpAZYgqxxDgdRaTgGtvr5a2w` via `key_history`). Tapedeck `edge` (0.6.0+) verifies signatures automatically via the `#key=` fragment in the URL above and carries over existing installs from the previous Ed25519 key without manual action. Note: Tapedeck 0.4.0 and 0.5.0 do not support ML-DSA-65 yet and need an update to `edge` or 0.6.0+ to receive new catalog updates.

## Included plugins (18+)

Every plugin records public rooms, room titles, viewer counts and live chat without an account, and supports an optional HTTP or SOCKS5 proxy. With `best`, recordings capture the broadcaster's full source resolution (including `1440p` and `2160p` / 4K where streamed), or you can cap the height in Tapedeck. Optional session cookies or credentials unlock paid shows that your logged-in account already has access to, and mark switches between public and paid modes as chapters.

<table>
  <thead>
    <tr>
      <th align="center">Icon</th>
      <th align="left">Plugin</th>
      <th align="left">Channel formats</th>
      <th align="left">Qualities</th>
      <th align="left">Optional paid-show auth</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="assets/icons/chaturbate.svg" width="20" height="20" alt="Chaturbate" /></td>
      <td><strong>Chaturbate</strong></td>
      <td><code>cb:user</code><br /><code>chaturbate.com/user</code></td>
      <td><code>240p..source</code><br /><sub>up to 2160p (4K)</sub></td>
      <td><code>sessionid</code> cookie (ticket/hidden, private, spy, password shows and age-gated titles)</td>
    </tr>
    <tr>
      <td align="center"><img src="assets/icons/stripchat.svg" width="20" height="20" alt="Stripchat" /></td>
      <td><strong>Stripchat</strong></td>
      <td><code>sc:user</code><br /><code>stripchat.com/user</code></td>
      <td><code>240p..source</code><br /><sub>up to 2160p (4K)</sub></td>
      <td><code>stripchat_com_sessionId</code> cookie (ticket, group or private shows)</td>
    </tr>
    <tr>
      <td align="center"><img src="assets/icons/camsoda.svg" width="20" height="20" alt="CamSoda" /></td>
      <td><strong>CamSoda</strong></td>
      <td><code>cs:user</code><br /><code>camsoda.com/user</code></td>
      <td><code>144p..source</code><br /><sub>up to 2160p (4K)</sub></td>
      <td><code>www_cs_session</code> cookie (ticket/limited, group, spy or private shows)</td>
    </tr>
    <tr>
      <td align="center"><img src="assets/icons/cam4.svg" width="20" height="20" alt="CAM4" /></td>
      <td><strong>CAM4</strong></td>
      <td><code>c4:user</code><br /><code>cam4.com/user</code></td>
      <td><code>240p..source</code><br /><sub>up to 2160p (4K)</sub></td>
      <td><code>cam4_SESSION_ID</code> cookie (private or group shows)</td>
    </tr>
    <tr>
      <td align="center"><img src="assets/icons/bongacams.svg" width="20" height="20" alt="BongaCams" /></td>
      <td><strong>BongaCams</strong></td>
      <td><code>bc:user</code><br /><code>bongacams.com/user</code></td>
      <td><code>240p..source</code><br /><sub>up to 2160p (4K)</sub></td>
      <td><code>bonga20120608</code> cookie (private, full private, group or ticket shows and private chat)</td>
    </tr>
    <tr>
      <td align="center"><img src="assets/icons/myfreecams.svg" width="20" height="20" alt="MyFreeCams" /></td>
      <td><strong>MyFreeCams</strong></td>
      <td><code>mfc:user</code><br /><code>app.myfreecams.com/room/user</code></td>
      <td><code>180p..source</code><br /><sub>up to 2160p (4K)</sub></td>
      <td><code>username:passcode</code> cookies (Club Shows only; per-minute Private/Group shows are never joined automatically)</td>
    </tr>
  </tbody>
</table>

<details>
<summary>Where to find optional session cookies</summary>

1. Log in to the site in your browser.
2. Open Developer Tools (`F12`), go to **Application › Cookies** (Chromium) or **Storage › Cookies** (Firefox), and select the site domain.
3. Copy the cookie value listed in the table above (for MyFreeCams, combine the `username` and `passcode` cookie values as `username:passcode`, or paste a `Cookie` header containing both).
4. Paste it into the plugin's setting inside Tapedeck (**Settings › Extensions**). The cookie stays valid until you log out in that browser.

</details>

## Issues and feedback

- [Report a bug](https://github.com/Pheromir/Tapedeck-Plugins/issues/new?template=bug_report.yml) for broken rooms, failed recordings, missing chat or catalog errors.
- [Request a platform](https://github.com/Pheromir/Tapedeck-Plugins/issues/new?template=platform_request.yml) if you would like support for another site.

> [!WARNING]
> Never paste cookies, session tokens, passcodes or proxy credentials into public issues or log excerpts.

<sub>These plugins are unofficial and are not affiliated with Tapedeck or any of the listed services.</sub>
