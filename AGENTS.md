# AGENTS.md

## What this is

A no-build static site: `index.html`, `styles.css`, `script.js`, `README.md`, `resume.pdf`.

There is **no Flutter or Dart here** despite the folder name — no `pubspec.yaml`, no Dart files. It is
a portfolio *for* a Flutter developer, written in plain HTML/CSS/JS. Don't reach for `flutter pub`.

`script.js` is one classic-script IIFE (no modules). `test-chip-drag.js` is the only test. There is no
bundler, linter, CI, or build output.

`package.json` / `package-lock.json` are vestigial — `@vercel/analytics`, added by Vercel's bot, and
nothing imports it. **`node_modules/` is committed and there is no `.gitignore`.** Don't run
`npm install`, add a `.gitignore`, or "tidy" `node_modules/`; you'll create a huge deletion commit.

## Run, verify, deploy

From the repo root:

```sh
python3 -m http.server 8000      # http://localhost:8000 — use HTTP, not file://
node test-chip-drag.js           # only after touching the hero-chip drag code (§12)
```

Verification is a browser plus that one test. Push to `master` and Vercel rebuilds
(<https://flutter-portfolio-hazel.vercel.app/>). No build step anywhere.

## Formatting

`index.html` follows Prettier with `--single-quote`: 2-space indent, 80 columns, double-quoted
attributes, single quotes inside inline JS. There is no Prettier config or local install, and the
defaults do not reproduce the file:

```powershell
npx prettier@3.3.3 --single-quote --check index.html
```

It fails on exactly two `.stats` lines (the `1+` / `6+` elements) that are intentionally left inline.
Any other reported diff is yours. Fix by hand — a whole-file `--write` reformats unrelated lines and
swamps the change.

## The HTML ↔ JS contract

Behaviour hangs entirely off IDs and data attributes in `index.html`. There is no data file,
templating, or JSON — content *is* the markup.

| Markup | Used by | Trap |
| --- | --- | --- |
| `.reveal` + optional `data-delay="1"`…`"5"` | §4 | CSS starts these at `opacity: 0`; only JS adds `.in`. If the IIFE throws early, the page is blank below the nav. A missing `IntersectionObserver` is fine — the `else` branch reveals everything. |
| `[data-count="42"]`, `[data-suffix="M+"]` | §6 | `textContent` is overwritten; the inner HTML text is ignored. |
| `.meter[data-level="95"]` | §7 | JS sets the width on `.meter-fill`; the visible `<b>95%</b>` is static — nothing syncs it, so update both by hand. |
| `.project[data-cat]` + `.filter[data-filter]` | §9 | Must match. A new category needs the button **and** every card's value; new non-active buttons ship with `aria-selected="false"`. |
| `#projectsGrid` | §9 | Filter clicks toggle `.filtered` on the **grid**, not just the cards. The bento span and desktop split only apply while it is absent, so dropping the id or class reflows every filtered view. |
| `.nav-link[href="#id"]` | §5 | A section id with no nav link is invisible to the scroll spy. `#home` has none, so nothing is active at the top of the page. |
| `#typed` | §8 | Empty element; the hero phrases live in `script.js`. |
| `#greeting` | §14 | Overwritten with a time-of-day phrase from the visitor's clock, re-checked every minute. Guarded; the HTML text is the no-JS fallback. |
| `.copy-btn[data-copy]` | §15 | Copies its own attribute — keep it equal to the `mailto:` address. Guarded. |

## script.js fragility

These are queried and used **without null checks**, in one IIFE with no try/catch: `#nav`,
`#menuBtn`, `#navLinks`, `#themeToggle`, `#contactForm`, `#formMsg`, `#name`, `#email`, `#message`,
`#year`. Rename or remove one and the script throws — everything after that line dies silently
(theme, reveals, counters, meters, typing, filters, form, year). Guarded and safe to rename: `#typed`
(§8), `#cursorGlow` (§11), `#greeting` (§14), `.copy-btn` (§15). Also assumed without checks at use
time: `#projectsGrid` on any filter click, a `.meter-fill` inside every `.meter`, and a `.field`
wrapper around each form input (the submit handler calls `input.closest('.field').classList`).

- The `<script src="script.js">` is the **last element in `<body>`** and must not gain `defer`. Moving
  it into `<head>` requires adding `defer` or nothing binds.
- Never call `localStorage` directly; use the `store` helper in §3. It throws `SecurityError` over
  `file://` and in some privacy modes, and a throw there blanks the page (see `.reveal` above).
- §9 deliberately does `remove('in'); void offsetWidth; add('in')` to replay the reveal transition on
  newly shown cards. Don't "clean that up".
- Sections open with `/* ---------- N. Name`. `test-chip-drag.js` slices §12 by the
  literal `/* ---------- 12.` and `/* ---------- 13.` headers, so **never renumber or insert**. Add
  new sections at the end; the current last one is §15.
- `reduceMotion` is read once from `prefers-reduced-motion` and gates reveals, typing, the chip drag
  and the cursor glow; `styles.css` has a matching `@media` block. If animation looks broken, check
  that emulation first.

## Projects grid and thumbnails

The seven cards are a **bento grid**, not a uniform row:

- `.projects-grid` is `repeat(3, minmax(0, 1fr))`. `.project.wide` spans two columns and
  `.project.full` spans all three; `.project.split` puts copy left / visual right via `order`, only
  inside `min-width: 961px`.
- `≤960px` drops to two columns (spanning cards still fill the row); `≤780px` is one column and the
  spans return to `auto`.
- `.projects-grid.filtered` switches to a **centred** `auto-fit` grid and every span resets to `auto`,
  so one or two surviving cards don't stretch across the page. Keep the `#projectsGrid` id and the
  `.filtered` toggle together. Seven cards + Yomi's double span + loader_gallery's and Penny Note's
  full rows are exactly four rows (row 1 Yomi + curved_toggle_tabs; row 2 Mini-Blog, Mari, Weather;
  row 3 Penny Note; row 4 loader_gallery); change the card count or spans and the bento stops being a
  rectangle.

Five cards preview **real app screenshots**: add `is-shots` to the `.project-thumb` and fill a
`.thumb-shots` overlay of `<img>`s. Keep the `.t-N` class — it becomes the dark tinted backdrop.

- **Shelf** (default — Weather, Mari): bottom-flush, equal shares, sized off the panel
  height so even a very tall 0.47-ratio phone shot can't overflow.
- **`.is-mixed`** (Mini-Blog): `.shot-row.is-wide` over `.shot-row.is-tall` — two web shots above two
  phone shots. The rows need `min-height: 0`; a flex item's automatic `min-height` otherwise defeats
  `flex-basis` and the shots shrink at narrow widths.
- **`.is-fan`** (Yomi): a tilting, overlapping deck of three, **only** inside the desktop split
  (`min-width: 961px` + `.projects-grid:not(.filtered)`). Everywhere else it is a normal shelf.
- **`.is-gallery`** (Penny Note): all nine screens in a wrapping flex grid — 5 per row in the
  desktop split, 9 across at `≤960px`, 5 again at `≤600px`. It is `position: static`, so
  `.project.penny .project-thumb` must keep `height: auto; padding: 0` (not the fixed 200px shelf);
  the 68px top padding clears the floating badges.

The two packages carry no app screenshots, so each keeps a coded mockup: `.mock.mock-tabs`
(folder-tab bar, indicator animates on card hover) and `.mock.mock-loaders` (ten loader tiles in a
5×2 board, paused until hover). Keep `.mt-*` / `.ln*` / `.ld*`.

Every card needs a `.t-N`; the next free class is `.t-8`. The class belongs to the project, not its
grid position: `.t-1` Yomi, `.t-2` Mari, `.t-3` Mini-Blog, `.t-4` curved_toggle_tabs, `.t-5` Weather,
`.t-6` loader_gallery, `.t-7` Penny Note.

Mockup colours are literal, never theme tokens — both scenes depict dark app UI, and the light theme
repoints `--mint`, `--flutter` and `--text-faint` to values that vanish on it.

## Assets

`images/` holds `icons/`, `logo/`, and one folder per app (`Blog/`, `yomi board/`,
`mari's nail salon/`, `weather_app/`, `penny_note/`). **Folder and file names contain spaces and an
apostrophe**, so always double-quote those `src` values in HTML/JS — single quotes break the path.
Don't rename them.

`images/logo/logo.jpg` is the source mark: a circular portrait badge on a white page (2048×2048
JPEG, no transparency). It is not referenced directly — the site ships derivatives only:

- `logo-128.jpg` — the nav `.brand-mark` `<img>` (displayed 38×38).
- `logo-alpha-64.png` — 64×64, white page keyed out; base64-embedded **inside `favicon.svg`**
  and used for the 30×30 `.app-avatar` in the phone mockup.
- `logo-alpha-320.png` — 320×320, same clipping; the 72×72 (56–64 on small screens) `.hero-avatar`
  beside the availability pill, so the portrait is part of the page and not just the chrome.
- `images/icons/favicon.svg` — primary icon. Self-contained (SVG-as-image forbids external refs) and
  switches its background plate with `prefers-color-scheme`.
- `favicon-32.png` / `apple-touch-icon.png` — raster fallbacks with the plate baked in.

Regenerate all derivatives together when `logo.jpg` changes, or the tab icon, nav mark and avatars
drift apart. Clip the alpha version to the badge's ellipse instead of thresholding white — the
portrait's own background is white too. Feather by one *output* pixel (`(2048/size)/rx`), not a fixed
fraction, or the 320px art gets a soft edge. Because nothing references `logo.jpg` by path, the
tree can be reorganised by updating the nav `<img>`, the hero/app avatars and the three `<link>`
hrefs in `<head>`.

`images/logo/career logo.jpg` is the uploaded original of that same artwork (byte-identical to
`logo.jpg`); keep it unless asked. Do not delete unused assets unprompted. Screenshots are heavy
(`Blog Side Bar.png` ≈ 690 KB) — compress new ones before adding a batch.

## Theming and content

`:root` in `styles.css` defines every colour, the gradient, both font stacks, `--radius` and
`--nav-h`. Light mode is a single `html[data-theme="light"]` override. `--nav-h` also drives
`scroll-padding-top` and the mobile menu offset, so anchors clear the fixed nav automatically.

`<html data-theme="dark">` is hardcoded, but §3 overrides it from `localStorage`, so a persisted value
beats the markup — the usual cause of "the theme I set in HTML isn't showing". It also puts the
localStorage read on the critical path: serve over HTTP, not `file://`.

`.marquee-track` moves `translateX(-50%)`, so its two halves (12 technologies each) must stay
**byte-identical** or the loop visibly jumps. `animation: slide` is `56s`; scale that duration with
the item count to keep scroll speed constant (it was `28s` with 6).

The persona is real — name, email, GitHub, LinkedIn, project repos, `resume.pdf`, and the `Digital
Base` experience entries. Don't rewrite those as placeholders; confirm before editing or reordering.
`README.md` is the user-facing doc for content and theming; keep it in sync when structure changes.

## Contact form

§10 POSTs to **FormSubmit** (`https://formsubmit.co/ajax/<address>`), a no-signup relay, so the site
still has no backend. Two behaviours the handler exists to absorb — "simplifying" them breaks it:

- FormSubmit answers **HTTP 200 even when it refuses**.
- Success is the **string** `"true"`, so `if (res.ok)` or `if (data.success)` reports a false success,
  because `"false"` is truthy. The handler compares `String(data.success) !== 'true'`.

The first submission ever made emails the owner a confirmation link; until it's clicked the relay
keeps refusing. Switching to Formspree or Web3Forms means changing `CONTACT_ENDPOINT` only.

## Vercel Analytics

A small inline, hostname-guarded block at the end of `<head>` injects it. It **must** stay injected:
`/_vercel/insights/script.js` is served only by Vercel's edge, so a static `<script src>` 404s on every
other host and in local dev — a 404 once mistaken for the blank-page bug. The `@vercel/analytics` npm
entry is *not* what loads it (it's ESM and would need the bundler this repo lacks). If you deploy off
Vercel, delete the block.
