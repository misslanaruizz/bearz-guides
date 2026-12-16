<!-- mission Labo : domaine et mail -->
# E-mail pro qui arrive en boîte de réception : SPF, DKIM, DMARC en 8 étapes
1. Utilisez une adresse sur votre domaine (contact@votredomaine.fr) : une adresse gratuite fait moins sérieux et finit plus souvent en spam.
2. SPF : un seul enregistrement TXT qui commence par v=spf1 et liste les services qui envoient pour vous (votre hébergeur mail, votre outil d'envoi), terminé par ~all.
3. Ne créez jamais deux enregistrements SPF : fusionnez-les, sinon les deux sont ignorés.
4. DKIM : activez la signature chez votre fournisseur mail et publiez la clé qu'il vous donne (enregistrement TXT ou CNAME).
5. DMARC : ajoutez un TXT _dmarc avec v=DMARC1; p=none; rua=mailto:votre-adresse pour recevoir les rapports sans rien bloquer.
6. Envoyez-vous un message vers une boîte Gmail et ouvrez « Afficher l'original » : SPF, DKIM et DMARC doivent indiquer PASS.
7. Après deux semaines de rapports propres, passez DMARC à p=quarantine.
8. Notez vos enregistrements DNS dans un fichier de suivi : c'est ce qui casse en premier lors d'un changement d'hébergeur.
