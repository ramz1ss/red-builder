---
name: image-optimize
description: "Compress images, give them the right sizes and formats, and add useful alt text, without visible quality loss. Use for heavy pages or before launch."
---

# Image optimize

## Steps

1. List the images on the target pages with their file size, dimensions, format, and displayed size.
2. Resize images to the largest size they are displayed at, with a 2x version for high-density screens where useful.
3. Convert photos to WebP or AVIF, and keep PNG or SVG for logos and icons where appropriate.
4. Compress with a quality level that shows no visible loss; compare before and after visually.
5. Add `width` and `height` attributes, `loading="lazy"` for below-the-fold images, and `fetchpriority="high"` for the main hero image.
6. Use `srcset` and `sizes` for responsive images.
7. Write short, descriptive alt text for meaningful images; use empty alt for decorative ones.
8. Keep original files as a backup. Report size savings, and publish only with approval.
