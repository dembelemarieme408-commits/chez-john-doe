## Questions 2 et 4

| Version | Durée mesurée | Ce que montre le terminal du serveur |
|---|---|---|
| Séquentielle | 9694 ms | Les requêtes arrivent une par une. |
| Concurrente | 812 ms | Les requêtes arrivent presque en même temps. |
  
### Étape 3 : Séquentiel ou concurrent ?

| Situation | Réponse | Justification |
| :--- | :--- | :--- |
| a- Carte + commandes sur la même page | Concurrent | Pas de dépendance entre les deux, on lance tout en même temps |
| b- Créer une commande puis afficher son numéro | Séquentiel | Il faut la réponse de création pour avoir le numéro |
| c- Commande puis détail de ses plats | Les deux | D'abord la commande (séquentiel),puis tous les plats d'un coup(concurrent) |
| d-  SMS à 3 clients | Concurrent | Chaque SMS est indépendant |
| e-  Connexion (jeton) puis profil | Séquentiel | Le profil a besoin du jeton reçu à la connexion |
| f-  Stock de 6 plats puis valider le panier | Concurrent (puis séquentiel) | On vérifie les 6 stocks ensemble, puis on valide le panier après |