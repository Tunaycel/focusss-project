# focusss

A 25-minute Pomodoro timer with a task list, installable as an app and working offline.
One HTML file, a service worker, and a manifest — no build step, no dependencies, no framework.

**[focusss-project.vercel.app](https://focusss-project.vercel.app)**

---

## How it's built

The whole application is 548 lines of `index.html`: markup, styles and logic in one file. For
something this size that is the right shape — there is nothing to bundle, the browser makes one
request, and the service worker has a single asset to keep fresh.

**Offline** — `service-worker.js` precaches the shell on `install` (the page, manifest and two
icons) and serves cache-first on `fetch`, falling through to the network on a miss. The
`activate` handler deletes any cache whose name is not the current `odak-v1`, so a version bump
evicts the old one instead of leaving it to accumulate.

**Persistence** — tasks are serialised to `localStorage` on every mutation and rehydrated on
load. No accounts, no sync; the list belongs to the browser it was typed into.

**Install** — `manifest.json` declares `display: standalone`, portrait orientation, and both
icons as `purpose: "any maskable"` so Android crops them to the launcher's shape instead of
letterboxing a square.

---

## Known limitations

- The countdown is a `setInterval` decrementing a counter, so it drifts. Browsers throttle
  timers in background tabs, which means a Pomodoro run with the tab hidden finishes late.
  Deriving remaining time from a start timestamp on every tick would fix it.
- The finish signal is `alert()`, which does nothing if the tab is not focused. The Notification
  API is the correct tool here.
- Cache-first applies to the document too, so a deployed change is only picked up after the
  service worker updates. Network-first for the HTML and cache-first for the icons would behave
  better.
- Break intervals and long-break cycles are not implemented — it is the 25-minute half of the
  technique only.

## Running it

Any static server works, since there is nothing to build:

```bash
python -m http.server 8000
```

Service workers require a secure context, so `localhost` or HTTPS — opening `index.html`
directly from the filesystem will load the page but not register the worker.
