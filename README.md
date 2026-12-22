# Terraphy · fiche Concentration · maquette

Aperçu de travail Convtek, non indexé. Build seul, les sources sont dans Convtek OS :
`05-Exports/terraphy-reproduce-concentration`.

Liens utiles :
- Après : https://convtek.github.io/lp-terraphy-concentration/?v=apres
- Après, sur un autre produit : https://convtek.github.io/lp-terraphy-concentration/?v=apres&produit=stress
- Avant (la fiche en ligne reproduite) : https://convtek.github.io/lp-terraphy-concentration/?v=avant

Réglages dans l'adresse : `v=avant|apres`, `produit=stress` (24 produits), `aff=pct|flacons|euros`, `sel=actuel|1|2|3`, `barre=0` pour cacher la barre de réglages.

Republier : dans le dossier du projet, `npx tsc -b && npx vite build --base ./ --outDir <copie de ce dépôt>`,
puis remettre dans index.html `noindex, nofollow` et le titre, garder robots.txt, .nojekyll et ce README, et pousser sur `main`.
Les images produit sont appelées depuis le CDN de Terraphy, rien n'est copié ici à part le logo.
