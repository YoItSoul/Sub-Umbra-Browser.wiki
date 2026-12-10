# Kid mode

One click turns it on (after a parent sets a family code); only the code turns it off. Umbra restarts
into a separate profile with its own tabs, history, bookmarks and cookies. Each side's tabs are saved
and come back the next time, and neither side's tabs use memory while the other is in use.

To manage kid mode from another computer, see [Family sync](Family-Sync).

## Approved sites only

Filters judge whole sites, and plenty of sites that pass a filter still talk about things kids
shouldn't stumble into. "Approved sites only" (on by default, and set by the under-6 and 6-to-12
presets) turns it around: nothing opens unless a parent approved it.

- **Starter sites:** well-known children's sites (PBS KIDS, Starfall, National Geographic Kids, NASA
  Space Place, Khan Academy, Code.org and others) to tick one by one. Nothing is approved until ticked.
- **Three sizes of approval:** a whole site, one YouTube channel, or a single page or video. Approving
  one Wikipedia article or one video doesn't open the rest of the site.
- **YouTube channels:** a channel approval covers the channel's own videos, checked before a video
  opens, including when YouTube switches videos without loading a page.
- **Ask a parent:** on a blocked page the child can press "Ask a parent". Requests wait in Settings,
  Kid mode, where a parent approves the site, just that page, or the channel, or declines.
- **Tiles for kids who can't read yet:** the new-tab page shows the approved sites as tiles with each
  site's own picture. A Home button next to Reload goes back to them from anywhere, and a blocked page
  offers "Go back", "My sites" and the same tiles, so a block is never a dead end.
- **Search:** only through Kiddle, a search engine for kids, and only if a parent approved it; its
  results still open only when approved.
- Embedded parts of an approved page (the same site, a YouTube player, "are you human" checks) load;
  anything else embedded does not. An approved site still gets the search-word and page checks.

With "Approved sites only" off, the new-tab page still shows tiles and a SafeSearch search box.

## Content filtering

In layers:

- CleanBrowsing Family DNS over HTTPS, with no fallback and no proxy: adult, gore, proxy and
  mixed-content sites don't resolve; Google, Bing and DuckDuckGo SafeSearch is forced.
- A built-in list of adult and shock sites and adult domains, checked on every page, frame and
  request; words in web addresses and searches; an optional social-media block.
- SafeSearch on Google, Bing, DuckDuckGo, Brave, Startpage and Yahoo; YouTube Restricted Mode (Strict).
- Page checks (adult rating tags, titles) after loading. A page caught this way may have shown for a
  moment, so it is logged as an exposure.
- Downloads are blocked, developer tools are off, and the vault isn't available.

Blocked pages say why in plain language. The parent, after entering the code, sees the address and
each specific reason without opening the page, and can allow the site. Blocked searches and exposures
appear as alerts with a badge. Kids can see their own history but not clear it.

## Locking the screen

"Lock the screen" (on by default) makes kid mode fill the screen: tabs and address bar stay, but Umbra
can't be minimized, moved or closed, other monitors are covered and the pointer stays on Umbra's
screen. If anything comes in front (the Start menu, Alt+Tab, another program), Umbra takes the screen
back within a quarter of a second. Saving, printing and uploading files are off, because each opens a
Windows file dialog that can start programs. The parent's code lifts the lock for 10 minutes.

### A kids' Windows account

Windows never lets a program block Ctrl+Alt+Del, and from there Task Manager can close Umbra. A kids'
Windows account closes that gap:

1. In your own (administrator) account, Settings, Kid mode: **Install Umbra for all accounts**
   (copies Umbra to Program Files; asks for your Windows password).
2. In Windows Settings, Accounts, Other users, add a standard local account for your child.
3. Sign in to that account, open Umbra from the Start menu, set the family code, and choose
   **Make this the kids' account** (asks for your Windows password again).

From the next sign-in, Umbra is that account's whole screen: no taskbar, Start menu or File Explorer,
and Task Manager, the registry editor and the command prompt are off by policy. If Umbra ever stops,
it starts again; closing it with the code signs out.

Policies are written to the child's account only, and Umbra refuses to do this to an administrator
account, so a forgotten code can never lock a parent out: sign in to your own account and remove the
child's account, or release it from inside with the code.

Umbra deliberately doesn't use a keyboard hook to swallow keys: that is how screen-locking ransomware
behaves.

Wrong codes lock out for 1 minute, doubling each time, even across restarts. The code is stored as an
Argon2id hash.

## Screen time and wellbeing

Defaults follow AAP and WHO guidance, with age presets (under 6, 6 to 12, 13+):

- **Daily limit** (school days and weekends). Time counts only while Umbra is in front and in use.
- **Bedtime:** screens off an hour before sleep, on again in the morning.
- **Breaks** every 20 to 60 minutes (look away, move, go outside). The break screen is a ring that
  empties as the break runs; the page comes back by itself. A parent can end a break early with the
  code.
- **When time is up,** browsing ends at a natural stopping point (when the video or sound ends, at
  most 10 minutes later), with a calm screen and no countdown. A parent can add 15 minutes or an hour.
- **"Take a breath":** a 10-second pause before habit-forming sites, with a "Never mind" button.
- **Calm YouTube:** no autoplay, Shorts open as normal videos, no recommendation feeds or end screens.
- Autoplay off everywhere; unread counts hidden from tab titles.
- Grayscale (evening or always, partial or full), evening dimming, warmer tones and larger text.
- The parent sees a week of usage by day and by site.

## Limits

No filter catches everything, and images are not analyzed ("Approved sites only" is the answer to
both). Kid mode protects Umbra only: other browsers need a kids' Windows account (above), Microsoft
Family Safety, or a filtering DNS on the router.
