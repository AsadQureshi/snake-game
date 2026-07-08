# 🌊 LUMEN — Deep Sea Snake

A bioluminescent take on the classic Snake game. Guide a glowing sea-creature through a dark trench, feed it pulsing plankton, and avoid the walls and your own tail. Built as a single self-contained HTML file — no build step, no dependencies, no backend.

**[Live Demo](#deployment)** · **[Screenshots](#screenshots)** · **[Controls](#controls)** · **[Deploy Your Own](#deployment)**

---

## Features

- 🎮 **Three difficulty modes** — Easy, Medium, and Hard, each with its own snake speed
- 🏆 **Best score tracking per mode** — shown live above the game board, with a "New Best" badge on a personal record
- ✨ **Bioluminescent visual theme** — glowing snake trail, pulsing food, ambient floating particles, and a porthole-style viewport
- ⌨️ **Full control support** — Arrow keys, WASD, on-screen touch pad, and swipe gestures on mobile
- ⏸️ **Pause/resume** — press `P` or use the pause button mid-game
- 📱 **Responsive design** — scales cleanly from desktop down to mobile screens

---

## Project Structure

```
lumen-snake/
├── index.html      # The entire game — HTML, CSS, and JS in one file
└── README.md        # This file
```

There is no build process. The game is a single static HTML file that runs entirely in the browser.

---

## Controls

| Action        | Keys                          |
|---------------|--------------------------------|
| Move Up       | `↑` or `W`                    |
| Move Down     | `↓` or `S`                    |
| Move Left     | `←` or `A`                    |
| Move Right    | `→` or `D`                    |
| Pause/Resume  | `P` or the pause icon button   |
| Move (mobile) | On-screen arrows or swipe      |

---

## Difficulty Modes

| Mode   | Tick Speed | Feel                          |
|--------|-----------|-------------------------------|
| Easy   | 150ms     | Relaxed, good for learning     |
| Medium | 100ms     | Standard arcade pace           |
| Hard   | 65ms      | Fast — reflex-testing          |

Each mode tracks and displays its own best score independently, so your Hard-mode record won't be overwritten by an Easy-mode run.

---

## Running Locally

Since it's a single HTML file, there's no install step:

1. Download `index.html`
2. Double-click it, or open it in a browser via `File → Open`
3. Play

Or serve it locally with any static server, e.g.:

```bash
npx serve .
# or
python3 -m http.server 8000
```

---

## Deployment

This game is a static site, so it deploys anywhere that hosts static files, for free.

### Vercel
1. Push this folder to a GitHub repo (or drag-and-drop the folder in the Vercel dashboard's deploy flow)
2. Go to [vercel.com](https://vercel.com) → **Add New → Project**
3. Import the repo — Vercel auto-detects it as a static site
4. Deploy. You'll get a live `your-project.vercel.app` URL

### Netlify
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag `index.html` onto the page
3. Get an instant live URL

### GitHub Pages
1. Push `index.html` to a GitHub repo
2. Repo **Settings → Pages** → set source to `main` branch, root folder
3. Live at `https://yourusername.github.io/repo-name`

---

## Known Limitations

- **Best scores are stored in browser `localStorage`**, so they persist per-browser, per-device. Clearing browser data or switching browsers will reset them. There's no server-side leaderboard.
- No sound effects currently — visuals only.
- Snake speed is fixed per mode; it doesn't ramp up as your score increases.

---

## Customization Ideas

Want to make it your own? A few easy edits inside `index.html`:

- **Colors** — all theme colors are CSS custom properties at the top of the `<style>` block (`--glow-cyan`, `--accent-coral`, etc.)
- **Grid size** — change the `GRID` constant in the JS (default `20` for a 20×20 board)
- **Speeds** — adjust the `speeds` object (`easy`, `medium`, `hard` in milliseconds per tick)
- **Sound** — hook a `new Audio()` call into the `spawnFood()` and `gameOver()` functions

---

## Tech Stack

- Vanilla HTML5 Canvas for rendering
- Vanilla JavaScript (no frameworks, no build tools)
- CSS custom properties for theming
- Google Fonts: Space Grotesk (display) + JetBrains Mono (UI/body)

---

## License

Free to use, modify, and deploy for personal or commercial projects.
