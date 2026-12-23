# Programming LED Badges with Rust: workshop site

Static workshop material for the 40C3 session
“Hands-On: Programming LED Badges with Rust” (FOSSASIA). The site lives in
[`docs/`](docs/) and has no build step.

## Preview locally

```sh
cd docs
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, pick **Deploy from a branch**.
4. Choose branch `main` and folder `/docs`, then save.

The site is served at `https://<user>.github.io/<repo>/`.

## Structure

| Path | Purpose |
| --- | --- |
| `docs/index.html` | Overview and agenda |
| `docs/step-*.html` | One page per step (step 3 is split into 3/1 and 3/2) |
| `docs/troubleshooting.html`, `docs/reference.html` | Troubleshooting, reference and links |
| `docs/assets/style.css` | Styling, using the 40C3 palette and fonts |
| `docs/assets/app.js` | Copy buttons on code blocks |
| `docs/assets/fonts/` | Hack and Jersey 10 web fonts, copied from the 40C3 hub theme |
| `docs/assets/favicon.png` | 40C3 hub favicon |
| `docs/.nojekyll` | Tells GitHub Pages to serve files as-is |

The fonts and favicon are taken from the 40C3 hub (`events.ccc.de/congress/2026/hub`).
Check their licences before reusing them outside this workshop.

The code in the workshop was type-checked against the `badgemagic` crate from
[fossasia/badgemagic-rs](https://github.com/fossasia/badgemagic-rs).
