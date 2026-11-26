# Touch Grass Tab: a Momentum Dash replica

> **Project 1 of 3** in our *Programming with AI* submission.
> **1 · Momentum Dash replica (this repo)** ·
> [2 · Books to Scrape](https://github.com/jacopolorenzetti05-cmd/Book-Scraper) ·
> [3 · TVmaze API](https://github.com/jacopolorenzetti05-cmd/couch-control)

| | |
|---|---|
| **Status** | ✅ Complete: Chrome extension (Manifest V3), 23 static checks + 47 end-to-end checks, all passing |
| **Try it in 2 minutes** | [Download ZIP](https://github.com/jacopolorenzetti05-cmd/momentum-chrome-extension/archive/refs/heads/main.zip) → `chrome://extensions` → Developer mode → **Load unpacked** → pick the `extension` folder → open a new tab |
| **Product doc** | [docs/PM-DOC.md](docs/PM-DOC.md): user stories, 16 acceptance criteria, risks, demo script |
| **Audit** | [AUDIT.md](AUDIT.md) |

![New tab with clock, greeting, three main quests ticked off and a side-quest list](docs/screenshots/home-with-side-quests.png)

---

## Purpose

Our version of the [Momentum](https://momentumdash.com) new-tab extension, redesigned for
students who need both **focus** and a **proper break**. Every new tab in Chrome shows:

| Feature | What it does | Where |
|---|---|---|
| Clock + greeting | Time and a personalised greeting | Centre |
| **Main quests** (max 3/day) | Momentum's "main focus", up to three. Ticking them earns *aura* and a streak. | Centre |
| Side quests | A lighter to-do list | Under the main quests |
| **Lock In** timer | 15 / 25 / 45-minute focus session with a notification at the end | Dock |
| **Break Room** | Four 5-minute mini games: Snek, Reflex, Vibe Ball, Grass Quest | Dock |
| **Vibes** | 8 background sounds (lo-fi, boom bap, trap, rain, ocean, fire…) generated live | Dock |
| Aura, rank, streak | Gamified progress | Top left |
| Meme card + Gregory the frog | Light humour | Top right / bottom right |
| **Boss key** `B` | Instantly swaps the page for a fake corporate document | Keyboard |
| **Zen** `Z` / Full screen `F` | Hide everything except the clock and quests | Keyboard or dock |

## Data collection

**Not applicable: the extension collects no external data and makes zero network requests.**
This is a design principle (see PM-Doc §3) and is checked automatically.

- All text (greetings, memes, quests, ranks) is bundled in `extension/js/slang.js`.
- All sound is **synthesised** in the browser with the Web Audio API, so there are no audio files and no downloads.
- The only input is what the user types: their name, quests and side quests.
- `npm run check` fails the build if any `fetch`, remote URL, remote script, style or font appears.
  The e2e test confirms **0 outside requests** in a real browser.

## Data persistence

| What | Where | Why |
|---|---|---|
| Name, today's quests, side quests, aura, streak, best game scores, active timer, settings | `chrome.storage.local` | Survives restarts, stays **on this device only**, needs only the `storage` permission |
| Same, when `newtab.html` is opened as a plain web page (development) | `localStorage` key `tgt` | Fallback so the page still works outside Chrome |
| Focus-end and hourly hydration reminders | `chrome.alarms` (background service worker) | Fire even when the tab is closed |

Nothing is synced or sent anywhere. **Settings → Reset** wipes everything.

## User interaction

1. Install (see Setup), then **open a new tab**. Enter your name once.
2. Type up to **three main quests** for the day and press Enter. Tick them off for +30 aura each,
   plus a +20 bonus for clearing the board. Your streak grows each day you finish one.
3. Add **side quests** underneath for smaller tasks.
4. Use the dock at the bottom: **Lock In** (focus timer), **Break Room** (games), **Vibes** (sounds),
   **Zen**, **Full screen**.
5. Keyboard: `B` boss key, `Z` zen, `F` full screen, `Esc` closes any panel.

| Lock In timer | Break Room: Snek |
|---|---|
| ![Lock In dialog with a 25 minute countdown](docs/screenshots/focus.png) | ![Snek game](docs/screenshots/snake.png) |
| **Vibes** | **Boss key** |
| ![Vibes dialog with 8 sounds and a volume slider](docs/screenshots/vibes.png) | ![Fake corporate document](docs/screenshots/boss-key.png) |
| **Zen mode** | **First run** |
| ![Only the clock and quests visible](docs/screenshots/zen.png) | ![Home after entering a name](docs/screenshots/home.png) |

*All screenshots were captured automatically by `npm run e2e`, running the real extension in Chromium.*

## Setup

**To use it:** Google Chrome (or another Chromium browser). No account, server, key or internet needed.

1. Download the [ZIP](https://github.com/jacopolorenzetti05-cmd/momentum-chrome-extension/archive/refs/heads/main.zip) and unzip it, or `git clone https://github.com/jacopolorenzetti05-cmd/momentum-chrome-extension`.
2. Open `chrome://extensions` and switch on **Developer mode** (top right).
3. Click **Load unpacked** and select the **`extension`** folder (not the repo root).
4. Open a new tab. Chrome may ask whether to keep the new new-tab page: choose **Keep it**.

**Permissions requested:** `storage` (save your data), `alarms` (timer and reminders),
`notifications` (timer-finished message). No host or tab permissions.

**To run the checks (developers):** Node 20+.

```bash
npm run check   # 23 static checks: Manifest V3, minimal permissions, no network code, syntax
npm run e2e     # loads the extension in Chromium, walks every acceptance criterion, saves screenshots
```

`npm run e2e` needs Playwright and Chromium once: `npm i -g playwright && npx playwright install chromium`.
GitHub Actions runs `npm run check` on every push to `main` (`.github/workflows/ci.yml`).

**Customise the voice:** all jokes, greetings, memes, ranks and colours are in
`extension/js/slang.js`. Edit it, then press reload on `chrome://extensions`.

### Project layout

```
extension/            the Chrome extension (load this folder)
  manifest.json       MV3, overrides the new tab, 3 permissions
  newtab.html         the page;  css/style.css  the look
  js/app.js           state, quests, aura, timer, panels, keyboard
  js/games.js         Snek, Reflex, Vibe Ball     js/audio.js   Web Audio synth
  js/boss.js          boss-key document           js/slang.js   all copy
  background.js       service worker: alarms + notifications
scripts/              check.mjs (static), e2e.mjs (browser), make-icons.mjs
docs/                 PM-DOC.md, screenshots/
```

## Learning

> *Team note: these points come from the PM-Doc, the code and the commit history. Each of us should
> be able to explain them in our own words.*

- **What we learned.** Writing a PM-Doc with numbered **acceptance criteria** before coding made
  "done" measurable. Each AC-number now maps to an automated check in `scripts/e2e.mjs`. We also
  learned how a Manifest V3 extension is structured: a page, a service worker and the minimum permissions.
- **Challenge 1: timers in Manifest V3.** A focus timer that lives in the page stops when the tab
  closes, and MV3 background service workers are shut down when idle, so `setTimeout` there doesn't
  work either. We used the `chrome.alarms` API: the page sends the end time to the worker, Chrome
  wakes it at that time, and it shows a notification.
- **Challenge 2: sound with zero network requests.** Our privacy rule ruled out streaming or bundling
  music, so `js/audio.js` synthesises every vibe (drums, pads, rain, noise) with the Web Audio API.
  The e2e test records each one and checks it's audible and doesn't clip.
- **Challenge 3: the first sound engine wasn't good enough.** The commit history shows we rebuilt it
  once (`Put side quests on the main page and rebuild the sound engine`) after testing it.

## Limitations and assistance

**Limitations**

- Not published on the Chrome Web Store. It installs as an unpacked developer extension.
- Chrome/Chromium only (uses `chrome.*` APIs and `chrome_url_overrides`).
- Data is per device: no sync between computers.
- Not covered by automated tests: the real OS notification when a timer ends, and how the sounds
  feel on real speakers (only their levels are measured).
- `npm run e2e` runs locally, not in CI, because it needs a browser.
- No real weather or background photos, unlike the original Momentum, because of the no-network rule.

**Assistance**

- **AI:** Claude Code (Anthropic) wrote most of the extension code and tests from our PM-Doc.
  The three commits authored `Claude` in the history are AI-generated. We wrote the product
  direction, reviewed and tested the results, and asked for changes (for example the sound rebuild and the
  3-quest limit). During the handover Claude Code ran the publication audit ([AUDIT.md](AUDIT.md))
  and rewrote this README.
- **Inspiration:** [Momentum Dash](https://momentumdash.com), recreated with our own design and content. No code or assets copied.
- **Docs used:** Chrome Extensions docs (Manifest V3, `storage`, `alarms`, `notifications`), MDN Web Audio API, Playwright docs.
- **Licence:** MIT ([LICENSE](LICENSE)).
