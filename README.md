# ethanzwang.github.io

Source for my personal portfolio site, published via GitHub Pages.

## Stack

Plain HTML, CSS, and vanilla JS — no build step, no framework. Fonts load from
Google Fonts; everything else is self-contained under `assets/`.

## Structure

```
index.html          Page content
assets/css/style.css Design system + layout
assets/js/main.js    Nav toggle, theme toggle, scroll-reveal
assets/favicon.svg   Site icon
.nojekyll            Tells GitHub Pages to skip Jekyll processing
```

## Local preview

Any static file server works, e.g.:

```
python3 -m http.server 8000
```

then open `http://localhost:8000`.

## Deploying

GitHub Pages serves a user site (`<username>.github.io`) from the `main`
branch root. Merge this branch into `main` (or point the repo's Pages source
at this branch under **Settings → Pages**) to publish.
