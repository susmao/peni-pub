# peni-pub

Images et vidéos de publicité affichées dans l'application **PéniAcadémie BF**.

| Élément | Rôle |
|---|---|
| `annonces/` | Images et vidéos envoyées par PéniGérant |
| `index.html` | Page d'accueil du site : elle montre que GitHub Pages fonctionne |
| `.nojekyll` | Demande à GitHub de publier les fichiers tels quels |

## Fonctionnement

1. Le gérant choisit une image ou une vidéo dans PéniGérant et touche **Publier**.
2. PéniGérant l'ajoute dans `annonces/`, puis GitHub Pages la met en ligne.
3. PéniAcadémie la télécharge une seule fois et la garde sur le téléphone.
4. À la publicité suivante, PéniGérant supprime l'ancien fichier.

Il n'y a rien à faire à la main dans ce dépôt.

## Réglages nécessaires

- Dépôt **public**.
- **Settings → Pages** → *Deploy from a branch* → `main` → `/ (root)` → *Save*.

Ce dépôt est visible par tous : n'y mettez jamais de clé d'accès, de mot de
passe, ni de `google-services.json`. 
