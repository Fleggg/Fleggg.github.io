# Fleggg.github.io

Sert les liens partagés par l'application [Recharge e-2008](https://github.com/Fleggg/recharge).

- `.well-known/assetlinks.json` : dit à Android que les liens `https://fleggg.github.io/recharge/` appartiennent à l'application. Il contient l'empreinte publique de la clé de signature : si la clé change, il faut la mettre à jour.
- `recharge/index.html` : page affichée quand le lien s'ouvre dans un navigateur, par exemple sans l'application ou sur un iPhone.
- `.nojekyll` : sans lui, GitHub Pages ne publierait pas le dossier `.well-known`.
