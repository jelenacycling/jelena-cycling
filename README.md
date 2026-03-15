# My Love of Cycling

A personal cycling website featuring rides, adventures, and Strava stats.

## Project Structure

```
cycling-site/
├── index.html        # Main site (all CSS & JS inline)
├── vercel.json       # Vercel deployment config
├── public/
│   ├── hero.jpeg     # Hero image (IMG_3783)
│   ├── bike1.jpeg    # Amsterdam bikes (IMG_3571)
│   ├── bike2.jpeg    # Dutch village ride (IMG_3645)
│   └── strava.png    # Strava screenshot (IMG_3858)
└── README.md
```

## Deploy to Vercel

### Option A — Vercel CLI
```bash
npm i -g vercel
cd cycling-site
vercel --prod
```

### Option B — GitHub + Vercel Dashboard
1. Push this folder to a GitHub repo
2. Go to https://vercel.com/new
3. Import the repo
4. Framework Preset: **Other**
5. Root Directory: leave as-is (or set to `cycling-site/` if in a monorepo)
6. Click **Deploy** — done!

No build step required. Vercel serves `index.html` as a static site.
