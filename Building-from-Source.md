# Building from source

Most people should download the [latest release](https://github.com/YoItSoul/Sub-Umbra-Browser/releases/latest):
every release's `Umbra.exe` is built by GitHub Actions from the public source.

## Build

Requires Visual Studio 2022 or later with the C++ desktop workload.

```
build.bat          -> bin\Umbra.exe (single file, static CRT, UI embedded)
```

The first build downloads the WebView2 SDK (1.0.4370.26) from nuget.org into `deps/webview2` and keeps
it only if its BLAKE2b-512 matches the value in `build.bat`.

The exe is about 1.5 MB. The UI pages (`ui/`) and the word and ad lists (`data/`) are stored in it
compressed (LZMS) and unpacked in memory; the build fails if a round trip doesn't match. It is the
only file: Tor, for [ghost tabs](Ghost-Tabs), is downloaded on request.

`tools\crypto-test.bat` runs known-answer tests for the crypto. `tools\make-icon.ps1` regenerates
`assets\umbra.ico`.

## Developer mode

- `bin\Umbra.exe --ui-dir <repo>\ui` serves the UI from disk, so UI changes need no rebuild, and
  enables DevTools on the browser's own pages.
- Outside `--dev` / `--ui-dir`, Umbra ignores the `WEBVIEW2_*` override environment variables. For
  automated testing: `set WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS=--remote-debugging-port=9333` and
  launch with `--dev`.
- Dev builds only: `UMBRA_TEST_NO_AD_FILTERS` skips the ad filters for overhead measurements, and
  `UMBRA_TEST_TRACE` writes start-up milestones to `trace.txt` in the data folder.
- Test copies (`--dev`) never update from GitHub.

## Layout

| Path | What it is |
| --- | --- |
| `src/main.cpp` | Window, tabs, settings, session, shortcuts, engine wiring |
| `src/json.h` | Tiny JSON parser and serializer |
| `src/crypto.h`, `src/vault.h`, `src/vault_host.inc` | Vault crypto, file format and wiring |
| `src/update.inc`, `src/version.h` | Automatic updates; the version |
| `src/report.inc` | "Antivirus flagged Umbra?" |
| `src/defaultbrowser.inc` | Registering as a browser |
| `ui/shell.html` | Tab strip, toolbar, window controls and Settings |
| `ui/vault.html`, `ui/newtab.html` | Vault panel; start page |
| `data/wordlist.txt`, `data/adhosts.txt` | Passphrase words; the built-in ad list |
| `tools/pack.cpp` | Compresses pages and lists into the exe at build time |
| `tools/b2sum.cpp` | BLAKE2b-512 check for what the build downloads |
| `tools/umbra-sign.cpp` | Makes the release key and signs updates |
| `server/` | The [family sync](Family-Sync) relay |

UI pages are served from inside the exe at `https://umbra.invalid/`; the vault from its own site,
`https://umbra-vault.invalid/`, so it runs in a separate process.

## Release signing

The release key is Studio Black's own. `obj\umbra-sign.exe keygen "%LOCALAPPDATA%\StudioBlack\umbra-release.key"`
makes it once (Monocypher EdDSA; the secret half is encrypted with a passphrase using Argon2id and
XChaCha20-Poly1305), and its public half goes in `kUpdateKey` in `src/update.inc`. It never goes to
GitHub. Without the key file and its passphrase, no further automatic update can be published.

See [Install and updates](Install-and-Updates#how-updates-are-verified) for how installed copies check
an update.

## License

GPL-3.0, with an additional permission to link the engine's SDK; see
[LICENSE](https://github.com/YoItSoul/Sub-Umbra-Browser/blob/main/LICENSE) and
[NOTICE.md](https://github.com/YoItSoul/Sub-Umbra-Browser/blob/main/NOTICE.md).
