---
name: security-headers
description: "Defensive check of a website's HTTP security headers and basic hardening settings, with recommended header values. Checks and hardening only. Use for security header reviews."
---

# Security headers

This skill is defensive: it checks configuration the site owner controls and recommends safer settings.

## Steps

1. Request the site's main pages and record response headers.
2. Check for:
   - `Strict-Transport-Security`: present on HTTPS, with a long max-age.
   - `Content-Security-Policy`: present and suited to the site's scripts, styles, images, and frames. Start in report-only mode if unsure.
   - `X-Content-Type-Options: nosniff`.
   - `Referrer-Policy`, such as `strict-origin-when-cross-origin`.
   - `Permissions-Policy` limiting features the site does not use.
   - Clickjacking protection through CSP `frame-ancestors` or `X-Frame-Options`.
   - HTTPS redirect from HTTP, and a valid certificate.
   - Cookies, if any, with `Secure`, `HttpOnly`, and a suitable `SameSite`.
   - Headers that reveal software versions unnecessarily.
3. Recommend exact header values for the host (for example Cloudflare `_headers` file or Worker responses).
4. Test the recommended headers on a preview and make sure the site still works, including third-party scripts such as analytics or ads.
5. Report findings and recommendations. Applying them to the live site waits for approval, then use `safe-deploy`.

Do not attempt to exploit, bypass, or attack any system.
