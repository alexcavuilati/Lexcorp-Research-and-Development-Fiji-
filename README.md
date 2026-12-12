# Lexcorp Research and Development

A lightweight static site introducing Project Pacific Edge, Lexcorp Research and Development's modular data center and sovereign cloud initiative in Fiji.

## Structure

```text
.
├── assets/
│   ├── css/style.css
│   └── js/main.js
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

Push to `main` to trigger the GitHub Pages workflow, or select **Settings → Pages → Source: GitHub Actions** and run the workflow manually.

## Before going live

Replace each placeholder in `index.html`:

- `[REPLACE: timeline]` (three project phase timelines)
- `[REPLACE]` for initial capacity, target go-live, and modules planned
- `REPLACE@example.com [REPLACE]` with the contact email
- `+679 000 0000 [REPLACE]` with the contact phone number
- `[REPLACE: street address]` with the Suva office street address
