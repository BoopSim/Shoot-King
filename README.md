# Court King 🏀

A free single-page basketball shooting game. Random shooting positions, distance-based meter speeds, 2/3 point shots, 20-shot rounds, streaks, and a local leaderboard.

## Play locally
Open `index.html` in your browser. No installation required.

## Publish on GitHub Pages (HTTPS)
1. Create a public GitHub repository.
2. Upload `index.html` to the repository root (and this README if desired).
3. In repository **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)` and save.
4. Open the GitHub Pages URL shown in Settings → Pages.

## Leaderboard limitation
Scores are stored in browser `localStorage`, so they are **not shared across players or devices**. A global leaderboard requires a backend such as Supabase or Firebase with abuse protection.
