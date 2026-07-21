# Jihan's Gym — Training Matrix

A dark, minimalist personal workout tracker. Installable as a PWA (Progressive Web App), works offline, and saves your progress locally in the browser — no backend, no sign-up, no server costs.

**Features**
- Full weekly training split (Push / Pull / Legs / Full Upper / Legs & Arms, plus rest days) — edit the `workoutData` array near the top of the `<script>` in `index.html` to make it your own
- Tap-to-complete exercise checklist with progress bar per day
- Rest timer (30s–5min presets, pause/resume)
- Per-day session notes
- Weekly auto-reset with a "last week" performance report and streak tracking
- Installable to your phone's home screen (Add to Home Screen), works offline after first load
- Swipe left/right (mobile) or arrow keys (desktop) to move between days

**Stack:** a static `index.html` + a precompiled `styles.css` (real Tailwind CSS build, not the CDN script), Font Awesome and Google Fonts loaded from CDN, vanilla JavaScript, `localStorage` for persistence. Nothing to install or build to *run* it — `styles.css` is already built and committed.

## Project structure

```
.
├── index.html          # the whole app
├── styles.css           # precompiled Tailwind CSS (see "Editing styles" below)
├── manifest.json        # PWA metadata (name, icons, theme colors)
├── service-worker.js    # offline caching
├── icons/                # app icons (generated dumbbell mark)
└── README.md
```

## Run it locally

Just open `index.html` in a browser — it works standalone. For the service worker (offline mode) to register, serve it over a local server instead of opening the file directly:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Host it on GitHub Pages

1. Create a new repository on GitHub (e.g. `jihans-gym`).
2. Push these files to the repo root:
   ```bash
   git init
   git add .
   git commit -m "Initial commit — Jihan's Gym training matrix"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. On GitHub, go to your repo's **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
6. Wait a minute, then visit `https://<your-username>.github.io/<your-repo>/`.

That's it — no build step needed since it's all static files.

## Editing styles

`styles.css` is a compiled build, not something to hand-edit — it only contains the utility classes actually used in `index.html`. If you add or change Tailwind classes (e.g. `bg-red-500`, a new `w-[123px]`), rebuild it:

```bash
npm install -D tailwindcss@^3
npx tailwindcss init
```

Then set `content: ['./index.html']` and copy the `theme.extend` block from below into `tailwind.config.js`:

```js
theme: {
  extend: {
    screens: { xs: '400px' },
    colors: { stark: '#ffffff', darkbg: '#000000', cardbg: '#111111', surface: '#0a0a0a' },
    fontFamily: {
      sans: ['Inter', 'sans-serif'],
      oswald: ['Oswald', 'sans-serif'],
      mono: ['JetBrains Mono', 'monospace'],
    },
  },
},
```

Rebuild with:

```bash
npx tailwindcss -i input.css -o styles.css --minify
```

(where `input.css` just contains `@tailwind base; @tailwind components; @tailwind utilities;`). Commit the updated `styles.css`.

## Notes

- Progress, notes, and streaks are stored in the browser's `localStorage` on whatever device/browser you use it on — they don't sync across devices and will be cleared if you clear site data.
- The service worker caches the app shell (HTML, manifest, icons) so it keeps working with no connection. It doesn't cache the Tailwind/Font Awesome/Google Fonts CDN files, so the very first load needs an internet connection.
- If you edit `index.html` after deploying, bump `CACHE_NAME` in `service-worker.js` (e.g. `v1` → `v2`) so returning visitors get the update instead of a stale cached copy.
