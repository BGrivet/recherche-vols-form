# recherche-vols-form

Formulaire de lancement des recherches de vols de Bruno, publié par GitHub Pages.

- Page statique unique (`index.html`), **sans aucun secret**.
- Au premier usage sur un appareil, on y colle un jeton GitHub *fine-grained* limité au dépôt
  privé `veille-vols` (permission *Actions : read and write*). Il reste dans le navigateur
  (localStorage) et sert uniquement à lancer le workflow `recherche_vols.yml` et à lire la liste
  des derniers lancements.
- Le moteur, le cahier des charges et le journal du chantier sont dans le dépôt privé `veille-vols`.
