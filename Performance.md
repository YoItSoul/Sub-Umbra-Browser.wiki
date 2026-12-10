# Performance

- **Fast start-up:** about half a second from launch to a drawn new tab, and a new tab is ready at
  once.
- **Ad blocking without the cost:** page and shared-worker requests are checked against the ad list in
  a hash set, not one engine filter per server (which took about 4 seconds per tab and froze the
  window). Service workers are left alone, since intercepting them breaks some sites (YouTube).
- **Sleeping tabs:** background tabs freeze after 15 minutes and unload after an hour (memory freed,
  reloaded on click, back/forward history lost). Tabs playing audio never do. Under memory pressure
  (90%), the least recently used background tab unloads.
- **Keep-awake sites** (padlock panel or Settings, Performance) never sleep, unload or drop to low
  memory, and are loaded at start-up so their calls and notifications work.
- **Preconnect:** while an address or search is typed, Umbra opens the connection before Enter.
- **Cache limits** (Settings, Performance, default 250 MB): the engine's disk cache by size, and
  sites' offline copies (which Gmail, YouTube and Office fill to hundreds of MB) are cleared at
  start-up once over the limit. Cookies, site storage and service workers stay, so nobody is signed
  out.
- **Light page scripts:** the sign-in detector only measures fields that could be a sign-in, and only
  in the visible tab; the new-tab clock wakes once a minute.
