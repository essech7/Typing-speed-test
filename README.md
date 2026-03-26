# ⌨️ TypeForge — Typing Speed Test

A sleek, terminal-inspired typing speed test with live WPM tracking, accuracy measurement, multiple modes, session history, and a mini bar chart. Built with pure HTML, CSS, and JavaScript — no frameworks, no dependencies.

---

## ✨ Features

### ⏱ Test Modes
| Mode | Description |
|---|---|
| **30s** | 30-second timed test |
| **60s** | 60-second timed test |
| **2min** | 2-minute timed test |
| **Words** | Type a full quote — no time limit |

### 📊 Live Stats
- **WPM** — updates in real time as you type
- **Accuracy** — correct / total keystrokes
- **Time left** — animated circular countdown ring (turns red under 10s)
- **Best WPM** — your personal best across all sessions

### ⌨️ Typing Experience
- Character-by-character highlighting: ✅ correct (green) · ❌ wrong (red)
- Blinking cursor follows your position
- **Backspace** support to correct mistakes
- Text blurs when focus is lost
- Click anywhere on the test area to focus

### ⌨️ Keyboard Shortcuts
| Key | Action |
|---|---|
| `Tab` | Restart test |
| `Tab` + `Enter` | Restart test |
| `Backspace` | Delete last character |

### 📈 Session History
- Stores last 20 results in `localStorage`
- **Mini bar chart** of last 10 WPM scores — best score highlighted
- Full history table: WPM, accuracy, mode, characters, date
- Clear history button

### 🌙 Dark / Light Mode
- Default: terminal green-on-black aesthetic with scanline overlay
- Light mode: clean forest green on off-white
- Preference saved to `localStorage`

---

## 🚀 Getting Started

No install needed:

```bash
git clone https://github.com/YOUR_USERNAME/typeforge.git
cd typeforge
open index.html
```

Or serve locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

---

## 🗂️ Project Structure

```
typeforge/
├── index.html   — Full app (HTML + CSS + JS in one file)
└── README.md
```

---

## 💡 How WPM is Calculated

The standard formula used by all major typing tests:

```
WPM = (correct characters / 5) / (elapsed time in minutes)
```

Where **5 characters = 1 word** (the industry standard). Only correctly typed characters count — errors do not contribute to WPM.

---

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| HTML5 | Structure |
| CSS3 | Terminal aesthetic, scanlines, animations, dark/light mode |
| Vanilla JavaScript | Typing engine, WPM calc, timer, history |
| SVG | Animated circular countdown ring |
| localStorage | Session history persistence |
| Google Fonts | JetBrains Mono + Unbounded |

---

## 📄 License

MIT — free to use and modify.
