<!-- mission Labo : securite · Skool module 2 -->
# Sécuriser un site vitrine en 15 minutes : les en-têtes HTTP
Un site statique peut obtenir la note A sur securityheaders.com sans rien coûter.
1. Forcez le HTTPS (Cloudflare : SSL/TLS > Toujours utiliser HTTPS).
2. Strict-Transport-Security: max-age=31536000 ; le navigateur refusera ensuite le HTTP.
3. Content-Security-Policy : listez seulement les domaines que le site charge vraiment (polices, cartes, statistiques).
4. X-Content-Type-Options: nosniff.
5. Referrer-Policy: strict-origin-when-cross-origin.
6. Permissions-Policy : coupez ce qui ne sert pas (camera=(), microphone=(), geolocation=()).
7. frame-ancestors 'none' dans la CSP : personne ne peut afficher le site dans un cadre.
8. Sur Cloudflare Pages, tout se met dans un fichier _headers à la racine.
9. Testez sur securityheaders.com, puis vérifiez que le site s'affiche toujours (une CSP trop stricte casse les polices ou la carte).
Critère de réussite : note A et aucune erreur dans la console du navigateur.
