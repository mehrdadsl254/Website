# Mehrdad Salehi · Personal Website

Static, accessibility-first site tailored from the latest CV and statement of purpose. Drop it into a GitHub repository and enable GitHub Pages to publish `mehrdadsl254.github.io` (or any username.github.io).

## Structure

```
site/
├── assets/                # Place resume PDF, portraits, favicons, etc.
├── index.html             # Content + semantic sections
├── styles.css             # Design system + responsive layout
├── script.js              # Theme toggle, nav handling, observer
└── README.md              # This file
```

## Customize

1. **Hero CTA** – export your CV as `Mehrdad-Salehi-CV.pdf` and copy it into `site/assets/` so the download button works.
2. **Images** – update the hero card with a headshot or illustrations by adding `<img>` tags and referencing files from `assets/`.
3. **Form** – replace the Formspree endpoint in `index.html` with your preferred contact service (or remove the form entirely).
4. **Content** – tweak section copy directly inside `index.html`. Each card uses plain HTML, so edits are quick.
5. **Branding** – adjust CSS variables at the top of `styles.css` to change colors, spacing, or typography.

## Local preview

From the repo root:

```bash
cd site
python -m http.server 8000
```

Open `http://localhost:8000` in your browser to verify layout, forms, and interactions.

## Deploy to GitHub Pages

1. Create a repository named `<username>.github.io` (or use any repo + Pages).
2. Copy the `site` folder contents into the repo root or a `docs/` folder.
3. Commit and push.
4. In **Settings → Pages**, select the publishing source (`main` branch / root or `docs` folder) and save.
5. Wait a minute for the build to finish; your site will be live at `https://<username>.github.io`.

## Next ideas

- Add a blog feed (Markdown + static site generator) if you want to share research notes.
- Wire up analytics (Plausible, GoatCounter) for privacy-friendly traffic insights.
- Integrate a publications section as papers are accepted.
