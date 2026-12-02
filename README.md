# Heartlux

Heartlux is a dating app with nobody on the other side. The twenty profiles are generated in your browser, a like turns into a match about one time in three, and the replies are canned. The interface around them is built in earnest: a swipe deck with real drag physics, chat, unmatch, block and report, and a data page that shows, exports and deletes everything the app has stored about you, because there is no server to keep it anywhere else.

Live at [abdimannor.github.io/heartlux](https://abdimannor.github.io/heartlux/). Swedish by default, with an English switch.

![The Discover view: stats for likes, matches and profiles seen, a filter button, and the top profile card with shared interests over a stacked deck](images/screenshot-wide.png)

## Try it

The fastest way in is "Testa demo" ("Try demo") on the start page. It creates a local demo account with preferences filled in, adds three example matches and opens Discover. If an account already exists in this browser, it asks before replacing it.

You can also register and go through the setup yourself: who you want to see (women, men or everyone), an age range, and interests from travel, music, fitness, cooking, books and art.

## What the app does

Discover deals twenty generated profiles (name, age, a Swedish city, bio, interests and a short prompt answer), filtered by your preferences and sorted by how many interests you share. Drag the card, or use the arrow keys: left passes, right likes, up opens the details. Undo takes back the last card. A filter sheet narrows the deck live by age, interests, city and whether the profile has a prompt answer, and remembers the setting; an empty deck offers a reset.

A match gets its own chat. Messages are stored per match and survive a reload. The chat suggests up to three openers built from what you share: the match's prompt answer, your common interests, their city. A typing indicator comes before the reply. The matches list can be searched by name or message text and shows the last message and an unread dot.

In your profile you can upload a photo, which is cropped to the card's 3:4 shape in the browser and never uploaded, or pick an emoji avatar. The generated profiles get SVG portraits drawn from a hash of the profile, so the same profile always has the same face. You write a bio and answer card prompts while a live preview shows your card.

## Safety without a server

Every match has a Safety menu with unmatch, block and report, and the chat adds "Before you meet": six plain tips for a first date and the Swedish emergency number. Unmatch and block ask first. A blocked profile disappears from Discover until you unblock it from your profile. A report needs a reason (fake profile or scam, harassment or threats, unwanted sexual content, seems to be under 18, something else), can block in the same step, and is saved in this browser. The button says "Spara rapporten", save the report, because nothing is sent anywhere, and the confirmation says so too.

The dialogs are native `<dialog>` elements opened with `showModal()`, so the page behind them is inert, and focus returns to the control that opened them. Results such as "blocked" are announced through a live region.

## Your data

Everything Heartlux knows about you (profile, photo, likes, matches, chats, blocks, reports and settings) lives in `localStorage`, with the photo in IndexedDB. Under Min profil > Din data you can:

- see what is stored right now, per category, with counts and an approximate size, read live from browser storage;
- export everything as one JSON file (schema version 1, with the photo as a data URL) and import it in another browser or on another device;
- delete everything: every `heartlux_` key, the photo database, the offline caches and the service worker, then back to the start page.

Import is strict. The file must come from Heartlux, have schema 1, contain a profile and stay under 8 MB. Every key must be on an allow-list and every value must pass a type check for that key. The photo must be JPEG, PNG or WebP, and its first bytes must match the format it claims. The photo is decoded before anything is written, and if a write fails halfway, the previous data and photo are put back. A confirm dialog shows what will be replaced. The export holds your chats and photo, so keep it somewhere private.

## How it is built

Plain HTML, CSS and ES modules, no framework and no build step. `index.html` holds every page as a section, and `showPage(id)` switches between them, with a View Transition where the browser supports one.

| Path | Job |
|---|---|
| `js/app.js` | One delegated listener maps `data-action` and `data-submit` names to handlers, then starts the app |
| `js/state.js` | `localStorage` keys and helpers, the in-memory session |
| `js/i18n.js` | Swedish and English strings, `t()`, translation by `data-i18n` attribute |
| `js/profiles.js` | Pure functions: profile generation, matching, compatibility, filters, canned replies |
| `js/photo-store.js` | The photo in IndexedDB |
| `js/timers.js` | Scoped timers that navigation can cancel |
| `js/motion.js` | The motion setting and its button |
| `js/dom.js` | `h()`, an element builder that sets text through `textContent` |
| `js/ui/` | One module per view or feature: discover, swipe, matches, chat, chat starters, filters, safety, data, profile, demo, match burst, language, theme, navigation |
| `sw.js`, `manifest.webmanifest` | Offline app shell and install metadata |
| `server.js` | A small Node static server for local use |

Some decisions worth reading the code for:

- No inline event handlers, no `style=""` attributes and no `innerHTML` assignments in the HTML or the modules. The only styles set from JavaScript are live values such as the card's position mid-drag. Usernames, bios and messages only reach the page through `textContent`, so a message cannot become markup. `scripts/smoke-test.js` makes `npm run check` fail if any of this slips, and also checks that every `data-action` has a handler, every translation key exists in both languages, every id the scripts look up exists in the HTML, and the service worker precaches every module.
- Every delayed callback runs in a named scope, a view or a single chat. Leaving a view cancels its scope, so a reply that was typing when you switched chats lands in the conversation it answers, and leaving Discover cancels a pending redirect.
- The swipe card follows Pointer Events with rotation and a stacked deck behind it. A release past 110 px always commits; a shorter drag commits if it was flung faster than 0.55 px/ms, and otherwise springs back.
- The service worker precaches the app shell, serves it cache first, and falls back to `index.html` for any page. Page requests ignore the query string, so a link with tracking parameters still opens offline.
- WebKit in private windows can refuse a Blob in IndexedDB. The photo store then keeps the photo as raw bytes instead.

## Motion

Motion is on by default for every visitor, including when the operating system asks for reduced motion. The pause button in the header turns it off. The choice is stored, and an inline script in `<head>` applies it before the first paint, so a visitor who turned motion off never sees a frame of it.

With motion on, the card springs and flies, the deck behind it shifts as you drag, pages blur out and rise in, sheets and dialogs slide in, and a match sets off a canvas burst of ninety hearts with a shockwave ring. With motion off, transitions take no time, the burst becomes a still glow around the match popup, and the typing dots stop.

## Running it

Node.js is required (CI uses version 22). The modules do not load from `file://`, so use the server:

```sh
npm ci
npm start          # http://localhost:8080
```

## Tests

```sh
npm run check                                  # syntax checks and scripts/smoke-test.js
npx playwright install chromium firefox webkit # once
npm run check:e2e                              # starts server.js and runs Playwright
```

The Playwright suite runs in Chromium, Firefox and WebKit. It drives registration, setup, Discover and the filter sheet, keyboard swiping and the drag threshold, chat (starters, persistence, search, unread dot, typing, a delayed reply staying in its own conversation), the profile editor and photo storage, unmatch, block, report and the tips, the data page (inventory, export and import round trip, corrupt photo, rollback after a failed write, unknown keys, delete everything), motion, offline reload and the demo button. The offline test is skipped in WebKit, which cannot reload offline through a service worker under Playwright. GitHub Actions runs both commands on pushes and pull requests to `master`.

## Limits

- There are no real accounts: one account per browser, and clearing site data deletes it.
- The password is stored in plain text in `localStorage`. That is acceptable for a concept and nowhere else. Do not use a real password here.
- Profiles, matches and replies are random. Matching goes no further than counting shared interests.
- Without a server there is no messaging between people and no moderation. Reports go nowhere.
- Accessibility has had one automated check outside the test suite (Lighthouse and axe-core on the landing page and the demo matches view, light and dark) and no screen reader testing.

MIT License, see [LICENSE](LICENSE).
