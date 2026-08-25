# Wake Up Alarm Clock: Pro — marketing website

Static marketing site for the Android app **Wake Up Alarm Clock: Pro** (`com.edapp.wakeupalarm`).
No build step, no dependencies — plain HTML, one stylesheet, one script.

**Live:** https://edwardsundarsingh12-maker.github.io/WakeUpAlarmClockWeb/

## Pages

| File | What it is |
|---|---|
| `index.html` | Home — hero, features, challenges, workflow, benefits, screenshot carousel, FAQ, CTA |
| `whats-new.html` | Release notes timeline with client-side search |
| `privacy.html` | Privacy Policy, written from the app's actual data behaviour |
| `terms.html` | Terms of Service, including the alarm-reliability disclaimer |

## Files

```
index.html  whats-new.html  privacy.html  terms.html
styles.css              all design tokens live in :root
app.js                  nav toggle, sticky nav, reveal observer, carousel, changelog search, year
assets/
  icon.svg              app mark, derived from the launcher icon
  badge-googleplay.svg  generated Play badge
  app-1.jpg             home / alarm list
  app-2.jpg             dismiss challenge picker
  app-3.jpg             ringing — Meditation, flip clock over photo wallpaper
  app-4.jpg             ringing — Workout
  app-5.jpg             ringing — QR scan challenge
  og-image.jpg          social preview
.nojekyll               tells GitHub Pages to serve files as-is
```

## Design tokens

Palette is **gold + mint teal**: gold `#ffc005` / `#ffd76a` / `#b8862b` comes from the PRO ribbon on
the launcher icon, mint `#00d4aa` / `#56f0d5` is the app's own `Primary` and `Accent` from
`presentation/theme/Color.kt`. Every value is a custom property at the top of `styles.css` — retheming
means editing that one `:root` block plus the `rgba(255, 192, 5, …)` / `rgba(0, 212, 170, …)` glow
values and `assets/icon.svg`.

## What to swap before launch

1. **Play Store URL** — currently `https://play.google.com/store/apps/details?id=com.edapp.wakeupalarm`,
   which is correct once the app is published. Search and replace if the package ever changes.
2. **Screenshots** — drop new files over `assets/app-N.jpg` (portrait, roughly 1:2.16) and update the
   `alt` text and `figcaption` in the carousel in `index.html`.
3. **New release** — copy the `<article class="release">` block in `whats-new.html`, bump the version
   and date, and swap the tag (`new` / `improved` / `fixed`). Newest goes at the top of `.timeline`.
   Drop the `feature` class for a routine release so the timeline dot stays mint instead of gold.
4. **Legal dates** — update the "Last updated" line in `privacy.html` and `terms.html` whenever the
   text changes.

## Run it locally

```bash
python -m http.server 8080
# then open http://localhost:8080/
```

## Deploy

Pages is configured as **Source: Deploy from a branch → `main` / `/` (root)**. Pushing to `main`
publishes the site — there is nothing to build, and `.nojekyll` stops Jekyll from touching the files.

```bash
git add -A && git commit -m "Update site" && git push
```

### Optional: switch to GitHub Actions deployment

Branch deployment is enough for a static site, but if you'd rather deploy through Actions, create
`.github/workflows/pages.yml` with the contents below and set Settings → Pages → Source to
**GitHub Actions**. Note that pushing a file under `.github/workflows/` requires a personal access
token with the `workflow` scope (a token with only `repo` will be rejected).

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: .
      - id: deployment
        uses: actions/deploy-pages@v4
```

## Contact

edwardsundarsingh12@gmail.com
