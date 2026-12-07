## Atelier 3 – Dépendances

| Test | Résultat obtenu | Statut |
|---|---|---|
| Total de la commande 102 | Total correct | Réussi |
| Première ligne de commande | Ligne correcte | Réussi |
| Durée d'exécution | 690 ms (moins de 900 ms) |  Réussi |
| nomsDesPlatsFaux | Retourne un tableau vide | Piège asynchrone |
| prixDesPlatsFaux | Retourne des promesses en attente | Piège asynchrone |
| nomsDesPlats | Fonctionne correctement avec Promise.all | Réussi |
| prixDesPlats | Fonctionne correctement avec Promise.all | Réussi |
| traiterParLots | Respecte l'ordre des éléments | Réussi |

### Temps d'exécution des lots

| Taille du lot | Durée | Nombre de stocks |
|---|---:|---:|
| 1 | 9756 ms | 12 |
| 4 | 2437 ms | 12 |
| 6 | 1633 ms | 12 |
| 12 | 825 ms | 12 |

