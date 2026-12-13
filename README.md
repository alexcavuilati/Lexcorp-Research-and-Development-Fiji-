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
├── .gitignore
├── README.md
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

Replace these `[REPLACE]` markers in `index.html` before public distribution:

- `[REPLACE: company email]` (contact details and inquiry links)
- `[REPLACE: business phone]`
- `[REPLACE: registered legal entity name and registration number]`
- `[REPLACE: live site URL]` (Open Graph and canonical URLs)

Create `assets/img/og-image.png` as a 1200 x 630 px social preview image before publishing. No placeholder image is included.
