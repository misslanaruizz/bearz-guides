<!-- publié : Discord 14/12 · mission Labo : stripe -->
# Stripe : tester un paiement sans risque avant de l'ouvrir aux clients
1. Activez le mode Test dans le tableau de bord Stripe : rien n'est débité pour de vrai.
2. Créez une clé restreinte avec le minimum de droits (ex. Checkout Sessions en écriture), jamais la clé secrète complète.
3. La clé va dans un secret côté serveur (variable d'environnement), jamais dans le HTML ni dans Git.
4. Payez avec les cartes de test officielles (doc Stripe, page Testing) : une carte qui passe, puis une carte refusée.
5. Ne livrez jamais sur la seule page de retour : revérifiez la session auprès de l'API Stripe (payment_status = paid, bon montant).
6. Webhook : vérifiez la signature Stripe-Signature et traitez chaque événement une seule fois (Stripe peut le renvoyer).
7. Testez un remboursement : l'accès doit se couper tout seul.
8. Tout est vert ? Alors seulement, clé live restreinte, même procédure.
