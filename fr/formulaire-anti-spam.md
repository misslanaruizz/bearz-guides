<!-- mission Labo : sécurité -->
# Un formulaire de contact sans spam et sans perte de messages : 7 points
1. Validez les champs côté serveur, pas seulement dans le navigateur : un robot n'utilise pas votre formulaire.
2. Ajoutez un champ piège caché (honeypot) : s'il est rempli, la demande vient d'un robot.
3. Utilisez un contrôle anti-robot respectueux (ex. Cloudflare Turnstile) et vérifiez sa réponse côté serveur.
4. Limitez le nombre d'envois par adresse IP et par heure.
5. Enregistrez chaque message (base ou fichier) AVANT d'envoyer l'e-mail : si le mail échoue, rien n'est perdu.
6. Envoyez un accusé de réception au visiteur avec le délai de réponse.
7. Testez chaque mois : un vrai message doit arriver, un faux doit être bloqué.
