Résumé des Fonctionnalités du Système de Gestion d'Inventaire

Le système de gestion d'inventaire développé a pour but de faciliter l'organisation, la consultation, l'importation et la gestion des stocks d'une entreprise. Ce programme est conçu pour être utilisé via la ligne de commande et répond à un ensemble de besoins spécifiques. Voici un résumé des fonctionnalités principales, ainsi que des critères SMART associés pour chaque fonctionnalité.
# 1. Importation de fichiers CSV dans l'inventaire

Objectif : Permettre l'importation de fichiers CSV contenant des données sur les stocks de produits dans la base de données de l'inventaire.

    * Spécifique : L'utilisateur peut importer un ou plusieurs fichiers CSV.
*     Mesurable : Le système doit importer les fichiers avec succès et enregistrer chaque produit dans la base de données.
*     Ambitieux : Faciliter l'ajout de nouveaux produits sans entrer manuellement les données.
*     Réaliste : Le format attendu du fichier CSV est standardisé, ce qui simplifie l'importation.
*     Temporel : Le processus d'importation est réalisé en quelques secondes, en fonction de la taille des fichiers.

Commande :
python main.py --import_files products.csv
