# Lexcorp Research and Development

A lightweight static site introducing Project Pacific Edge, Lexcorp Research and Development's modular data center and sovereign cloud initiative in Fiji.

## Structure

```text
.
├── assets/
│   ├── css/style.css
│   ├── js/main.js
│   └── images/lexcorp-logo.svg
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

## Remaining project details

Fill these project details in `index.html` when confirmed:

- `[REPLACE: timeline]` (three project phase timelines)
- `[REPLACE]` for initial capacity, target go-live, and modules planned
