# Ali Hassan Cheema — Engineering Portfolio

Static, responsive portfolio designed for GitHub Pages. No build tools or dependencies are required.

## Launch locally

Open `index.html` in a browser or run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish to GitHub Pages

**For your existing repository** `cheema14/alihassancheema.github.io`:

1. Copy `index.html`, `styles.css`, `script.js`, and the `assets` folder to the **root** of your repository (not inside a nested folder).
2. Commit and push to `main`.
3. On GitHub, go to **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. The resulting project-site address will normally be `https://cheema14.github.io/alihassancheema.github.io/`.

**For a cleaner URL** `https://cheema14.github.io/`, rename the repository to `cheema14.github.io` and follow the same Pages settings. If you rename, also update your repository remote URL locally.

## Content notes

- Metrics and project descriptions are based on the supplied resume and previous career details.
- Illustrations are CSS/SVG conceptual graphics, **not screenshots** or representations of actual internal systems.
- Proprietary source code and sensitive infrastructure details are intentionally excluded.
- Contact email: `hassan.cheema286@gmail.com`.
- Add your verified LinkedIn URL and a project-approved portrait if you want them shown.
- Add only approved screenshots that contain no personal data, customer identifiers, API keys, internal addresses or other sensitive information.

## Optional additions

Put an approved resume in `assets/resume.pdf` and add a resume button linking to it in the hero. Add approved project screenshots under `assets/` and substitute the illustration sections in `index.html` with `<img>` elements using descriptive alt text.
