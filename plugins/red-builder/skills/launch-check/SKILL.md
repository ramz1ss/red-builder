---
name: launch-check
description: "Run a final checklist before a website goes live: links, forms, mobile layout, titles and descriptions, images, analytics, legal pages, and the sitemap. Use before launch or a major release."
---

# Launch check

Run on a preview or staging copy before launch.

## Checklist

- [ ] Every page loads with status 200, and unknown URLs show a helpful 404 page.
- [ ] Navigation, footer, and buttons link to the right places (`broken-links`).
- [ ] Forms submit, validate input, and show success and error messages; submissions arrive where expected (test with the owner's permission).
- [ ] Layout works at phone, tablet, and desktop widths.
- [ ] Each page has a unique title and description, one H1, and a canonical tag.
- [ ] Images load, are sized well, and have alt text.
- [ ] Favicon, social preview image, and site name appear correctly.
- [ ] `robots.txt` and the sitemap are correct, and the site is not accidentally set to noindex.
- [ ] Analytics is installed, if planned.
- [ ] Privacy policy, terms, and contact details are present where required.
- [ ] HTTPS works and HTTP redirects to HTTPS.
- [ ] Security headers reviewed (`security-headers`).
- [ ] Backup of any previous live version exists, and rollback is ready.

Report each item as pass, fail, or not applicable, with evidence. Launching waits for approval.
