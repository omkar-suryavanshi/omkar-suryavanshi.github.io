# Omkar Suryavanshi · Portfolio

A simple static website: plain HTML, CSS and JavaScript. No build step, no frameworks.

```
index.html                     the page
assets/style.css               all styling (light + dark mode)
assets/main.js                 menu, scroll animations, active nav link
assets/favicon.svg             tab icon
Omkar_Suryavanshi_Resume.pdf   the résumé the "Download" buttons point to
.nojekyll                      tells GitHub Pages to serve files as they are
```

## See it on your computer

Double-click `index.html`, or run a tiny local server from this folder:

```powershell
python -m http.server 8000
```

Then open http://localhost:8000.

## Publish it free on GitHub Pages

**Option A: your main site (recommended).** The address will be `https://omkar-suryavanshi.github.io/`.

1. On GitHub, create a new **public** repository named exactly `omkar-suryavanshi.github.io`. Don't add a README.
2. In this folder, run:

   ```powershell
   git init
   git add .
   git commit -m "Portfolio website"
   git branch -M main
   git remote add origin https://github.com/omkar-suryavanshi/omkar-suryavanshi.github.io.git
   git push -u origin main
   ```

3. On GitHub open the repo → **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Wait 1–2 minutes and open `https://omkar-suryavanshi.github.io/`.

**Option B: any repo name** (for example `portfolio`). Same steps, but the address becomes `https://omkar-suryavanshi.github.io/portfolio/`. All links in the site are relative, so this works too.

## Updating later

- **New résumé:** replace `Omkar_Suryavanshi_Resume.pdf` with the new file (keep the same name), then `git add .`, `git commit -m "Update resume"`, `git push`.
- **Text changes:** edit `index.html`. Each section is marked with a comment like `<!-- PROJECTS -->`.
- **Colours:** change the variables at the top of `assets/style.css` (`--accent` is the green).
- **After it's live:** fill in the `og:url` placeholder near the top of `index.html` with your real address, so link previews in email and chat apps look right.
