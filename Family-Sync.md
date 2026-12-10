# Family sync

Link a household's computers, so a parent on one computer sees what was blocked on a child's computer
and the child's "Ask a parent" requests as they happen, and answers them from there. Approvals apply
on every computer in the family. There's no account, email or outside sign-in.

## Set it up

1. On a parent's computer (with a family code set in Settings, [Kid mode](Kid-Mode)): Settings,
   Family, **Start a family**.
2. Add a device: Umbra shows a one-time invite code (16 letters and numbers, good for 15 minutes).
   Choose **a child's device** or **a parent's device**.
3. On the other computer: Settings, Family, type the invite code and that computer's family code.
   For a kids' Windows account, do this before making it the kids' account.

A request shows up on the parents' computers in well under a second, with a Windows notification if
Umbra isn't in front. Approving or declining needs the family code. Nothing about the family is shown
in kid mode.

## How it's protected

- **End-to-end encrypted:** every message is sealed on the device with the family's key
  (XChaCha20-Poly1305, Monocypher). The sync server only stores and forwards sealed messages: it sees
  a random family id, message sizes and times, and the connecting addresses, never a page, a request
  or a name. It keeps messages for 30 days.
- **Only parents can approve:** approvals are signed with the parents' key (Ed25519). Children's
  computers hold only the public half, so a child who digs the family key out of their own files
  can't approve anything (tested with forged approvals: random, self-signed and unsigned ones were all
  ignored). On a parent's computer the private half is sealed with the family code (Argon2id) and
  usable only for the 10 minutes after the code is entered.
- **Invites:** an invite is sealed under its code; the server gets a hash of it and gives it out once.
- No Windows crypto is involved.

The server is one dependency-free Node file plus an nginx site, in the repository's `server/` folder.
