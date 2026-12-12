# Pronos Miss France

Un site d'une seule page (`index.html`) pour faire des pronostics Miss France en famille pendant l'émission.

## Utilisation
Ouvre `index.html` dans un navigateur, ou active GitHub Pages (Settings → Pages → branche, dossier `/`).

1. **Mes pronos** : ajoute chaque membre de la famille, puis chacun choisit **sa Miss France** et **son Top 15** avant l'émission.
2. **Résultats en direct** : au fil des annonces, l'hôte coche le Top 15 puis le Top 5, et enfin le classement final. Valider une étape ferme les pronos qui vont avec et ouvre les suivants (Top 5, puis classement final).
3. **Classement** : les points, le détail par étape et les pronos de chacun (ceux de l'étape en cours restent cachés jusqu'à l'annonce).

## Barème
| Prono | Points |
|---|---|
| Ta Miss France couronnée (choisie avant l'émission) | 10 (3 si elle est dans le Top 5) |
| Candidate trouvée dans le Top 15 | 1 |
| Candidate trouvée dans le Top 5 | 3 |
| Place exacte au classement final | 4 (10 pour la Miss France) |

## Plusieurs téléphones
Les données restent dans le navigateur (localStorage). Chaque joueur peut copier **son code** (onglet *Joueurs & candidates*) et l'envoyer à l'hôte, qui le colle pour l'importer. Une **sauvegarde complète** permet aussi de transférer toute la partie.

Les 30 régions sont préremplies : ajoute le nom des candidates dans *Joueurs & candidates*.
