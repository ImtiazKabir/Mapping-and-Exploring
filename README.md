# Mapping & Exploration: an interactive lesson

A single-page, dependency-free website that teaches robot mapping and exploration with live, editable simulations:

- **Occupancy grids**: rasterize a floor plan at any cell size and hover to compare cells with the world.
- **Depth-sensor model**: aim the sensor, change range R and angle B, add or remove obstacles.
- **Two sensor models**: the simplest model and a cone model mapping the same walk.
- **Mapping algorithm**: step through Initialize → Update → Move → Repeat one phase at a time.
- **Frontier explorer**: pick a world, edit its walls, and watch frontier-based exploration finish the map.
- **Race**: random walk vs. depth-first search vs. frontier exploration in the same world.
- **Path planning**: click a goal and watch breadth-first search find the shortest path.
- **Sandbox**: draw your own world and robot start, choose a sensor model (simple, cone with adjustable range and field of view, or 360° ring) and a strategy (random walk, DFS, frontier), then run it. Finished runs go into a results table, and “Copy share link” puts the whole setup in the URL so students can share worlds.

Adapted from CSE 461 (Introduction to Robotics) lecture slides by Riad Ahmed, BRAC University.

## Files

```
index.html     the whole site (HTML, CSS and JavaScript inline)
assets/        three example map images
.nojekyll      tells GitHub Pages to serve files as-is
```

No build step. Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

## Deploy to GitHub Pages

1. Create a new public repository on GitHub, for example `mapping-exploration`.
2. Push these files to the `main` branch, at the repository root:

   ```bash
   git init
   git add .
   git commit -m "Interactive mapping and exploration lesson"
   git branch -M main
   git remote add origin https://github.com/<your-username>/mapping-exploration.git
   git push -u origin main
   ```

3. On GitHub, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/mapping-exploration/`.

## Notes

- Works on phones and tablets; simulations pause when scrolled off-screen.
- Respects the “reduce motion” setting: simulations start paused and can be stepped manually.
- The only external request is Google Fonts; without it the page falls back to system fonts.
