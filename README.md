# Pediatric Center of Jackson — Static Site

A clean, framework‑free static site scaffold you can deploy on GitHub Pages, Cloudflare Pages, Netlify, or any static host.

## Quick start

1. Replace placeholder text in the HTML files with your exact copy (mission, team, hours, insurance language, etc.).
2. Drop real images into `assets/` (logo + headshots). Update `<img src>` paths as needed.
3. (Optional) Put your PDFs in `forms/` and update the links in **Office Info**.
4. Deploy to your host of choice (instructions below).

## GitHub Pages

1. Create a new repo and add the contents of this folder at the repo root.
2. Add a `.nojekyll` file (already included if you keep hidden files).
3. Push to `main` (or `master`).
4. In **Settings → Pages**, choose **Deploy from a branch**, pick the branch and `/ (root)`.
5. (Custom domain) Add a `CNAME` file at the repo root containing your domain, e.g.:
   ```
   www.pediatriccenterofjackson.com
   ```
   Then set a DNS CNAME for `www` to `<your-username>.github.io`. Enable **Enforce HTTPS**.

## Cloudflare Pages

1. Create a new project and point it at the repo.
2. Build command: none. Output directory: `/`.
3. (Optional) Route your domain via Cloudflare for easier apex routing and free SSL.

## Notes

- **Accessibility:** semantic headings, nav landmarks, keyboard‑friendly mobile menu, high‑contrast defaults.
- **Performance:** no external JS; minimal CSS; responsive images recommended (use `webp`).
- **Forms:** For any PHI, use a HIPAA‑capable vendor (e.g., Jotform HIPAA, IntakeQ) and link from the page.
- **SEO:** Each page has a meaningful `<title>` and description. Update `og:` tags and `sitemap.xml` with your real domain.
