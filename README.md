# Vandana's Travelling with DesiSwad — Website 🌏🍴

A simple, fast, no-build website for the YouTube channel [@Vandanastravellingwithdesiswad](https://www.youtube.com/@Vandanastravellingwithdesiswad/shorts), built with plain HTML/CSS/JS so it can be hosted for free on GitHub Pages.

## What's inside
- `index.html` — the whole page (hero, about, latest Shorts embed, channel highlights, follow/subscribe section)
- `style.css` — all styling (desi truck-art inspired look: marigold, sindoor red, peacock teal, scalloped dividers)
- `script.js` — small helper for the mobile menu and footer year
- The "Latest Shorts" section automatically pulls the channel's newest uploads via YouTube's embed player, so you never have to update video links manually.

## How to put this on GitHub Pages

1. **Create a new repository** on GitHub (e.g. `vandana-desiswad-travels`). Keep it public.
2. **Upload these three files** (`index.html`, `style.css`, `script.js`) to the repository:
   - Easiest way: on the repo page, click **Add file → Upload files**, drag in the files, then **Commit changes**.
3. **Turn on GitHub Pages**:
   - Go to the repo's **Settings** tab → **Pages** (left sidebar).
   - Under "Build and deployment" → **Source**, choose **Deploy from a branch**.
   - Branch: `main`, Folder: `/ (root)` → **Save**.
4. Wait about a minute, then refresh the Pages settings screen. GitHub will show your live link, something like:
   `https://your-username.github.io/vandana-desiswad-travels/`
5. Open that link — your site is live! Share it anywhere (Instagram bio, YouTube channel description, etc.)

## Customizing

- **Colors / fonts**: edit the `:root` variables at the top of `style.css`.
- **Text**: edit the copy directly inside `index.html` — everything is in plain, readable sections.
- **Instagram link**: currently points to `https://www.instagram.com/vandanaspalette` — update if it changes.
- **Subscribe/Shorts links**: point to the real channel already, no changes needed unless the handle changes.

## Notes
- No build tools, frameworks, or installs required — it's just static files.
- Works on both desktop and mobile (fully responsive).
- If you'd rather use a custom domain later, GitHub Pages supports that too from the same Settings → Pages screen.
