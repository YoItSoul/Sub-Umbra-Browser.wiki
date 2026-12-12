# Ghost tabs

Private tabs that go through Tor. Nothing from them is kept on your PC after you close them.

![A ghost tab through Tor](https://raw.githubusercontent.com/YoItSoul/Sub-Umbra-Browser/main/assets/screenshots/ghost.png)

## Using them

- Open one with the ghost button next to New tab, or **Ctrl+Shift+N**. Links and pop-ups opened from a
  ghost tab open as ghost tabs too. A violet tab, toolbar and "Ghost" chip show which tabs they are.
- The first ghost tab explains what ghost tabs do and offers **Download Tor** (also in Settings,
  Privacy, with **Remove Tor**). Once Tor is ready, the ghost tab opens by itself.
- Ghost tabs wait, showing "Connecting to Tor" and a percentage, until Tor is connected.

## What's kept

- Cookies, cache and storage live in memory and are gone when the last ghost tab closes.
- Ghost tabs never enter history, the saved session, the reopen-closed-tab list or the list of sites
  to wipe on close.
- No password-save offers and no automatic fill (the key button still fills on request). Only a
  password Umbra generated is saved.
- The [history](History) gets one record per ghost session: "Ghost browsing", when it started and
  ended, never what was opened. It survives a crash or power cut. With the accountability lock on,
  only the code removes it.

## How Tor is used

- Umbra doesn't ship Tor. It downloads the Tor Project's Expert Bundle from `dist.torproject.org`
  (`archive.torproject.org` as a fallback), unpacks only `tor.exe` (10 MB), and keeps it only if its
  BLAKE2b-512 fingerprint matches the value built into Umbra, taken from a copy checked against the
  Tor Browser Developers' signing key. The bundle is deleted either way.
- The check runs again before every start, with the file locked against writes until Tor is running,
  so a `tor.exe` swapped by another program is refused and deleted.
- Every ghost session runs in a second engine whose only way out is Tor's SOCKS port. Every name is
  resolved by Tor, never locally, and WebRTC is limited to the proxy. Your internet provider sees
  only a connection to Tor; sites see a Tor exit address.
- Tested: check.torproject.org says "Congratulations. This browser is configured to use Tor." in a
  ghost tab.
- Tor stops when the last ghost tab closes, and ends with Umbra.

## Limits

- Ghost tabs are not available in [kid mode](Kid-Mode) or while a locked
  [Safety and focus](Safety-and-Focus) mode is on (Tor would go around its DNS filter).
- Screen-recording software on the PC (accountability apps, for example) still sees what's on screen.
