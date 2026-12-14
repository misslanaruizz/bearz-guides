<!-- mission Labo : stripe · Skool module 3 -->
# Webhooks Stripe et remboursements : ne jamais livrer deux fois, toujours couper l'accès
1. Le webhook est la source de vérité : checkout.session.completed livre, charge.refunded retire.
2. Vérifie la signature (en-tête Stripe-Signature, secret whsec_) et refuse un horodatage de plus de 5 minutes.
3. Stripe peut renvoyer le même évènement : enregistre l'identifiant de session avec une contrainte d'unicité, une 2e livraison ne crée rien.
4. Réponds 200 vite, fais le travail lourd ensuite ; sinon Stripe réessaie.
5. Remboursement : passe l'achat en « remboursé » et bloque le téléchargement ou l'accès.
6. Litige (charge.dispute.created) : marque l'achat, prépare tes preuves de livraison (date, téléchargements).
7. En mode test, déclenche chaque évènement depuis le tableau de bord ou la CLI Stripe et vérifie ta base.
Critère de réussite : un paiement test livré une seule fois, puis remboursé, et l'accès coupé.
