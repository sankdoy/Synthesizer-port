# EJ Synth (Web)

This repo contains:

- `docs/` — the web synth (`index.html`, `styles.css`, `engine.js`, `app.js`)

## Run locally

From the repo root:

```bash
cd docs
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Upload to a website

### Option A: GitHub Pages (recommended)

1. Create a GitHub repo and push this folder (you can keep the Max patch in the repo too).
2. In GitHub: **Settings → Pages**
3. Set **Source** to your default branch (often `main`) and **Folder** to `/docs`
4. Save — GitHub will show you the published URL.

### Option B: Put it inside your existing website

1. Copy the whole `docs/` folder into your website repo, e.g. `your-site/synth/`
2. Link to it: `/synth/`

If you want it embedded in a page:

```html
<iframe src="/synth/" style="width:100%;height:760px;border:0;"></iframe>
```

### Option C: Netlify / Vercel

- Set the publish/output directory to `docs`
- No build command needed (it’s plain static files)
