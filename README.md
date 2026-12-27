# Vishnupriya Dhamotharan — Portfolio

A hand-coded, zero-build static site (HTML + CSS + vanilla JS). No framework, no dependencies except Google Fonts.

## Preview locally
From this folder:
```
python3 -m http.server 8000
```
Then open http://localhost:8000 — or just double-click `index.html`.

## Structure
```
index.html                  Home (hero, about teaser, works, toolbox, contact)
about.html                  Bio, skills, toolbox, experience, education
work/skillgigs.html         Full case study — "Redesigning the Chat Process"
work/hordes-of-hunger.html  Project page
work/pluto.html             Project page
assets/css/styles.css       Design system + all styles
assets/js/main.js           Mobile nav, scroll reveal, year stamp
assets/img/                 Put project images here

(Influencify is a work card that links out to Behance — no local page.)
```

## To finish the site
1. **Project images** — each case study (and the home cards) has a placeholder block
   labelled "drop image here". Add your Figma exports to `assets/img/`, then replace the
   placeholder `<div class="frame">…</div>` (or `<div class="thumb">…</div>`) with:
   `<img src="../assets/img/your-file.png" alt="Describe the screen" />`
   (use `assets/img/...` without `../` on `index.html`).
2. **Headshot** — same idea in `about.html` (optional).
3. **Résumé** — drop your PDF at `assets/Vishnupriya-Dhamotharan-Resume.pdf`
   (the About page already links to it).

## Change colors / fonts
Edit the variables at the top of `assets/css/styles.css` under `:root` — the whole
site re-themes from there.

## Deploy (free)
- **Netlify** or **Vercel**: drag this folder onto their dashboard. Done.
- **GitHub Pages**: push to a repo, enable Pages on the `main` branch.
