<!-- Labo mission: security · Skool module 2 -->
# Secure a small-business website in 15 minutes: HTTP headers
A static site can get an A on securityheaders.com for free.
1. Force HTTPS (Cloudflare: SSL/TLS > Always Use HTTPS).
2. Strict-Transport-Security: max-age=31536000, so browsers refuse plain HTTP afterwards.
3. Content-Security-Policy: list only the domains the site really loads (fonts, maps, analytics).
4. X-Content-Type-Options: nosniff.
5. Referrer-Policy: strict-origin-when-cross-origin.
6. Permissions-Policy: turn off what you do not use (camera=(), microphone=(), geolocation=()).
7. frame-ancestors 'none' in the CSP: nobody can show your site inside a frame.
8. On Cloudflare Pages, everything goes in a _headers file at the root.
9. Test on securityheaders.com, then check the site still displays (a strict CSP can break fonts or maps).
Success check: grade A and no error in the browser console.
