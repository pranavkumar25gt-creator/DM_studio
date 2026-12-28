# DM Design Studio — Website

Static, zero-dependency portfolio website for **DM Design Studio** (Architecture · Interiors · Construction).

## Structure
- `index.html` — Complete landing page, interactive project gallery, client stories, services, about, and contact form.
- `assets/` — Optimized hero cutouts (`hero-front-4k.webp`, `hero-front-mobile.webp`, `hero-sky.webp`), project card thumbnails (`assets/thumbs/`), optimized project galleries, studio & testimonial videos, brand logo, Open Graph preview (`og-preview.jpg`), and favicons.
- `vercel.json` — Redirects and long-term immutable caching for `/assets/*`.
- `robots.txt` & `sitemap.xml` — Search engine indexing metadata.

## Quick Edits
- **Contact details / hours / copy:** Search directly in `index.html`.
- **Contact form delivery:** Submissions post to `https://formsubmit.co/ajax/info@dreammascot.com`. On the first live submission from a new domain, click the one-time confirmation link sent to `info@dreammascot.com`.
- **Custom domain:** When connecting a custom domain in Vercel, update the `og:image`, `twitter:image` URLs in `index.html` and the URL in `sitemap.xml` / `robots.txt`.

## Deployment
Hosted as a static site on Vercel (auto-deploys on push to `main`). No build step required.
