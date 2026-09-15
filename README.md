# Bundeli Bhaiya

Single-page site for Bundeli Bhaiya — Authentic Bundelkhand Chaat.

## Contents

- `index.html` — the whole site (markup + inline CSS)
- `logo.jpg` — logo used in the hero section, 605x330, downscaled from the
  full-resolution original kept outside this repo at `../images/logo.png`

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000

## Deployment

Hosted on Vercel, linked to this repo. There is no build step: the project is
plain static HTML, so Vercel serves the repo root as-is.

Any push to `main` triggers a production deploy. Pushes to other branches get
their own preview URL.
