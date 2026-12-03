Backlog TechStock – Équipe EscapePython
US1 – Importer le fichier des produits (Must)
En tant que gérant, je veux importer mon fichier produits.csv afin de ne plus saisir mon stock.
Critères d'acceptation :
Étant donné le fichier produits.csv fourni, quand je lance l'import, alors 24 produits sont enregistrés et 8 lignes sont rejetées.
Étant donné une ligne avec un prix « abc », quand je lance l'import, alors la ligne apparaît dans le fichier de rejets avec la raison « prix non numérique ».

US2 – Lister les produits (Must)
En tant que vendeur, je veux voir la liste de tous les produits afin de savoir ce que la boutique propose.

US3 – Rechercher un produit (Must)
En tant que vendeur, je veux rechercher un produit par son nom ou sa catégorie afin de répondre rapidement à un client.

US4 – Enregistrer une vente (Must)
En tant que vendeur, je veux enregistrer une vente afin de mettre le stock à jour immédiatement.
Critères d'acceptation :
Étant donné REF001 avec 45 en stock, quand je vends 5 unités, alors le stock passe à 40 et une vente de 99,50 € est enregistrée.
Étant donné REF011 avec 0 en stock, quand je vends 1 unité, alors la vente est refusée avec le message « Stock insuffisant ».

US5 – Voir les alertes de stock (Must)
En tant que responsable des achats, je veux voir la liste des produits dont le stock est inférieur ou égal au seuil d'alerte afin de savoir quoi recommander.

US6 – Voir les statistiques (Must)
En tant que gérant, je veux voir le chiffre d'affaires total afin de gérer ma boutique.
