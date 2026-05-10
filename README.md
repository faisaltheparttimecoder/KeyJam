<div align="center">

# ⌨ KeyJam

### _Type · Play · Listen_

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-Visit_Site-4f46e5?style=for-the-badge)](https://faisaltheparttimecoder.github.io/KeyJam/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![Made with Love](https://img.shields.io/badge/Made_with-❤️-red?style=for-the-badge)](https://github.com/faisaltheparttimecoder)

---

A browser-based keyboard sound toy — no installs, no audio files, just open and click.

</div>

---

## What it does

KeyJam has three modes, selectable from the toggle at the top:

<div align="center">

![App Screenshot](https://raw.githubusercontent.com/faisaltheparttimecoder/KeyJam/image/app.png)

</div>

### ⌨ Mechanical

Every key you press plays a synthesized mechanical switch sound. Pick your switch type from the bar below the toggle:

| Switch          | Character                |
| --------------- | ------------------------ |
| Cherry MX Blue  | Clicky, sharp snap       |
| Cherry MX Red   | Silent linear, soft thud |
| Cherry MX Brown | Tactile bump, mid-range  |
| Topre           | Deep rubber-dome thock   |
| Creamy          | Smooth, muted linear     |
| Holy Panda      | Tactile crack + thock    |
| Vintage Alps    | Razor-sharp clicky       |

### 🎹 Piano

Specific keys map to musical notes across two octaves:

| Keys              | Notes                       |
| ----------------- | --------------------------- |
| `Z X C V B N M`   | C D E F G A B (white keys)  |
| `S D G H J`       | C# D# F# G# A# (black keys) |
| `Q W E R T Y U I` | Upper octave white keys     |

Shift the octave up/down with `−` and `+` (or the on-screen buttons).

Five instruments: Grand Piano, Electric Piano, Organ, Synth, Bell.

### 🎮 Game

Three mini-games on the QWERTY board:

| Game         | Rules                                                                                        |
| ------------ | -------------------------------------------------------------------------------------------- |
| ⚡ Key Rush  | A key glows amber — press it before time runs out. Each hit speeds up the next key. 3 lives. |
| ⏱ Speed Run  | Score as many keys as possible in 30 seconds. No life penalty for timeouts.                  |
| 🎯 Precision | 5 lives, but pressing the _wrong_ key also costs one. Accuracy matters.                      |

---

## Running locally

No build step needed — just serve the file:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Refresh after any edits.

---

## Deploying to GitHub Pages

The repo includes a GitHub Actions workflow that deploys automatically on every push to `main`.

**First-time setup:**

1. Go to your repo → **Settings → Pages**
2. Under _Source_, select **GitHub Actions**
3. Push to `main` — the workflow handles the rest

The live URL will be `https://<your-username>.github.io/<repo-name>/`.

---

## Tech

- **Zero dependencies** — no npm, no bundler, no framework
- **Single file** — all HTML, CSS, and JS lives in `index.html`
- **Web Audio API** — all sounds synthesized in the browser; no audio files
- **GitHub Pages** — free static hosting, deploys in ~1 minute
