# Ali Hassan Cheema — Engineering Portfolio (v3)

A static, responsive portfolio for GitHub Pages, built with HTML, CSS and JavaScript. No build process required.

## In this release
- AZAG high-level public engineering case study (`azag-case-study.html`), based on the supplied workflow review.
- Describes lifecycle design, backend ownership, API integration and queued processing without disclosing private endpoints, internal status values, implementation defects, credentials, or internal source paths.
- Preserves V2: professional portrait, LinkedIn, live project URLs, consolidated PAF Skyviews case study, and redacted PAF screenshots.

## Files
- `index.html`: homepage
- `azag-case-study.html`: AZAG engineering case study
- `styles.css`, `script.js`: style and behavior
- `assets/`: portrait, favicon, redacted screenshots

## Publish to GitHub Pages

The GitHub account is `cheema14`. For a project repository named `alihassancheema.github.io`, the normal URL is `https://cheema14.github.io/alihassancheema.github.io/`. For the cleaner address `https://cheema14.github.io/`, rename the repository to `cheema14.github.io`.

**Important**: Extract this ZIP and copy its **contents** into your checked-out repository's root, not as a nested folder. GitHub must show `index.html` at the root of its published branch.

```bash
# from the folder containing your local Git repository
pwd
git remote -v
git branch --show-current
ls -l index.html azag-case-study.html styles.css script.js

git add -A
git commit -m "Add AZAG engineering case study and refresh portfolio"
git push -u origin main

git fetch origin
git ls-tree --name-only origin/main
```

Verify that `index.html` and `azag-case-study.html` appear in the final output. Then open `Settings > Pages` on that repository, confirm branch `main` and `/(root)`, and check `Actions` for the Pages deployment status. If files are on GitHub but not deployed, review the Pages build status. If not present, investigate the remote/branch and whether the copy was made into the Git repository directory.

## Privacy
- The AZAG diagrams are conceptual, not screenshots of internal systems.
- The source report includes confidential implementation details and is **not** included in this distribution.
- The PAF screenshots have had personally identifiable details redacted; verify publication approval before making them public.
- Do not upload production source, internal logs, private operational dashboards, tokens, account records or secrets.

## V4 case study design fix

AZAG's case study uses its own `case-study-v4.css` stylesheet. This removes dependence on cached versions of the homepage stylesheet and fixes the overlapping navigation/hero, narrow workflow layout, and section spacing. When publishing, upload **all** V4 files to the repository root. The homepage retains its existing styling.
