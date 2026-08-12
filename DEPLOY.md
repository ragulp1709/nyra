# Deploying NYRA Cosmetics to Vercel

This is a plain static site — one `index.html` plus an `images/` folder. There is no
build step, no dependencies, and no framework. Vercel serves the files as-is.

## Option A — Vercel CLI (fastest, no GitHub needed)

```bash
npm i -g vercel          # one time
cd /Users/ragul/Desktop/NYRA
vercel login
vercel                   # preview deploy, answer the prompts
vercel --prod            # production deploy
```

When it asks **"In which directory is your code located?"** answer `./`
and accept the detected framework of **Other**. Leave build/output commands empty.

## Option B — GitHub + Vercel dashboard (gives you auto-deploy on every push)

```bash
cd /Users/ragul/Desktop/NYRA
git init
git add .
git commit -m "NYRA Cosmetics site"
git branch -M main
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```

Then at vercel.com → **Add New → Project** → import the repo.
Framework Preset: **Other**. Build Command: leave empty. Output Directory: leave empty.

## After the first deploy — set the real domain

Three files carry a `REPLACE-WITH-YOUR-DOMAIN` placeholder or a relative URL that
must become absolute once you know the final domain (e.g. `nyracosmetics.com`):

| File | What to change |
|---|---|
| `robots.txt` | the `Sitemap:` line |
| `sitemap.xml` | the `<loc>` line |
| `index.html` | `og:image` must be a full `https://…/images/logo.png` URL, or WhatsApp/Facebook link previews will show no image |

Add the domain in Vercel under **Project → Settings → Domains**, then point your
registrar's DNS at Vercel as instructed there.

## What `vercel.json` does

- Caches everything under `/images/` for a year (they never change name-for-name).
- Sends standard security headers (`nosniff`, `SAMEORIGIN`, HSTS, referrer policy).
- `cleanUrls` so `/index.html` also answers at `/`.

## Local preview

```bash
cd /Users/ragul/Desktop/NYRA
python3 -m http.server 8000
# open http://localhost:8000
```
