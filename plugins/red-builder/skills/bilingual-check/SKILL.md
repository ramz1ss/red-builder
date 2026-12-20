---
name: bilingual-check
description: "Check websites that have English and Arabic or other right-to-left languages: translation completeness, right-to-left layout, fonts, links between language versions, and hreflang. Use for bilingual or translated sites."
---

# Bilingual check

## Steps

1. List the language versions and pair equivalent pages.
2. **Completeness**: every page, menu item, button, footer link, form label, and message exists in each language. Flag untranslated text left in the other language.
3. **Right-to-left layout**: `dir="rtl"` and the correct `lang` on the `<html>` element; alignment, icons, arrows, and menus mirrored correctly; numbers, phone numbers, and mixed-direction text displayed correctly.
4. **Fonts**: Arabic text uses a font that supports it and remains readable at mobile sizes.
5. **Language switcher**: works on every page and leads to the matching page, not always the home page.
6. **SEO**: `hreflang` links between versions, canonical for each language, and translated titles and descriptions.
7. **Quality**: translations read naturally and keep the intended meaning. Do not machine-translate legal text without review.
8. Take desktop and mobile screenshots of both versions.
9. Report issues per page and language, with suggested fixes.
