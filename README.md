# Ardika — Landing Page

A clean, modern, single-page personal site. Pure HTML/CSS/JS — no build step.

Live at: https://ardika.github.io/tuwaiqtech.ai/

## Files

- `index.html` — content & structure
- `styles.css` — all styling (dark + light themes)
- `script.js` — theme toggle, mobile menu, scroll reveals

## Customize

Open `index.html` and edit:

- **Name & title** — search for `Ardika` and the headline in the hero
- **About copy** — `<section id="about">`
- **Skills** — `<section id="skills">` (cards & chips)
- **Projects** — `<section id="projects">` (replace `href="#"` with real links)
- **Contact** — update `mailto:hello@ardika.dev` and the social URLs
- **Colors** — tweak `--accent`, `--accent-2`, `--accent-3` in `styles.css`

## Deploy to GitHub Pages

1. Create a repository named `tuwaiqtech.ai` under your `ardika` GitHub account.
2. Push these files to the `main` branch.
3. In the repo: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / root**.
4. Visit `https://ardika.github.io/tuwaiqtech.ai/`.

```bash
git init
git add .
git commit -m "Initial landing page"
git branch -M main
git remote add origin https://github.com/ardika/tuwaiqtech.ai.git
git push -u origin main
```

All asset paths are relative (`./styles.css`, `./script.js`), so the site works from any subpath.

## Local preview

Open `index.html` directly in your browser, or serve it:

```bash
npx serve .
```
