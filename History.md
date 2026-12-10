# History

Settings, History (**Ctrl+H**): every page opened in a normal tab, grouped by day and searchable.
Click to open, Ctrl+click for a new tab. A redirect leaves one entry (where it ended up). Up to 5,000
pages are kept.

"Clear site data on close" also clears the page history when Umbra closes, unless the history is
locked. [Ghost tabs](Ghost-Tabs) never enter history; each ghost session leaves one "Ghost browsing"
record with its start and end time only.

## Accountability lock

An accountability partner sets a code. While the lock is on, clearing history, removing entries,
changing the code and turning the lock off all need that code, and "Clear browsing data" leaves the
history alone.

- The code unlocks for 10 minutes.
- Five wrong tries lock it out for 1 minute, then 2, 4, 8 and so on.
- The code is stored as an Argon2id hash, separate from the family code.

**Limits:** the lock lives in Umbra's settings on this PC. Anyone who can edit files in
`%LOCALAPPDATA%\Umbra` can delete or edit `history.json` and `settings.json` by hand.
