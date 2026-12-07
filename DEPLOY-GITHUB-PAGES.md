# Publier ce portfolio sur GitHub Pages

Ce paquet contient l'export statique du portfolio (dossier `out/`) : HTML, CSS et JS purs, aucun serveur requis.

> **Important :** le fichier caché `.nojekyll` est inclus à la racine du paquet — il empêche GitHub Pages (Jekyll) d'ignorer les dossiers `_next/`. Copiez-le avec le reste, sans le renommer.

## Option A — Site utilisateur (recommandé, le plus simple)

1. Créez un dépôt GitHub nommé exactement **`djangogo33.github.io`** (ce nom active votre page personnelle à la racine).
2. Copiez le **contenu** du dossier `out/` dans ce dépôt (à la racine, pas le dossier lui-même).
3. Commitez et poussez :

```bash
git clone https://github.com/Djangogo33/djangogo33.github.io
cd djangogo33.github.io
# copier ici le contenu de out/
git add . && git commit -m "Portfolio" && git push
```

Le site sera en ligne sur `https://djangogo33.github.io` en 1-2 minutes. **Aucune configuration nécessaire** — les chemins sont déjà à la racine.

## Option B — Dépôt de projet (sous-chemin)

Si vous préférez un dépôt nommé `portfolio` (URL : `djangogo33.github.io/portfolio`), les chemins des assets doivent être préfixés. Demandez-moi de regénérer le build avec `basePath: "/portfolio"` et remplacez le contenu de `out/` avant de pousser.

## Remplacer votre portfolio actuel

Votre repo actuel `about-me` sert déjà `https://djangogo33.github.io/about-me/`. Vous pouvez :
- garder les deux (le nouveau à la racine via Option A), ou
- pousser ce contenu dans le dépôt `about-me` avec `basePath: "/about-me"` — demandez-moi la regénération.

## Mises à jour futures

Le site est généré depuis le projet Next.js complet (sources disponibles dans la conversation). Pour toute modification de contenu, demandez-la ici : je regénère et vous repoussez le nouveau `out/`.
