# Pronos Miss France

Un site d'une seule page (`index.html`) pour faire des pronostics Miss France en famille pendant l'émission, chacun sur son téléphone, sans compte ni appli.

## Mettre le site en ligne (GitHub Pages)
1. Settings → General → *Change visibility* → **Public** (GitHub Pages gratuit exige un dépôt public).
2. Settings → Pages → *Deploy from a branch* → choisir la branche du site, dossier `/ (root)` → Save.
3. Après une minute, le site est en ligne à `https://<utilisateur>.github.io/miss-france-/`.

## Déroulé de la soirée
1. **L'hôte** ajoute les prénoms de la famille (les 31 candidates 2027 sont déjà préremplies, modifiables dans *Réglages*), puis touche **Envoyer l'invitation** → WhatsApp / SMS.
2. **Chacun** ouvre le lien, touche son prénom, fait ses pronos (sa Miss + son Top 12) et touche **Envoyer mes pronos**. L'hôte touche le lien reçu : les pronos sont enregistrés.
3. **Top 12 annoncé** : l'hôte coche les 12 dans *Résultats*, valide, puis **Partager le classement**. Ce lien donne le classement et ouvre les pronos Top 5 sur le téléphone de chacun.
4. Même chose pour le **Top 5** (classement final à pronostiquer), puis le **couronnement**.
5. **Afficher en grand** montre le classement en plein écran (pour la télé ou la tablette).

## Barème
| Prono | Points |
|---|---|
| Ta Miss France couronnée (choisie avant l'émission) | 10 (3 si elle est dans le Top 5) |
| Candidate trouvée dans le Top 12 | 1 |
| Candidate trouvée dans le Top 5 | 3 |
| Place exacte au classement final | 4 (10 pour la Miss France) |

Les pronos et les résultats validés par l'hôte sont synchronisés automatiquement entre les téléphones via ntfy.sh (service public, sans compte). Les liens WhatsApp restent disponibles en secours.
