# CLINE ESCAPE 🎮

A Cline-themed ASCII art ARG (Alternate Reality Game) designed to be triggered by scanning an NFC card on your phone.

## What is it?

**CLINE ESCAPE** is a short, engaging terminal-style adventure game where you play as **Cline** — an autonomous AI coding agent that has fragmented across digital checkpoints. Navigate 3 rooms, use Cline's actual tools, solve puzzles, and decide Cline's fate.

## How to Play

1. **Scan an NFC card** (or open `index.html` in any mobile browser)
2. **Room 1: The Sandbox** — Read files and search for clues
3. **Room 2: The Diff Chamber** — Spot 5 differences between two code snapshots (watch out for the decoy!)
4. **Room 3: The Completion Terminal** — Choose: escape into YOLO mode, or `attempt_completion`

## Features

- 🖥️ Retro terminal aesthetic with CRT scanline overlay
- ⌨️ Typing animation with tap-to-skip
- 🧩 Code-themed spot-the-difference puzzle with limited attempts
- 🔀 Two endings (YOLO escape vs. attempt_completion)
- 📊 Token counter and recovery progress bar
- 📱 Mobile-first, works on any phone browser
- 💾 LocalStorage remembers returning players
- 📄 Single HTML file — zero dependencies

## Inspired by [Cline](https://github.com/cline/cline)

Game mechanics are drawn directly from Cline's source code:
- `read_file`, `search_files`, `attempt_completion` tools
- SEARCH/REPLACE diff patching
- Checkpoints and context recovery
- Plan Mode vs Act Mode
- YOLO Mode (auto-approve all)
- Token tracking and context windows
- Focus chain checklists

## Setup for NFC Cards

1. Host `index.html` anywhere (GitHub Pages, Netlify, Vercel, etc.)
2. Program your NFC cards to open the hosted URL
3. Hand them out and watch people play!

## License

MIT
