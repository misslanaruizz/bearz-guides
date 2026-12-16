<!-- mission Labo : performance -->
# Des images qui ne ralentissent plus votre site : 7 réglages
1. Mesurez d'abord : PageSpeed Insights sur mobile, notez le LCP (objectif : moins de 2,5 s).
2. Redimensionnez à la taille d'affichage réelle : une photo de 4000 px affichée en 800 px est un poids inutile.
3. Convertissez en WebP ou AVIF : souvent 30 à 70 % plus léger qu'un JPEG à qualité égale.
4. Indiquez width et height sur chaque image : la page ne « saute » plus pendant le chargement.
5. Ajoutez loading="lazy" aux images sous la ligne de flottaison, jamais à l'image principale du haut.
6. Donnez à l'image principale fetchpriority="high" pour qu'elle arrive en premier.
7. Remesurez : si le LCP ne baisse pas, le problème est ailleurs (police, script, serveur).
