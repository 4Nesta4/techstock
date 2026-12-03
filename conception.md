Conception TechStock – Équipe EscapePython
Rôle de chaque fichier
| Fichier | À quoi il sert (en une phrase) |
|---|---|
| config.py | regroupe les constantes (chemins des fichiers, séparateurs ";" etc..)|
| csv_service.py | il lit un csv et le transforme en liste |
| validation.py | il nettoie et valide une ligne (ex: il renvoi un produit ou révèle une erreur) |
| database.py | contient les requettes sql |
| metier.py | apllique les règles RG1 à RG10 |
| main.py | lit les saisies de l'utilisateur et affiche les résulats |

Règles de gestion → fonctions
| Règle | Fonction | Fichier |
|---|---|---|
| RG1 – référence unique | importer_produits (doublons détectés avec un set) + contrainte UNIQUE | metier.py + schema.sql |
| RG2 – prix ≥ 0, quantité ≥ 0 | convertir_prix, convertir_entier + contraintes CHECK | validation.py + schema.sql |
| RG3 – seuil 5 / fournisseur Inconnu | valider_produit | validation.py |
| RG4 – vente : quantité > 0 et ≤ stock | enregistrer_vente | metier.py |
| RG5 – la vente diminue le stock | enregistrer_vente (décide) → modifier_quantite (UPDATE SQL) | metier.py → database.py |
| RG6 – alerte si quantité <= seuil | produits_en_alerte | database.py |
| RG7 – pas de suppression d'un produit vendu | supprimer_produit (bonus) | metier.py |
| RG8 – lignes invalides → fichier de rejets | importer_produits | metier.py |
| RG9 – l'historique ne touche pas le stock | importer_ventes (bonus) | metier.py |
| RG10 – prix figé au moment de la vente | enregistrer_vente → inserer_vente (enregistre prix_unitaire) | metier.py → database.py |

Parcours d'une ligne CSV
produits.csv → lire_csv() → valider_produit() → inserer_produit() → techstock.db
Si la ligne est invalide : valider_produit() lève une ErreurValidation → la ligne va dans exports/rejets_produits.csv

Les tables

produits
| Colonne | Type | Contraintes |
|---|---|---|
| id | INTEGER | clé primaire auto-incrémentée |
| reference | TEXT | obligatoire, UNIQUE (RG1) |
| nom | TEXT | obligatoire |
| categorie | TEXT | obligatoire |
| prix | REAL | obligatoire, CHECK prix >= 0 (RG2) |
| quantite | INTEGER | obligatoire, CHECK quantite >= 0 (RG2) |
| seuil_alerte | INTEGER | obligatoire, 5 par défaut (RG3) |
| fournisseur | TEXT | facultatif |

ventes
| Colonne | Type | Contraintes |
|---|---|---|
| id | INTEGER | clé primaire auto-incrémentée |
| produit_id | INTEGER | obligatoire, clé étrangère vers produits(id) |
| date_vente | TEXT | obligatoire, format AAAA-MM-JJ |
| quantite | INTEGER | obligatoire, CHECK quantite > 0 (RG4) |
| prix_unitaire | REAL | obligatoire (RG10) |

Relation : 1 produit → 0 à N ventes.

Décisions techniques (relecture du Tech Lead)
PRAGMA foreign_keys = ON dans get_connexion() ; ON DELETE RESTRICT sur ventes.produit_id (RG7).
Une vente = une transaction : seul enregistrer_vente() fait commit() / rollback() ; database.py ne fait jamais de commit.
Réimport : vider_tables() avant l'import ; une IntegrityError est attrapée dans importer_produits() et envoyée dans les rejets.
Seuil par défaut (5) défini une seule fois dans config.py.

