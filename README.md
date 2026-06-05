# Cubons.base.saine.feuille.tarif

Version d’essai construite sur **Cubons — base saine**.

## Objectif

Ajouter une feuille / un onglet **Tarifs** sans modifier le moteur de calcul validé.

## Nouveautés

- Onglet dédié **Tarifs**.
- Tarifs feuillus par essence :
  - Adrian I ;
  - Adrian II ;
  - Adrian IV ;
  - Chaudé 8 ;
  - Chaudé 9 ;
  - Chaudé 10 ;
  - Chaudé 11 ;
  - Chaudé 12.
- Tarifs résineux conservés dans le même onglet : H45, V45, tarif Schaeffer automatique et correction manuelle.

## Sécurité métier

- Adrian II reste le calcul actif des feuillus.
- Adrian I reste utilisé uniquement pour le chêne supérieur.
- Adrian IV et Chaudé 8 à 12 sont sélectionnables mais non activés dans le calcul tant que les formules/tables ne sont pas validées.
- Le moteur feuillus/résineux et les exports existants ne sont pas modifiés.

## Fichiers

- `index.html`
- `app.js`
- `styles.css`
- `jszip.min.js`
- `manifest.webmanifest`
- `service-worker.js`
- `modele-cubage-feuillus.xlsx`
- `modele-cubage-resineux.xlsx`
- `icon-192.png`
- `icon-512.png`
- `README.md`

## Version

`appVersion = cubons.base.saine.feuille.tarif`

`schemaVersion = 6`


## Correctif résineux — tarif manuel

Lorsque le tarif Schaeffer est choisi manuellement, Cubons utilise désormais le V45 correspondant au numéro de tarif manuel comme V45 actif.

Règle appliquée :

1. si un tarif manuel est sélectionné : V45 actif = V45 de ce tarif ;
2. sinon : V45 actif = V45 calculé à partir de H45.

Ce correctif permet de cuber un résineux même lorsqu’aucune H45 n’est saisie, à condition qu’un tarif manuel Schaeffer valide soit choisi.
