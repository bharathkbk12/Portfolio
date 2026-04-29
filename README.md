# Portfolio — Static Build

Static export of the portfolio site. Pure HTML/CSS/JS, no server required.

## Deploy to GitHub Pages

1. Create a repo (e.g. `Portfolio`) and push the contents of this folder to the
   `main` branch (or `gh-pages` branch).
2. In **Settings → Pages**, set the source to that branch / root.
3. Visit `https://<username>.github.io/Portfolio/`.

All asset paths are relative (`./assets/...`), so it works at the root domain
or under any subpath like `/Portfolio/`. The `.nojekyll` file disables Jekyll
processing so files starting with `_` are served correctly.

## Local preview

Any static server works:

```
npx serve .
# or
python3 -m http.server 8000
```
