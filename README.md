# InAmigos Foundation – Awareness Website

A single-page, responsive awareness website for **InAmigos Foundation** (internship project). Built with plain HTML5, CSS3 and vanilla JavaScript. There is no framework, build step or backend.

> This is an independent student project, not the foundation's official site. Official site: https://inamigosfoundation.org.in/

## Structure
```
inamigos-awareness-website/
├── index.html
├── style.css
├── script.js
└── assets/
    ├── images/   (placeholder illustrations: placeholder.svg, prakriti.svg, vikas.svg)
    └── icons/    (favicon.svg)
```

## Run locally
Open `index.html` in any browser (double-click it). Or serve it:
```bash
cd inamigos-awareness-website
python3 -m http.server 8000     # then visit http://localhost:8000
```
An internet connection is needed for Google Fonts and the remote images.

## Content sources (verified on the official website)
Founded 23 Sept 2020 by Mr. Govind Shukla in Bilaspur, Chhattisgarh · Section 8 registered · vision "A more inclusive and empowered society" · values: Participation, Collaboration, Accountability · six causes (Sewa, BachpanShala, Jeev, Udaan, Prakriti, Vikas) · contact details · three 2025 events · the Project Vikas figures (1,000+ internships, 100,000+ interns engaged, 30,000+ onboarded) from the foundation's blog post of 1 Mar 2025.

No testimonials or other statistics were invented. Check the YouTube, LinkedIn and Instagram pages yourself and add anything new you want to show, but only what you can verify.

## Replacing images
Several images load from the official site or from Unsplash (royalty-free) and fall back to `assets/images/placeholder.svg` if they fail. For a robust, faster site:
1. Download images you are permitted to use (ask the foundation for official photos) into `assets/images/`, compressed to ~100–200 KB each (.webp or .jpg, about 900 px wide).
2. In `index.html`, change the `src` of the relevant `<img>` (keep a descriptive `alt`).
3. The Prakriti and Vikas cards and the "Tree plantation" gallery tile use illustrated placeholders, so replace them first.
4. The hero and call-to-action backgrounds are set in `style.css` (`.hero` and `.cta`). Point the `url(...)` to a local file.

## Publish online (free)
**GitHub Pages**
1. Create a GitHub repository and upload the folder contents (`index.html` at the root).
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. Your site appears at `https://<username>.github.io/<repo>/` within a minute or two.

**Netlify** – go to app.netlify.com/drop and drag the folder in. **Vercel / Cloudflare Pages** also work by importing the repository (no build command, output directory `/`).
