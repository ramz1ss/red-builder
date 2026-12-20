---
name: speed-fix
description: "Find what slows a page down and fix images, scripts, fonts, and layout shifts, then measure again to confirm the improvement. Use for slow pages or poor Core Web Vitals."
---

# Speed fix

## Steps

1. Measure first: Lighthouse or PageSpeed on mobile and desktop. Record LCP, CLS, TBT or INP, and page weight.
2. Find the causes:
   - LCP: large hero image, slow server response, render-blocking CSS or JS, late-discovered LCP image.
   - CLS: images without dimensions, late-loading banners or fonts, injected content.
   - TBT/INP: large scripts, third-party tags, heavy work on load.
3. Fix, starting with the biggest impact:
   - Compress and resize images, use modern formats, set width and height, preload the LCP image, lazy-load others.
   - Defer or remove unused JavaScript; delay non-critical third-party scripts.
   - Inline critical CSS where helpful; preload key fonts and use `font-display: swap`.
   - Enable caching and compression on the host.
4. Test locally or on a preview.
5. Measure again with the same settings and compare (`benchmark-checklist`).
6. Deploying the fixes to the live site waits for approval, then use `safe-deploy`.
