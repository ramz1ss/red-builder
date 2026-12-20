---
name: accessibility
description: "Check a website's accessibility: color contrast, image descriptions, form labels, keyboard use, focus visibility, headings, and language attributes, and recommend fixes. Use for accessibility reviews."
---

# Accessibility

## Steps

1. Run an automated check such as Lighthouse or axe on the target pages.
2. Check by hand:
   - Text contrast of at least 4.5:1 for normal text and 3:1 for large text.
   - Meaningful images have alt text; decorative images have empty alt.
   - Form fields have labels, and errors are described in text.
   - All interactive elements can be reached and used with the keyboard, with a visible focus indicator.
   - Headings follow a logical order.
   - Page has a `lang` attribute, and a skip link to main content where helpful.
   - Buttons and links have clear names, including icon-only ones.
   - Motion respects reduced-motion settings.
   - Content zooms to 200% without loss.
3. Combine automated and manual findings, remove duplicates, and rank by impact on users.
4. Suggest a fix for each, with the element or code location.
