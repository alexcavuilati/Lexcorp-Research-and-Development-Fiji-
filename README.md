# Lexcorp Research and Development

A lightweight static site introducing Project Pacific Edge, Lexcorp Research and Development's modular data center and sovereign cloud initiative in Fiji.

## Structure

```text
.
├── assets/
│   ├── css/style.css
│   ├── js/main.js
│   ├── images/lexcorp-logo.svg
│   └── img/
│       └── favicon.svg
├── .github/workflows/deploy.yml
├── .nojekyll
└── index.html
```

## Run locally

From the repository root, run:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

First select **Settings → Pages → Source: GitHub Actions** to enable Pages for the repository. Then push to `main` to trigger deployment, or run the workflow manually.

## Pre-launch placeholders

Before public distribution, replace all `[REPLACE]` markers in `index.html`. In particular, add the company email, business phone, registered legal entity name and registration number, and live site URL.

Create `assets/img/og-image.png` as a 1200 x 630 px social preview image before publishing. The current Open Graph and canonical tags point to a live URL placeholder until the public URL is confirmed.
