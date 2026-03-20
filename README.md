# Milestone 1 Setup

## How to Run

1. **Navigate to the project folder:**
   ```bash
   cd /Users/jerry/Downloads/cursor/Shooter-GAME
   ```

2. **Start a local server** (choose one):

   **Option A: Python 3**
   ```bash
   python3 -m http.server 8000
   ```

   **Option B: Node.js (with http-server)**
   ```bash
   npx http-server
   ```

   **Option C: VS Code Live Server**
   - Install "Live Server" extension
   - Right-click `index.html` → "Open with Live Server"

3. **Open in browser:**
   - Go to `http://localhost:8000` (or whatever port is shown)
   - The game should load and start immediately

## Milestone 1 — What's Implemented

✅ **Core Gameplay:**
- Parallax scrolling background (3 layers)
- Player ship moves freely (WASD or Arrow keys)
- Spacebar to shoot
- Single enemy type spawning from top
- Collision detection (bullets hit enemies, enemies hit player)
- Explosions on enemy death
- Hit flash when player is damaged

✅ **HUD:**
- Score counter (top-left)
- Lives counter (top-right)

✅ **Game States:**
- Game Over screen with final score
- Press R to restart

## Controls

| Key | Action |
|---|---|
| **↑/W** | Move up |
| **↓/S** | Move down |
| **←/A** | Move left |
| **→/D** | Move right |
| **Space** | Shoot |

## Known Limitations (M1)

- Only one enemy type
- No asteroids
- No power-ups
- No wave system
- No pause
- No high score tracking

These will be added in Milestones 2 & 3.

---

## Troubleshooting

**Assets not loading?**
- Make sure `Legacy Collection` folder is at the project root
- Check browser console (F12) for path errors

**Game not starting?**
- Ensure you're running from a local server (not file://)
- Check console for JavaScript errors

---

Ready to test? Start the server and open `http://localhost:8000` in your browser!
