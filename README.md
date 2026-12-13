# ⚽ GoFoo — Pitch Booking Platform

A football pitch booking platform. It is a single-page website that runs entirely in the browser, with no external libraries or build step.

## Run locally

Open `index.html` in any modern browser.

## Deployment

The site is deployed automatically to **GitHub Pages** through GitHub Actions on every push to the `main` branch.

Live URL after deployment:

```
https://<USERNAME>.github.io/<REPO-NAME>/
```

### One-time setup

1. Go to **Settings → Pages**.
2. Under **Source**, select **GitHub Actions**.
3. Push to `main` (or run the workflow manually from the **Actions** tab).

## Project structure

```
├── index.html                    # The entire website
├── .nojekyll                     # Disables Jekyll processing
├── .github/workflows/pages.yml   # Automatic deployment workflow
└── README.md
```
