# Jiarui Liu — Academic Homepage

Live website: https://liuliujerry.github.io/

Static academic homepage with a profile photo, About Me, and four selected publications. Contact links: Email, GitHub, Google Scholar.

## Local preview

```bash
python -m http.server 8766
```

No build step or dependencies are needed. GitHub Pages serves the root of the `main` branch. `.nojekyll` keeps the site as plain static files.

## Editing

- `index.html`: profile, biography, publication metadata and links.
- `style.css`: desktop and mobile layout.
- `script.js`: navigation highlighting and copyright year.
- `assets/avatar.jpg`: original profile photo supplied by the user, displayed as a circle with CSS.
- Other files in `assets/`: publication thumbnails and browser icon.

## Credits

Layout inspired by https://www.xxlong.site/; HTML and CSS written for this homepage.

Paper images are from the respective authors' projects:

- DuetCrafter: https://liuliujerry.github.io/DuetCrafter-project/
- ReconPlusGen: https://arxiv.org/abs/2609.11129
- ScenePlacer: https://arxiv.org/abs/2610.15734
- CraftsMan3D: https://craftsman3d.github.io/
