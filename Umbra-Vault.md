# Umbra Vault

A built-in password manager. It opens as a panel over the page (the lock button in the toolbar) and
is built only on open-source code compiled into Umbra, with no Windows security components (no
DPAPI, CNG, TPM or Hello).

## Security levels

Chosen when the vault is made, and changeable later on its Security page:

- **No lock:** opens by itself. It keeps passwords out of plain files, but any program running as you
  can read them, and Umbra says so when it's chosen.
- **Master password.**
- **Master password and key file** (recommended): a 32-byte key file you keep on a USB drive. A
  160-bit recovery code plus the password unlocks if the key file is lost, and issues a new key file.

Vaults made before levels existed are the last level, and get the second cipher layer (below) the
first time they're unlocked; the old file is kept as `vault.umbra.v1.bak`.

The master-password generator makes diceware passphrases of 8, 10 or 12 words (10 words is about
129 bits) from the [EFF large wordlist](https://www.eff.org/dice).

## Encryption

- [Monocypher](https://monocypher.org) 4.0.2 (audited).
- Argon2id (256 MiB, 4 passes, 4 lanes) on the master password; keyed BLAKE2b for key derivation and
  duplicate detection.
- Everything is encrypted twice with unrelated ciphers: XChaCha20-Poly1305 inside, then AES-256-CTR
  with a keyed BLAKE2b MAC outside (on the processor's AES instructions, which run in constant time),
  so a break in either cipher alone reveals nothing.
- Everything is symmetric with 256-bit keys, so there is no RSA or elliptic-curve step for a quantum
  computer to break.
- Each password is encrypted again inside the encrypted vault and decrypted only for the moment it is
  copied, filled or revealed. Keys in memory are masked and page-locked.

## Strong passwords

- On sign-up and change forms (Settings, Passwords, "Suggest strong passwords"), the key bar offers a
  unique generated password, never longer than the field allows. Umbra saves it by itself when the
  form is submitted: a change updates the login (the old password stays in its history in case the
  site turned the new one down), a sign-up adds a login.
- Duplicate detection, strength rating, rotation reminders and a guided change-password flow (opens the
  site's change-password page with a fresh unique password ready to fill).
- Sites with several accounts get an account picker.

## Leak check

On by default (Settings, Passwords, or the vault's Security page). A "Compromised" list, badge and
warning card mark a login when:

- **its password is in [Pwned Passwords](https://haveibeenpwned.com/Passwords).** Only the first 5
  characters of the password's SHA-1 hash go to `api.pwnedpasswords.com`, with padding so the
  answer's size reveals nothing. The match is made on your PC.
- **its site had a verified breach that exposed passwords** and the password may be older than the
  breach. Have I Been Pwned's public breach list is downloaded whole once a day, so the service never
  learns which sites you've saved. "I changed it after that" dismisses a breach for that login.
- **another login uses the same password and is compromised.** One leak marks every copy.

Checked after unlock, whenever a password is added or changed, and weekly. Results are stored inside
the encrypted vault. Nothing is checked while it's locked. A compromised login gets a warning bar on
its sign-in page ("Change it now") and on its change-password form.

## Filling and copying

- Fills only on request, only into the top frame of the same site.
- Copies are kept out of clipboard history and cloud sync, and cleared after 30 seconds.

## Locking

- Locks after idle time and when Windows locks, sleeps or disconnects.
- Optionally (Settings, Passwords), the window is hidden from screenshots and screen capture while the
  panel is open. Off by default, because it also hides the window from Parsec and remote desktop.

## The vault file

`%LOCALAPPDATA%\Umbra\vault.umbra`, written atomically with the previous version kept as `.bak`. A
modified or damaged file is refused, never overwritten.

## Importing passwords

Settings, Passwords, Import (or the vault's Security page) takes a CSV export from another browser or
password manager. Logins already saved are updated, and the CSV is overwritten and deleted after
import.
