# Parcel Panga 1.0

A 3D scooter delivery brawler. First to 2 deliveries wins.

## Deploy on GitHub Pages
1. Create a public repository, for example `parcel-panga`.
2. Unzip, then upload everything inside (including `lib/`) to the repository root. `index.html` must be at the top level.
3. Settings → Pages → Source: "Deploy from a branch" → `main`, `/ (root)` → Save.
4. Open `https://<username>.github.io/parcel-panga/` after the build finishes.

If `.nojekyll` is hidden on your computer and does not upload, the game still works.

## Controls
WASD/arrows ride and reverse, Shift drift, Space punch, E chappal, H horn, C camera, M mute, B glow, P pause. Touch screens have on-screen buttons.

## Credits and rights
- three.js r128, MIT licence (`lib/three-LICENSE.txt`).
- Sound clips are embedded in `index.html` (`const SFX`). Confirm you may distribute them before going public; to remove them, replace the object with `{}`.
