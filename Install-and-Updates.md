# Install and updates

## Install

1. Download `Umbra.exe` from the [latest release](https://github.com/YoItSoul/Sub-Umbra-Browser/releases/latest)
   and run it. There is no installer; your settings live in `%LOCALAPPDATA%\Umbra`.
2. Nothing else to install: Umbra runs on the Chromium engine (WebView2) built into Windows 10 and 11.
3. Umbra isn't code-signed yet, so Windows may say "Windows protected your PC". Choose **More info**,
   then **Run anyway**. Each release lists the file's SHA-256 so you can check your download:
   `Get-FileHash .\Umbra.exe` in PowerShell.

If Microsoft Defender flags it, see [Defender false positives](Defender-False-Positives).

## Make it your default browser

Settings, Browsing, **Make default**. Windows lets no app set itself as the default, so Umbra
registers as a browser for your account only (no admin rights) and opens Windows' Default apps page,
where **Set default** is the one remaining click. The row shows when Umbra is the default. If Umbra
moves, the next start points the registration at the new place. Not available in kid mode.

## Automatic updates

From 0.1.2 on, Umbra updates itself: it downloads signed updates in the background and installs them
when you close it. Settings, About has **Update automatically** (on by default) and
**Restart to update** to install one right away.

Umbra checks one small signed file on `github.com` a minute after start and every 6 hours, and
downloads `Umbra.exe` from the release only when there is a newer version.

### How updates are verified

Every release's `Umbra.exe` is built by GitHub Actions from the public source. Studio Black then signs
that exact file with a release key that never goes to GitHub, so even someone in control of the GitHub
account can't push an update to installed copies.

Installed copies fetch `umbra-update.txt` from the latest release: the version, size and BLAKE2b-512
of `Umbra.exe`, signed (EdDSA, Monocypher). Umbra takes only a newer version whose signature checks
out and whose download matches the fingerprint. It keeps it in `%LOCALAPPDATA%\Umbra\Update`, checks it
again right before swapping it in when you close Umbra, checks the swapped-in file once more (putting
the old one back if anything is off), and deletes the old version at the next start.

Tested with a throwaway key: a valid update installs on close and on "Restart to update"; an altered
exe, an edited update file, an older version and a staged file changed on disk before closing are all
refused.

If Umbra's folder isn't writable (for example Program Files), the update waits.
