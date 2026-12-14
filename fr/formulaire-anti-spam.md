<!-- mission Labo : sécurité -->
# Un formulaire de contact sans spam et sans perte de messages : 7 points
1. Valide les champs côté serveur, pas seulement dans le navigateur : un robot n'utilise pas ton formulaire.
2. Ajoute un champ piège caché (honeypot) : s'il est rempli, la demande vient d'un robot.
3. Utilise un contrôle anti-robot respectueux (ex. Cloudflare Turnstile) et vérifie sa réponse côté serveur.
4. Limite le nombre d'envois par adresse IP et par heure.
5. Enregistre chaque message (base ou fichier) AVANT d'envoyer l'e-mail : si le mail échoue, rien n'est perdu.
6. Envoie un accusé de réception au visiteur avec le délai de réponse.
7. Teste chaque mois : un vrai message doit arriver, un faux doit être bloqué.
