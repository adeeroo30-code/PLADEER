# Adeer's P&L — Setup Guide

## How to get this on your iPhone in 3 steps

### Step 1 — Put the files on GitHub Pages (free hosting)

1. Go to **github.com** and sign in (or create a free account)
2. Click the **+** icon → **New repository**
3. Name it: `adeers-pnl`
4. Make it **Public**
5. Click **Create repository**
6. Click **uploading an existing file**
7. Upload all 3 files: `index.html`, `manifest.json`, `icon.svg`
8. Click **Commit changes**

### Step 2 — Enable GitHub Pages

1. Go to your repo → **Settings** → **Pages** (left sidebar)
2. Under "Source" select **Deploy from a branch**
3. Choose **main** branch → **/ (root)** → **Save**
4. Wait ~60 seconds, then your app is live at:
   `https://YOUR-USERNAME.github.io/adeers-pnl`

### Step 3 — Add to iPhone Home Screen

1. Open **Safari** on your iPhone (must be Safari, not Chrome)
2. Go to your URL: `https://YOUR-USERNAME.github.io/adeers-pnl`
3. Tap the **Share** button (box with arrow pointing up)
4. Scroll down and tap **Add to Home Screen**
5. Tap **Add**

Done! You now have a native-feeling app icon on your home screen.

---

## Features
- Weekly P&L tracking with navigation between weeks
- Add stock positions with entry/exit prices — P&L auto-calculated
- Sparkline chart per week
- Week notes for journaling
- All weeks history view
- Stats page: all-time P&L, win rate, best/worst week, most traded stock
- Data saved locally on your device (no account needed)

## Notes
- Data is stored in your browser's localStorage — it stays on your device
- Works fully offline after first load
- If you clear Safari data, the journal data will be cleared too
