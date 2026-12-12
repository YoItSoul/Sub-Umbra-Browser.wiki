# Everyday use

## Tabs

- Right-click a tab for New tab to the right, Reload, Duplicate, Mute, Close other tabs, Close tabs to
  the right and Reopen closed tab.
- Ctrl+click a link opens it in a background tab.
- Too many tabs scroll in the strip (mouse wheel) instead of shrinking to nothing.

## Shortcuts

| Keys | Action |
| --- | --- |
| Ctrl+Shift+N | New [ghost tab](Ghost-Tabs) |
| Ctrl+Shift+T | Reopen closed tab |
| Ctrl+D | Bookmark this page |
| Ctrl+H | [History](History) |
| Ctrl+J | Downloads |
| Ctrl+F (in Settings) | Find a setting |
| Escape | Close Settings |

## Settings

Settings opens as its own tab, with categories down the side and "Find a setting" across all of them.
The padlock in the address bar opens the same settings as a side panel, starting with the current
site's permissions. Settings that can't be changed right now (for example DNS while the safety lock is
on) are shown dimmed with the reason, instead of hidden.

## Bookmarks and import

- The star in the address bar or Ctrl+D bookmarks a page; right-click a bookmark to rename, move or
  remove it.
- The bookmarks bar is off by default (Settings, Bookmarks).
- Import bookmarks from Opera (including Speed Dial), Opera GX, Chrome, Edge, Brave or Vivaldi.
  Duplicates are skipped.
- Import passwords from a CSV export: see [Umbra Vault](Umbra-Vault#importing-passwords).

## Zoom and downloads

- A zoomed page shows its zoom (for example "125%") in the address bar; click it to reset.
- A Downloads button appears once something has been downloaded.

## Where your data lives

Everything is in `%LOCALAPPDATA%\Umbra\`:

| File or folder | What it holds |
| --- | --- |
| `settings.json`, `session.json` | Settings and open tabs |
| `history.json` | [History](History) |
| `vault.umbra` | [Umbra Vault](Umbra-Vault) (encrypted) |
| `Profile\` | Cookies and cache |
| `KidProfile\`, `kidsession.json`, `kidbookmarks.json`, `kidhistory.json` | [Kid mode](Kid-Mode)'s own profile, tabs, bookmarks and history |
| `kidlog.json`, `kidtime.json`, `tileicons.json` | Kid mode alerts, screen time (five weeks) and tile pictures |
| `focustime.json` | The [Safety and focus](Safety-and-Focus) budget |
| `family.json` | [Family sync](Family-Sync) keys, devices and alerts |
| `engine-id.json` | What websites are told about the engine |
| `Update\` | A downloaded update waiting to be installed |
