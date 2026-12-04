# Atelier 1 - Étape 2

| N° | Ma prévision | Résultat réel | Explication |
|---|---|---|---|
| 1 | A, D, C, B | A, D, C, B | Le code synchrone passe avant la promesse, puis le setTimeout. |
| 2 | 1, 3, 2 | 1, 3, 2 | Le setTimeout passe après le code synchrone. |
| 3 | début, fin, then 1, then 2 | début, fin, then 1, then 2 | Le code synchrone passe avant les deux then. |
| 4 | avant, f1, après, f2 | avant, f1, après, f2 | await met la fonction en pause sans bloquer le reste du code. |
| 5 | X, Y, Z | X, Y, Z | La fonction async ne contient pas de await, donc son contenu s'exécute directement. |
| 6 | go, fini, await, timeout 0, timeout 100 | go, fini, await, timeout 0, timeout 100 | Le code synchrone passe en premier, puis la suite du await et enfin les minuteurs. |
