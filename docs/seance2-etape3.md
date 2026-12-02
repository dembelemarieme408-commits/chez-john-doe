### Atelier 3 — Étape 3 : Choisir la bonne structure
| Situation | Structure | Pourquoi |
| :--- | :--- | :--- |
| a - Carte triée par prix | Tableau | Il garde l'ordre et permet de trier avant d'afficher. |
| b - Prix par id, très souvent | Map | Elle trouve vite avec `.get(id)` sans tout parcourir. |
| c - Numéros déjà envoyés | Set | Il évite les doublons et vérifie vite avec `.has()`. |
| d - Réglages de l'appli | Objet | Il regroupe des réglages nommés (devise, frais, tél.). |
| e -Ventes par plat sur le mois | Map | Elle compte facilement le total pour chaque plat. |
| f - Étapes d'une livraison | Tableau | Il garde les étapes dans l'ordre du début à la fin. |


### Atelier 3 — Étape 4 : Mesure (`node seance-2/mesure.js`)
Résultats mesure (`node seance-2/mesure.js`) :
- 100 000 plats, 10 000 recherches par id
- Tableau + find : 3759.7 ms
- Map + get : 28.7 ms (construction de la Map comprise)
- Mêmes résultats : oui
- Écart : 3759.7 / 28.7 ≈ 131 → la Map est environ 131 fois plus rapide.