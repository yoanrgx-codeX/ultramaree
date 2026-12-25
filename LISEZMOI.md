# Ultramarée, version web

Jeu de survie en radeau original, jusqu'à 6 joueurs, sans compte pour les joueurs.

## Mettre en ligne (gratuit, une seule fois)

1. **GitHub** : crée un compte sur github.com, puis un dépôt nommé `ultramaree` (privé si tu veux).
2. Dans le dépôt vide, clique sur « uploading an existing file », ouvre le dossier `ultramaree` sur ton ordinateur et glisse **tout son contenu** : `public`, `src`, `package.json`, `wrangler.jsonc`, etc. Valide avec « Commit changes ».
3. **Cloudflare** : crée un compte gratuit sur dash.cloudflare.com, va dans « Workers & Pages », puis « Create application », et choisis GitHub.
4. Sélectionne le dépôt. Garde le nom `ultramaree` et la commande `npx wrangler deploy`, sans commande de build. Clique sur « Save and Deploy ».
5. Au bout d'une minute ou deux, Cloudflare donne une adresse en `.workers.dev`. C'est le lien du jeu.

`wrangler.jsonc` doit être à la racine du dépôt, pas dans un sous-dossier.

## Jouer

- « Créer une partie à plusieurs » affiche un code de 5 lettres. « Inviter un pote » envoie le lien.
- Le même code rouvre la partie plus tard. Une partie abandonnée est effacée après 90 jours.
- Sur téléphone : menu du navigateur, « Ajouter à l'écran d'accueil », pour jouer en plein écran.

## Tester sur ton ordinateur

Avec Node.js installé : `npm install`, puis `npm run dev`.

## Contenu

- `src/worker.js` : le serveur de parties.
- `public/` : le jeu. `content.js` contient les mers, recettes, coûts et textes ; `music.js` la musique.
- Bibliothèque three.js (licence MIT). Polices Dela Gothic One et Outfit (licence OFL).
