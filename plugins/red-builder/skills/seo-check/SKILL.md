---
name: seo-check
description: "Check a site's on-page and technical SEO: titles, meta descriptions, canonical links, sitemaps, robots rules, structured data, hreflang, and whether pages can be indexed. Use for SEO reviews or after SEO changes."
---

# SEO check

## Steps

1. Fetch each target page and record: status code, `<title>`, meta description, canonical, robots meta, `X-Robots-Tag` header, H1, and language attributes.
2. Judge titles (about 50 to 60 characters, unique, main topic first) and descriptions (about 140 to 160 characters, unique, clear benefit).
3. Check canonical tags point to the preferred URL, and that redirected or duplicate pages are handled consistently.
4. Check `robots.txt` does not block pages that should be indexed, and references the sitemap.
5. Check the sitemap: valid XML, only canonical indexable URLs, correct last-modified dates, reachable URLs returning 200.
6. Check structured data with a validator or by parsing JSON-LD; confirm required fields and that it matches visible content.
7. For multilingual sites, check `hreflang` pairs and `x-default`.
8. Check internal links to important pages and that no important page is orphaned.
9. If Search Console is connected and the user wants it, review indexing status and coverage.
10. Report issues by priority with exact URLs. Requesting indexing or changing live pages waits for approval.
