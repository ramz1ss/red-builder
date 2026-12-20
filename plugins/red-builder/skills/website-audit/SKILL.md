---
name: website-audit
description: "Audit a live website's speed, SEO, accessibility, security headers, mobile layout, and path to conversion, then turn the findings into a prioritized plan. Use for 'audit this site' or a general site health review."
---

# Website audit

Read-only by default. Fixes wait for approval unless the user has given standing permission for that site.

## Steps

1. List the pages to audit: home, main service or content pages, contact, and a sample of templates.
2. **Speed**: run a Lighthouse or PageSpeed check for mobile and desktop. Note LCP, CLS, INP or TBT, page weight, and the largest resources.
3. **SEO**: titles, descriptions, headings, canonical tags, robots rules, sitemap, structured data, and indexability. Use `seo-check` for depth.
4. **Accessibility**: contrast, alt text, labels, headings order, keyboard access. Use `accessibility`.
5. **Security headers**: use `security-headers`.
6. **Mobile layout**: open each page at a phone width and look for overflow, tiny text, and overlapping elements. Take screenshots.
7. **Conversion path**: find the main action (contact, buy, sign up) and check that it is visible, working, and quick to reach.
8. **Links**: use `broken-links`.
9. Rank findings: high (blocks users, indexing, or revenue), medium, low. For each, give the evidence and the fix.
10. Deliver a short report with the prioritized plan. Offer to fix, and wait for approval.
