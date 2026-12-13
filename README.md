# Danylo Onyshchenko Portfolio

Static portfolio website for Danylo Onyshchenko, BA (Hons) Interior Design, Glasgow School of Art. The site presents interior design, construction documentation, drawing packages, schedules and commercial awareness relevant to Quantity Surveying, Buyer/Procurement and Interior Design roles.

Live site: https://daniels-porfoliogsa.netlify.app/

## Workflow

- Do not edit `main` directly for substantive changes.
- Create a branch per task, for example `fix/portfolio-links`, `content/qs-positioning`, `perf/image-optimisation`.
- Open a pull request and check the Netlify deploy preview on desktop and mobile before merging.
- GitHub Actions checks broken links/images, repository hygiene, secret scanning and a homepage accessibility smoke check.

## Asset rules

- New image files: lowercase, hyphens, no spaces, for example `william-cook-hero.webp`.
- Prefer WebP, compress before committing, and avoid replacing an image with the same filename when cache headers are long-lived. Use a versioned filename such as `hero-v2.webp`.
- Do not commit `.DS_Store`, backup files, local previews or secrets.

## Before merging

- Links and images load.
- Desktop and mobile layouts look correct.
- Names, dates, qualification wording and contact details are accurate.
- No placeholder images or template text remain on changed pages.
