# 📊 Attendance Calculator

A fast, no-signup tool that tells you exactly where your attendance stands, how many classes you need to attend to hit your target, and how many you can safely miss.

Available in two flavours:

- **Web app** (`index.html`): a single-file, responsive UI with dark/light mode
- **CLI** (`code.py`): a colourful terminal version in Python

## ✨ Features

- Attendance percentage with an animated progress ring
- Custom target (65 / 75 / 80 / 85 % or any value from 1 to 99)
- "Attend the next **N** classes in a row" to reach your target
- "You can miss **N** classes" while staying at your target
- Status badge: Safe, Borderline, Below target
- Share results or download them as an image
- Dark and light themes (follows your system, with a manual toggle)
- Mobile friendly, no dependencies to install

## 🚀 Usage

### Web
Open `index.html` in any modern browser. No build step is needed.

To host it free on GitHub Pages: **Settings → Pages → Deploy from branch → `main` / root**.

### CLI
```bash
python code.py
```
Enter your total and attended classes and you'll get a colour-coded summary and recommendations.

## 🧮 How it works

Let `a` = attended, `t` = total and `p` = target %.

| Question | Formula |
|---|---|
| Classes to attend in a row | `n = ⌈(p·t − 100·a) / (100 − p)⌉` |
| Classes you can miss | `n = ⌊(100·a − p·t) / p⌋` |

Example: 30 attended out of 50 (60%) with a 75% target means attending the next **30** classes in a row gets you to 75%.

## 🗂 Project structure

```
Attendance-calculator/
├── index.html   # Web UI (HTML + CSS + JS in one file)
├── code.py      # Command-line version
└── README.md
```

## 🛠 Tech

HTML, CSS, vanilla JavaScript, [html2canvas](https://html2canvas.hertzen.com/) (for image export) and Python 3 (CLI).

## 👤 Author

**Hemanth Kumar** · [hemanthk.me](https://hemanthk.me) · [@Hemanth20044](https://github.com/Hemanth20044)

## 📄 License

Add a license of your choice (e.g. MIT) before sharing publicly.
