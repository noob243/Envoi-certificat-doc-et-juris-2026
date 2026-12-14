# Certificats Doc & Juris

Application statique pour générer des certificats personnalisés, les télécharger (individuellement ou en ZIP) et préparer un message WhatsApp.

## Déploiement sur Vercel

1. Importez ce dossier comme projet dans Vercel.
2. Gardez le répertoire racine du projet à la racine de ce dossier. Aucun build ni installation de dépendances n’est nécessaire.
3. Déployez. La configuration `vercel.json` sert la page principale à l’URL racine.

Les certificats sont générés dans le navigateur. Les participants, le message et les statuts sont conservés dans le stockage local du navigateur. Les bibliothèques JSZip et jsPDF ainsi que la police Bodoni Moda sont chargées depuis des CDN.

## Envoi manuel sur WhatsApp

Le certificat personnalisé se télécharge avec le bouton « Image ». Le bouton « WhatsApp » ouvre une conversation avec le message personnalisé prêt à être envoyé. Joignez le certificat dans WhatsApp et envoyez-le vous-même. L’application ne transmet aucun message ni fichier par WaAPI et ne requiert aucun jeton API.
