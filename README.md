# CPAP Maintenance

A minimalist, phone-first tracker for CPAP upkeep: when each part was last cleaned or
replaced, and when it's due next. Everything runs in the browser — no account, no server,
no network calls.

## Deploying

Upload this whole folder as-is to any static host. On GitHub Pages:

1. Create a repository (or use an existing one) and upload the contents of this folder to
   the root of a branch — `index.html` must sit at the top level of what gets published.
2. **Settings → Pages**, set the source to that branch and `/ (root)`, save.
3. Open the published URL on your phone.

Nothing needs to be built or installed. It also works by opening `index.html` straight
from the filesystem, though the offline/home-screen features need it served over http(s).

## Add it to your phone's home screen

- **iPhone (Safari):** Share → *Add to Home Screen*.
- **Android (Chrome):** ⋮ menu → *Install app* / *Add to Home screen*.

It then opens full-screen like an app, and `sw.js` keeps it working with no signal.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The entire app — markup, styles, and logic in one file |
| `manifest.webmanifest` | Home-screen name, icon, and standalone display |
| `icon.svg` | App icon |
| `sw.js` | Service worker, for offline use (network-first, so updates still land) |
| `README.md` | This file |

## Using it

Items are sorted with the most urgent first. Each is color-coded on its left edge:
red = overdue, amber = due soon, green = fine, grey = never logged.

- **Done** — logs the task as done today and rolls the next due date forward.
- **Undo** — after tapping Done, a bar appears at the bottom for a few seconds with an
  Undo button. If you miss it, the entry can still be removed from the item's history.
- **⋯ (per item)** — opens the item: pick any past date and *Save this date* to backdate
  something you forgot to log, with shortcuts for yesterday / 2 days / 1 week ago. Below
  that is the full history, where any entry can be removed individually.
- **⚙️ (top right)** — settings.

Sheets close with the ✕ in their corner, by tapping the dimmed area behind them, or with
Escape on a keyboard.

Due dates are calculated from the most recent logged date, not from the previous due
date, so a late entry doesn't leave you permanently behind. Month intervals follow the
calendar (the 31st clamps to the last day of a shorter month).

## Settings

- **Intervals** — rename any item, switch it between Clean and Replace, and change the
  interval (a number plus days / weeks / months). Add your own items, or delete ones you
  don't use.
- **Flag as "due soon"** — how many days of warning before the due date turn an item
  amber. Default is 3.
- **Theme** — Auto (follows the phone), Light, or Dark.
- **Backup** — the app stores data in this browser's local storage only. That survives
  normal use but is lost if you clear site data, and it does not sync between devices or
  browsers. The backup box holds your whole dataset as text: copy it somewhere safe
  occasionally, and paste it back plus *Restore* to recover or to move to a new phone.

## Defaults

| Item | Action | Interval |
| --- | --- | --- |
| Humidifier tub | Clean | Weekly |
| Air filter | Replace | Monthly |
| Mask cushion | Replace | Every 2 months |
| Air tubing | Replace | Every 3 months |
| Humidifier tub | Replace | Every 6 months |

These are starting points — check them against your own machine's manual and adjust in
settings if your equipment or supplier schedule differs.
