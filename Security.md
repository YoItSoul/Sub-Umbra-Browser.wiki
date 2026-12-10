# Security

## Protecting you on the web

- Pop-ups opened without a click are blocked (allow per site from the bar).
- Risky downloads (programs, scripts, installers) ask before saving.
- HTTPS-only mode, with a warning page for sites without HTTPS. See [Privacy](Privacy).
- **Hardened JavaScript** (off by default) turns off the JIT compiler: slower pages, smaller attack
  surface.
- Web pages run in the engine's own sandboxed processes.

## Protecting Umbra itself

Umbra's own process holds the [vault](Umbra-Vault) key while it's unlocked, so it is hardened:

- Control Flow Guard and CET hardware shadow stacks.
- DLLs load only from System32 or by full path, never from the exe's folder, network shares or
  low-integrity files, and only if Microsoft-signed, so nothing dropped next to Umbra or injected by
  other software runs inside it.
- Legacy injection points (AppInit DLLs, global hooks) are off; heap corruption ends the process.
- The engine's override environment variables (remote debugging port, alternate runtime folder and
  so on) are ignored outside developer mode, so they can't silently weaken it.
- Umbra's own pages (toolbar, settings, vault) are served from inside the exe. Web pages can only send
  narrow sign-in signals (HTTPS, top frame, size-capped) and can't load them. The vault runs in a
  separate process.

## Updates

Updates are signed with a key that never goes to GitHub, and checked several times before and after
they're installed. See [Install and updates](Install-and-Updates#how-updates-are-verified).

## Antivirus

Umbra isn't code-signed yet. If Microsoft Defender flags it, see
[Defender false positives](Defender-False-Positives).
