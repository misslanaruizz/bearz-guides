<!-- mission Labo : domaine et mail -->
# E-mail pro qui arrive en boîte de réception : SPF, DKIM, DMARC en 8 étapes
1. Utilise une adresse sur ton domaine (contact@tondomaine.fr) : une adresse gratuite fait moins sérieux et finit plus souvent en spam.
2. SPF : un seul enregistrement TXT qui commence par v=spf1 et liste les services qui envoient pour toi (ton hébergeur mail, ton outil d'envoi), terminé par ~all.
3. Ne crée jamais deux enregistrements SPF : fusionne-les, sinon les deux sont ignorés.
4. DKIM : active la signature chez ton fournisseur mail et publie la clé qu'il te donne (enregistrement TXT ou CNAME).
5. DMARC : ajoute un TXT _dmarc avec v=DMARC1; p=none; rua=mailto:ton-adresse pour recevoir les rapports sans rien bloquer.
6. Envoie-toi un message vers une boîte Gmail et ouvre « Afficher l'original » : SPF, DKIM et DMARC doivent indiquer PASS.
7. Après deux semaines de rapports propres, passe DMARC à p=quarantine.
8. Note tes enregistrements DNS dans un fichier de suivi : c'est ce qui casse en premier lors d'un changement d'hébergeur.
