# Retail Sales & Business Performance Analytics

## Contexte

Ce projet simule une mission de Data Analytics réalisée pour une entreprise du secteur retail disposant de plusieurs années de données transactionnelles. L'entreprise commercialise différentes catégories de produits dans plusieurs régions. La direction souhaite comprendre les facteurs qui influencent son chiffre d'affaires et sa rentabilité afin d'identifier les produits, clients et zones géographiques les plus performants ou problématiques et de soutenir la prise de décision.

## Objectifs du projet

L'objectif du projet est d'analyser les performances commerciales de l'entreprise afin d'identifier les principaux leviers de croissance et de rentabilité et de formuler des recommandations basées sur les données. Plus en détails, nous allons :

- Analyser l'évolution des performances commerciales.
- Identifier les produits, catégories et zones géographiques les plus performants.
- Étudier la rentabilité des différentes activités.
- Analyser le comportement et la contribution des clients.
- Étudier l'impact des remises sur les performances.
- Construire un tableau de bord décisionnel permettant le suivi des principaux KPI.

## Questions métier

1. Comment évoluent le chiffre d'affaires et le profit dans le temps ?
2. Quelles catégories et sous-catégories génèrent le plus de chiffre d'affaires ?
3. Quelles catégories sont les plus ou les moins rentables ?
4. Quelles régions ou zones géographiques performent le mieux ?
5. Quels clients contribuent le plus aux performances commerciales ?
6. Existe-t-il des produits avec un chiffre d’affaires élevé mais une rentabilité faible ou négative ?
7. Quel est l'impact des remises sur la rentabilité ?
8. Existe-t-il des tendances saisonnières dans les ventes ?

## Dataset

Ce projet s'appuie sur le dataset **[Global Electronics Retailer](https://mavenanalytics.io/data-playground/global-electronics-retailer)**, qui simule l'activité commerciale d'une entreprise internationale spécialisée dans la vente de produits électroniques.

Le dataset permet de suivre les commandes réalisées par les clients dans différents magasins et pays. Pour chaque vente, il est notamment possible d'identifier le client, le produit acheté, la quantité commandée, le magasin ayant traité la commande, les dates de commande et de livraison ainsi que la devise utilisée. Des informations complémentaires sont également disponibles sur les caractéristiques des produits, leur prix de vente et leur coût, le profil géographique des clients, les magasins et les taux de change.

Les données sont réparties dans cinq tables métier principales :

- `Sales` : lignes de commandes et quantités vendues ;
- `Customers` : informations démographiques et géographiques sur les clients ;
- `Products` : catalogue des produits, marques, catégories, prix de vente et coûts ;
- `Stores` : localisation, surface et date d'ouverture des magasins ;
- `Exchange_Rates` : taux de change par date et devise.

Un sixième fichier, `Data_Dictionary`, documente les différents champs du dataset.

La table `Sales` constitue la table centrale des données transactionnelles. Son niveau de granularité correspond à la **ligne de commande** : une ligne représente un produit acheté au sein d'une commande. Elle est reliée aux autres tables par les identifiants du client, du produit et du magasin, ainsi que par la date et la devise pour les taux de change.

Ce dataset a été retenu car sa structure multi-tables permet de reproduire un cas d'analyse décisionnelle proche d'un environnement professionnel. Il offre notamment la possibilité d'étudier l'évolution des ventes, la rentabilité des produits, les performances géographiques et magasins ainsi que le comportement des clients, tout en mettant en pratique SQL, la modélisation dimensionnelle, la construction de KPI et la création d'un tableau de bord Power BI.

**Source :** Microsoft, via [Maven Analytics](https://mavenanalytics.io/data-playground/global-electronics-retailer).  
**Licence :** Public Domain (domaine public).



## Compréhension des données et audit qualité

Une première phase d'exploration et d'audit qualité a été réalisée avec **Python (Pandas)** sur les cinq tables du dataset, afin d'évaluer leur fiabilité, de comprendre leurs relations et de préparer leur exploitation analytique.

Les contrôles ont notamment porté sur :

- **La structure des données** : dimensions, types de variables et granularité des tables.
- **La qualité des données** : valeurs manquantes, doublons, unicité des identifiants et cohérence des valeurs.
- **L'intégrité référentielle** : vérification des relations entre les ventes et les référentiels associés.
- **La cohérence métier** : validité des prix, des coûts, des quantités, des dates et des taux de change.
- **La couverture des référentiels** : identification des produits et magasins sans transaction.

### Principaux résultats

L'audit n'a révélé aucune anomalie majeure bloquante pour l'exploitation analytique du dataset. Plusieurs particularités ont néanmoins été identifiées et documentées :

- **Ventes** : les dates de livraison manquantes correspondent aux ventes réalisées en magasin et ne nécessitent aucune imputation.
- **Produits** : les formats monétaires nécessitent une normalisation avant leur exploitation numérique.
- **Référentiels** : 25 produits et 9 magasins physiques ne présentent aucune transaction sur la période étudiée et seront conservés.
- **Taux de change** : le référentiel couvre l'intégralité de la période des ventes, sans interruption calendaire. La convention de conversion retenue a été documentée.

Les contrôles, investigations et décisions de traitement sont détaillés dans le notebook :

**[Consulter l'audit qualité des données](notebooks/01_data_audit.ipynb)**

Cette première phase constitue la base de la prochaine étape : **la conception du modèle de données analytique**.


## Conception du modèle analytique

À l'issue de l'audit qualité, un modèle analytique en étoile a été conçu afin de structurer les données pour les analyses SQL et la visualisation sous Power BI.

La démarche de modélisation s'est déroulée en deux étapes :

1. **Modélisation conceptuelle (MCD)** : identification des entités, des associations et des cardinalités à partir des données sources.
2. **Modélisation dimensionnelle** : conception d'un schéma en étoile organisé autour de `FactSales`, avec une granularité correspondant à une ligne de commande.

Le modèle final comprend :

- **Une table de faits** : `FactSales`, contenant les ventes et les indicateurs financiers estimés.
- **Quatre dimensions** : `DimCustomer`, `DimProduct`, `DimStore` et `DimDate`.
- **Un référentiel indépendant** : `Exchange_Rates`, conservé pour d'éventuelles conversions monétaires.

Les choix de conception ont été documentés et justifiés, notamment la granularité des données, les clés, les cardinalités, les mesures financières et la gestion des dates de commande et de livraison.

### Modèles de données

**Modèle conceptuel initial (MCD)**

![Modèle conceptuel initial](docs/mcd_source.svg)

**Modèle analytique en étoile**

![Schéma en étoile](docs/star_schema.png)

### Documentation détaillée

La documentation technique et fonctionnelle présente les tables, les relations, les règles de transformation, les contrôles qualité prévus ainsi que les justifications des décisions de modélisation.

**[Consulter la documentation complète du modèle analytique](docs/analytical_data_model.md)**



## Stack technique

- **Python (Pandas)** : exploration, contrôle et audit qualité des données.
- **Jupyter Notebook** : documentation des analyses, investigations et résultats.

**Technologies prévues pour les prochaines étapes :** PostgreSQL, SQL et Power BI (Power Query, DAX).



## Statut du projet

**Projet en cours de développement.**

- [x] Compréhension du dataset et audit qualité des cinq tables
- [x] Conception et documentation du modèle analytique des données
- [ ] Intégration et préparation des données dans PostgreSQL
- [ ] Analyses SQL et construction des KPI
- [ ] Développement du tableau de bord Power BI
- [ ] Synthèse des résultats et recommandations métier
