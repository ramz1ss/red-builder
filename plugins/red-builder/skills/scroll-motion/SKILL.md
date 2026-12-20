---
name: scroll-motion
description: "Build scroll-driven website motion: pinned scroll sections, parallax layers, sideways scrolling sections, self-drawing paths, and animated counters, with reduced-motion support and performance checks. Use when a landing page, hero, or portfolio needs scroll animation or scrollytelling."
---

# Scroll motion

## Plan

1. Understand the story the page should tell as the visitor scrolls, and list the sections in order.
2. Pick the effect for each section:
   - **Pinned scroll section**: the section stays fixed while scrolling drives its frames, text, or states. Give it enough scroll length to feel controlled, not endless.
   - **Parallax layers**: background, middle, and foreground layers move at different speeds. Keep speed differences modest so text stays readable.
   - **Sideways scrolling section**: a pinned area where vertical scrolling moves a horizontal row of cards or panels. Show a hint that more items are available.
   - **Self-drawing path**: an SVG line or illustration draws itself as the visitor scrolls, using `stroke-dasharray` and `stroke-dashoffset` or an equivalent.
   - **Animated counters**: numbers count up to their final value when they enter view, once.
3. Write down checkpoints: the scroll positions where each section should show a specific state.

## Build

4. Use CSS scroll-driven animations where supported, or a small script with `IntersectionObserver`, `requestAnimationFrame`, or a well-known animation library already used by the project.
5. Drive animations from scroll progress, and update only `transform`, `opacity`, or SVG stroke values.
6. Keep the real content in the HTML so it is readable without JavaScript and by search engines.
7. For pinned sections, avoid layout jumps when pinning starts and ends; reserve space for the pinned area.
8. On phones, shorten scroll lengths, reduce parallax, and turn sideways sections into swipeable rows if horizontal pinning feels awkward.

## Reduced motion

9. With `prefers-reduced-motion: reduce`, disable pinning-driven movement, parallax, and drawing animations; show the final states, full paths, and final counter values.

## Performance checks

10. Check frame rate while scrolling on desktop and on a throttled mobile profile; look for long tasks and layout thrashing.
11. Compress and size images and video frames used in scroll scenes; lazy-load media below the first screen.
12. Run Lighthouse before and after, and confirm LCP and CLS did not get worse.

## Review

13. Capture screenshots at each checkpoint on desktop and phone widths, and compare them with the plan.
14. Show the preview to the user. Publishing waits for approval.
