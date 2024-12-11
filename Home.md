Travail fait avec l'aide de ChatGPT.

[Video Script Perso](https://youtu.be/gvb7ZT7dXh8)

# Résumé des Fonctionnalités du Système de Gestion d'Inventaire

Le système de gestion d'inventaire développé a pour but de faciliter l'organisation, la consultation, l'importation et la gestion des stocks d'une entreprise. Ce programme est conçu pour être utilisé via la ligne de commande et répond à un ensemble de besoins spécifiques. Voici un résumé des fonctionnalités principales, ainsi que des critères SMART associés pour chaque fonctionnalité.
# 1. Importation de fichiers CSV dans l'inventaire

Objectif : Permettre l'importation de fichiers CSV contenant des données sur les stocks de produits dans la base de données de l'inventaire.

* Spécifique : L'utilisateur peut importer un ou plusieurs fichiers CSV.
* Mesurable : Le système doit importer les fichiers avec succès et enregistrer chaque produit dans la base de données.
* Ambitieux : Faciliter l'ajout de nouveaux produits sans entrer manuellement les données.
* Réaliste : Le format attendu du fichier CSV est standardisé, ce qui simplifie l'importation.
* Temporel : Le processus d'importation est réalisé en quelques secondes, en fonction de la taille des fichiers.

### Commande :

`python main.py --import_files products.csv`


# 2. Affichage de l'inventaire

Objectif : Permettre à l'utilisateur de consulter l'intégralité de l'inventaire stocké dans la base de données.

* Spécifique : L'utilisateur peut voir tous les articles de l'inventaire, y compris leur nom, quantité, prix et catégorie.
* Mesurable : Le programme doit afficher chaque produit de l'inventaire sous forme de tableau.
* Ambitieux : L'affichage doit être rapide, même pour un grand nombre de produits.
* Réaliste : Le programme utilise des requêtes SQL simples pour récupérer et afficher les données.
* Temporel : L'affichage de l'inventaire se fait en moins de 2 secondes pour une taille d'inventaire raisonnable.

### Commande :

`python main.py --view`


# 3. Recherche d'articles par critère

Objectif : Permettre la recherche d'articles spécifiques dans l'inventaire selon des critères tels que le nom, la catégorie ou le prix.

* Spécifique : L'utilisateur peut rechercher par nom, catégorie, ou prix des produits.
* Mesurable : Les résultats de la recherche doivent être précis et refléter les critères spécifiés.
* Ambitieux : La recherche doit fonctionner rapidement et être flexible.
* Réaliste : Le programme utilise des filtres sur les champs de la base de données pour une recherche efficace.
* Temporel : Le résultat de la recherche est généré instantanément pour des critères simples.

### Commande :

`python main.py --search "name:Apple"`

ou encore

`python main.py --search "name:Apple" "category:Fruit"`


# 4. Génération d'un rapport récapitulatif

Objectif : Générer un rapport exportable (au format CSV) contenant un résumé des données d'inventaire par catégorie, y compris la quantité totale, le nombre d'articles et la valeur totale des produits.

* Spécifique : L'utilisateur peut générer un rapport regroupant l'inventaire par catégorie.
* Mesurable : Le rapport contient les données agrégées pour chaque catégorie.
* Ambitieux : Le rapport permet à l'utilisateur de visualiser rapidement l'état global de l'inventaire.
* Réaliste : Le programme génère le rapport en utilisant des requêtes SQL de regroupement pour extraire les informations nécessaires.
* Temporel : Le rapport est généré en quelques secondes.

### Commande :

`python main.py --report`


# 5. Suppression d'un article par ID

Objectif : Permettre la suppression d'articles spécifiques de l'inventaire en utilisant l'ID de l'article.

* Spécifique : L'utilisateur peut supprimer un article en spécifiant son ID unique.
* Mesurable : Le programme doit supprimer l'article de l'inventaire et afficher un message de confirmation.
* Ambitieux : Cette fonctionnalité garantit un contrôle précis sur l'inventaire, permettant de retirer des produits obsolètes ou erronés.
* Réaliste : Le système utilise des requêtes SQL basiques pour supprimer les enregistrements de la base de données.
* Temporel : La suppression se fait en quelques secondes.

### Commande :

`python main.py --delete 3`

# 6. Objectif : Ajouter de nouveaux produits à la base de données.

* Spécifique : L'utilisateur peut ajouter de nouveaux produits à la base de données en fournissant des informations comme le nom, la quantité, le prix et la catégorie.
* Mesurable : Les produits ajoutés doivent être enregistrés dans la base de données et leur présence vérifiée par une requête de recherche.
* Ambitieux : Simplifier l'ajout de nouveaux produits en automatisant le processus d'enregistrement et en validant les entrées.
* Réaliste : Les informations doivent être fournies dans un format standardisé et validées avant l'ajout à la base de données.
* Temporel : L'ajout de nouveaux produits doit être effectué en moins de 5 secondes.

Commande :

`python main.py --add_product "Apple" 10 1.2 "Fruit"`


# Conclusion

Le programme développé permet de répondre à plusieurs besoins critiques d'une entreprise pour gérer son inventaire efficacement. Grâce à des fonctionnalités comme l'importation rapide de fichiers CSV, la consultation de l'inventaire, la recherche de produits, la génération de rapports récapitulatifs et la suppression d'articles, l'entreprise peut maintenir une gestion fluide et bien organisée de ses stocks.

En résumé, ce programme est conçu pour être simple à utiliser, rapide dans son exécution et adaptable aux besoins courants d'une gestion d'inventaire. Ses fonctionnalités sont mesurables, réalisables et permettent une gestion proactive des stocks de manière automatique et sans effort manuel supplémentaire.
