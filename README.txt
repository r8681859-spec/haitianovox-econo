
Haïtianovox-Econo - AdSense demo version
----------------------------------------

Contenu:
- index.html
- actualites.html
- developpement.html
- analyses.html
- contact.html
- css/style.css
- images/pub-banniere.svg (demo)
- images/pub-verticale.svg (demo)

Ce projet contient des emplacements de publicité configurés avec des
placeholders AdSense. Ils ne servent que de maquette et n'affichent pas
d'annonces réelles tant que vous n'avez pas remplacé les valeurs.

Remplacer les placeholders:
1) Obtenez un identifiant AdSense (après inscription) du type:
   ca-pub-XXXXXXXXXXXXXXXX
2) Connectez-vous à votre compte AdSense et créez des unités publicitaires.
   Vous obtiendrez des "ad slot" (numéros) pour chaque emplacement.
3) Ouvrez les fichiers HTML et remplacez:
   - data-ad-client="ca-pub-XXXXXXXXXXXXXXX" par votre vrai ca-pub-...
   - data-ad-slot="1111111111" (top) et data-ad-slot="2222222222" (side)
     par les valeurs fournies par AdSense.
4) Supprimez les images de fallback (images/pub-*.svg) si vous voulez que seul
   le code AdSense soit chargé.
5) Déployez sur Netlify (ou autre) et vérifiez que les annonces s'affichent.
   (Google peut demander un temps de validation pour votre site.)

Note importante:
- Ne cliquez pas toi-même sur tes propres annonces (policy Google AdSense).
- Respectez les règles de format et de contenu d'AdSense.
