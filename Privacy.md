# Privacy

Umbra is private by default: no accounts, no telemetry of its own, and the engine's background
reporting switched off.

## What's on

- **Ad and tracker blocking:** about 3,600 ad and tracking servers from
  [Peter Lowe's list](https://pgl.yoyo.org/adservers/), refreshed weekly. Ads can be allowed per site.
- **HTTPS-only mode,** with a warning page for sites that have no HTTPS. "Always allow this site"
  remembers a trusted work or home-network site (and its subdomains) in Settings, Connection.
- **Encrypted DNS,** which also enables Encrypted Client Hello.
- **Third-party cookies blocked.** Partitioned (CHIPS) cookies still work, keyed to the site you're on,
  so they can't follow you around. Sites you stay signed in on are exceptions, so embedded sign-ins and
  work apps keep working. Choosing "Keep me signed in" after a single sign-on (Microsoft, Google,
  Okta...) also keeps the provider's login. A site added while Umbra runs gets its exception at the
  next start.
- **Global Privacy Control:** `Sec-GPC: 1` on every page and frame load and
  `navigator.globalPrivacyControl` in every frame (the signal California, Colorado and similar state
  laws treat as "don't sell or share").
- **Tracking tags removed:** `utm_*`, `fbclid`, `gclid` and others are stripped from addresses before
  loading.
- **Device APIs off:** USB, serial, HID and Bluetooth are switched off in the engine, so pages can't
  even see them, unless Settings, Security allows device access.
- **WebRTC never reveals your local IP address.**
- **Background reporting off:** crash uploads, Domain Reliability reports to Google sites,
  hyperlink-auditing pings, optimization hints, autofill-server lookups, network time queries, cast
  discovery and the Privacy Sandbox ad APIs (Topics, Protected Audience, Attribution Reporting, Shared
  Storage, Private Aggregation).
- **Microsoft SmartScreen is opt-in:** it sends the addresses you visit and download from to Microsoft.

## What you control

- **Proxy / VPN tunnel,** with WebRTC forced through the proxy.
- **Clear site data on close,** except for an allowlist of sites to stay signed in on.
- **Site permissions:** Umbra's own prompt for camera, microphone, location, notifications and the
  rest (Allow, Allow this time, Block). Click the padlock in the address bar to change the current
  site's permissions and sound; Settings, Privacy lists every site you've allowed or blocked, and can
  refuse all notification requests.
- **Sign-in prompt:** after a real password submit or a return from a sign-in provider (Google,
  Microsoft, Apple, GitHub...), a bar offers to save the password and add the site to the allowlist.

## What websites see

Umbra on Chromium (`Umbra/<version>` in the user agent, "Umbra" and "Chromium" in the client hints),
set before a tab loads anything. [Ghost tabs](Ghost-Tabs) show plain Chromium, so their visitors look
like everyone else's.

Referrers follow the engine's default (`strict-origin-when-cross-origin`): other sites get only the
origin, never the page address. Removing them entirely breaks embedded YouTube players.

## What Umbra contacts by itself

Measured by sending a fresh profile through a logging proxy and leaving it idle on the new-tab page for
three minutes. At start-up only, then nothing:

- `pgl.yoyo.org`: the weekly ad-list update (fresh profiles fetch it at once).
- `config.edge.skype.com`: the engine's Experimentation and Configuration Service (Microsoft). Umbra
  can't turn it off from inside the app. Windows can, for every app on your account that uses the same
  engine (Teams, Outlook and others too), from an administrator prompt:

  ```
  reg add HKCU\Software\Policies\Microsoft\Edge\WebView2 /v ExperimentationAndConfigurationServiceControl /t REG_DWORD /d 0 /f
  ```

  Microsoft notes this also stops its temporary site-compatibility fixes.

Features you turn on add their own:

- **Vault leak check** (vault unlocked): `api.pwnedpasswords.com` (5-character hash prefixes only) and
  `haveibeenpwned.com` (the public breach list, once a day). See [Umbra Vault](Umbra-Vault).
- **Ghost tabs:** downloads Tor once from `dist.torproject.org` (or `archive.torproject.org`).
- **Automatic updates** (on by default): one small signed file from `github.com` a minute after start
  and every 6 hours. See [Install and updates](Install-and-Updates).
- **Family sync:** `sync-umbra.studioblack.dev`. See [Family sync](Family-Sync).
- **Kid mode:** YouTube's public channel lookups for channel approvals, and one icon request to each
  tile's site (an approved YouTube video's tile picture comes from `i.ytimg.com`).
