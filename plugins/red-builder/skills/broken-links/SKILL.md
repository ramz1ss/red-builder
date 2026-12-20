---
name: broken-links
description: "Find broken links, missing images, and redirect problems across a website, and report them with the pages where they appear. Use for link checks or after content changes."
---

# Broken links

## Steps

1. Crawl the site from the home page and sitemap, staying on the site's own domain and following internal links.
2. Collect every link, image, script, and stylesheet URL, with the pages that reference it.
3. Request each URL and record the status code and redirect chain.
4. Flag:
   - 4xx and 5xx responses.
   - Redirect chains longer than one hop, and redirect loops.
   - Internal links to redirected URLs, which should point to the final URL.
   - Links to `http://` versions of pages that redirect to `https://`.
   - Missing images or assets.
   - Empty links (`href="#"`) on elements meant to navigate.
5. Be gentle with outside sites: limit request rate and do not treat a site that blocks bots as broken without checking.
6. Report a table: URL, status, issue, and pages where it appears. Suggest fixes. Applying fixes to a live site waits for approval.
