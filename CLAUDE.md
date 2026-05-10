## What this is

A single-file web app with three modes: **mechanical keyboard sound tester** (Cherry MX Blue, Red, Brown, Topre, etc.), **virtual piano** (Grand Piano, Electric Piano, Organ, Synth, Bell), and a **keyboard reaction game** (Key Rush, Speed Run, Precision). Hosted on GitHub Pages.

**Live site:** https://faisaltheparttimecoder.github.io/KeyJam/

## Project shape

```
.
├── index.html                  ← the entire app (HTML + CSS + JS in one file)
├── README.md                   ← user-facing docs
├── CLAUDE.md                   ← this file
└── .github/
    └── workflows/
        └── deploy.yml          ← GitHub Actions → GitHub Pages deployment
```

No build step, no `package.json`, no dependencies, no framework.

## Core architecture

### The "no audio files" trick

Sounds are **synthesized live in the browser** via the Web Audio API. There are no `.mp3` or `.wav` files anywhere. This is why the whole app fits in one HTML file and loads instantly on GitHub Pages.

Every sound is built from two primitives:

- **`playNoise(duration, filterType, freq, q, gain)`** — filtered white noise burst, used for the mechanical click/thock
- **`playTone(freq, duration, gain, type)`** — oscillator (sine, square, triangle, sawtooth), used for tonal content

Switch sounds use multiple layered calls (attack transient + housing resonance + sub thud). Each switch also has a matching entry in the `releases` object played on `keyup`.

### Three modes, one keyboard

- **Mechanical mode**: every key plays the selected switch sound (attack on keydown, release sound on keyup). The QWERTY mockup flashes on press.
- **Piano mode**: specific keys play notes via `pianoMap`. Two octaves mapped across the bottom rows. A virtual piano renders below the QWERTY mockup; both flash together on press.
- **Game mode**: three mini-games on the QWERTY board. A key glows amber as the target; the player presses it before the per-key timer runs out. Game type is selected from `#gameTypeBar` (replaces the switch bar in this mode).

The `pianoMap` object is the source of truth for which keyboard key plays which musical note.

### Game mode details

Three game variants controlled by `gameType`:

| Variant     | Lives | Speed-up                   | Timeout penalty | Wrong key penalty |
| ----------- | ----- | -------------------------- | --------------- | ----------------- |
| `keyrush`   | 3     | yes (−55ms/hit, min 600ms) | −1 life         | none              |
| `speedrun`  | none  | no (fixed 2500ms)          | skip to next    | none              |
| `precision` | 5     | no (fixed 2500ms)          | −1 life         | −1 life           |

Key game functions: `startGame()`, `endGame()`, `pickNextKey()`, `tickTimer()` (rAF loop), `missedKey()`, `hitGameKey()`, `wrongKeyPrecision()`.

### Octave shifting

The `pianoMap` only spans 2 octaves. Users shift the window with `−` and `+` keys (or on-screen buttons). The `octave` variable holds the base; `octaveOffset` in each map entry is added on top.

### Key sections inside `index.html`

Structure top-to-bottom: `<style>` → rotate-prompt overlay → mode toggle → switch/instrument/game-type bars → keyboard display → piano display → octave control → `<script>`.

Inside the script (single IIFE):

| Section                   | What it does                                                                  |
| ------------------------- | ----------------------------------------------------------------------------- |
| `layout` array            | Defines the QWERTY mockup rows                                                |
| `pianoMap` object         | Maps keyboard keys → musical notes                                            |
| `noteFreq()`              | Converts note name + octave → Hz (A4 = 440)                                   |
| Build mechanical keyboard | Renders QWERTY mockup from `layout`                                           |
| Build piano               | Renders white keys, then black keys (positioned absolutely)                   |
| `positionBlackKeys()`     | Re-positions black keys using actual rendered element widths                  |
| `switches` object         | Multi-layer sound recipe per switch type                                      |
| `releases` object         | Keyup sound recipe per switch type                                            |
| Game logic                | `startGame`, `endGame`, `pickNextKey`, `tickTimer`, `missedKey`, `hitGameKey` |
| `playPianoNote()`         | Synth recipe per instrument                                                   |
| Event listeners           | Mode toggle, switch/instrument/game-type selection, keydown, keyup, click     |

## Gotchas worth knowing

### Black key positioning

Black keys use `position: absolute` with `left: Npx` calculated from white-key widths. **The piano starts hidden**, and `offsetWidth` returns 0 on hidden elements. `positionBlackKeys()` runs inside `requestAnimationFrame` after piano mode activates and on `window resize`. It reads the actual rendered `offsetWidth` of a black key element (not a hardcoded breakpoint value) so it stays correct at any viewport size.

### Audio context unlock

Browsers block audio until the user interacts (anti-autoplay policy). The first click or keypress calls `ensureCtx()` to create and resume the `AudioContext`. Don't attempt to play sounds before this — they fail silently.

### Octave shift keys

Octave shift uses `−` and `=`/`+`. When changing this, update: (1) the keydown handler, (2) the hint text in piano mode, (3) the `<kbd>` elements next to the octave badge.

### Don't reach for `localStorage`

Zero persistence by design. `localStorage` is fine on real GitHub Pages but can fail in some preview environments — test in a real browser if you add it.

### Responsive breakpoints

Two responsive media queries:

- `@media (max-width: 600px)` — portrait phones: shrinks key sizes, `bkw` in `positionBlackKeys` falls back to 22px
- `@media (orientation: landscape) and (max-height: 480px)` — landscape phones: aggressive vertical compaction, hides subtitle, shrinks all spacing and key sizes to fit ~375px height; `positionBlackKeys` reads actual DOM width so stays in sync automatically

When changing key dimensions, check both breakpoints.

### Game mode and the switch bar

In game mode, `#switchBar` is hidden and `#gameTypeBar` is shown instead. The mode toggle handler drives this. `gameActive` is checked before allowing game type changes — clicking game type buttons while a game is running is a no-op.

## Adding new things

**New mechanical switch:**

1. Add a button in `#switchBar` with `data-switch="myname"`
2. Add an entry in `switches`: `myname: () => { playNoise(...); playTone(...); }`
3. Add an entry in `releases`: `myname: () => { ... }` (keyup sound)

**New instrument:**

1. Add a button in `#instrumentBar` with `data-instrument="myname"`
2. Add an `else if (instrument === "myname")` branch in `playPianoNote()`

**New game type:**

1. Add a button in `#gameTypeBar` with `data-gametype="myname"`
2. Add a description in `gameDescriptions`
3. Add branching logic in `startGame()`, `missedKey()`, and `hitGameKey()` where `gameType === "myname"`

**More piano keys:** extend `pianoMap`. The on-screen piano auto-renders 2 octaves — expanding the range requires updating the white/black key generation loops too.

## Style choices to preserve

- Single-file architecture. Don't split into separate `.js` / `.css` files.
- No dependencies, no CDN scripts. Everything inline.
- Dark UI with `#4f46e5` (indigo) as accent — active states, key flashes, octave badge, game score.
- `vary(base, pct)` adds pitch randomisation to switch sounds so repeated presses don't sound robotic. Piano notes intentionally don't vary so they stay in tune.
- Game target key: amber `#f59e0b`. Miss flash: red `#ef4444`.

## Testing locally

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`. No build, no watcher — just refresh after edits.

## Deploy

The repo includes `.github/workflows/deploy.yml` which deploys automatically on every push to `main` using the official GitHub Pages Actions.

**First-time setup:** go to repo **Settings → Pages → Source → GitHub Actions**, then push to `main`.
