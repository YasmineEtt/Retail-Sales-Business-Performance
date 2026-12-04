# Modèle analytique — Retail Sales & Business Performance Analytics

**Projet :** Global Electronics Retailer (Maven Analytics)  
**Statut :** conception validée ; implémentation ETL et PostgreSQL à réaliser  
**Modélisation :** schéma en étoile (star schema)  
**Devise de référence :** USD

## 1. Objet et périmètre

Ce document décrit le modèle analytique cible conçu à partir des fichiers `Sales`, `Customers`, `Products`, `Stores` et `Exchange_Rates`. Il complète le notebook d'audit `notebooks/01_data_audit.ipynb` : l'audit établit l'état des données sources ; ce document explique les choix de modélisation, leur justification, leurs conséquences et les règles à appliquer lors de la préparation et du chargement.

Le modèle doit permettre d'analyser les ventes dans le temps, par produit, catégorie, client, géographie, magasin et canal, ainsi que les marges **estimées**. Il doit également permettre d'identifier les produits et magasins sans ventes. Le périmètre initial couvre les ventes datées du **01/01/2016 au 20/02/2021**.

**Limite essentielle :** les fichiers de ventes ne contiennent pas le prix effectivement facturé sur chaque ligne. Les montants financiers sont calculés à partir des prix et coûts figurant dans le catalogue `Products` ; ils ne constituent pas une comptabilité transactionnelle certifiée.

## Modèle conceptuel initial (MCD)

Avant la conception du modèle analytique, un **modèle conceptuel de données (MCD)** a été élaboré à partir des cinq tables sources du dataset *Global Electronics Retailer*.

Cette étape a permis d'identifier les entités, leurs attributs et identifiants, de formaliser les associations et cardinalités, et de confronter ces relations aux résultats de l'audit qualité.

![Modèle conceptuel initial](mcd_source.png)

Le MCD sert de **point de départ à la modélisation analytique**, mais ne constitue pas le schéma destiné aux analyses. Le passage au **schéma en étoile** répond à des besoins différents : agréger les ventes selon plusieurs axes métier et simplifier les analyses SQL et Power BI.

Cette évolution a conduit à définir `FactSales` au grain de la ligne de commande, à organiser les informations descriptives en dimensions (`DimCustomer`, `DimProduct`, `DimStore`), à créer `DimDate` pour les analyses temporelles et à conserver `Exchange_Rates` comme référentiel indépendant.

## 2. Vue d'ensemble et architecture

Le modèle comprend une table centrale `FactSales` et quatre dimensions : `DimCustomer`, `DimProduct`, `DimStore`, `DimDate`. La table `Exchange_Rates` est conservée comme **référentiel indépendant**, en dehors de l'étoile principale. Le diagramme suivant représente le modèle relationnel cible ; les tables ne sont pas encore créées dans PostgreSQL.

![Schéma en étoile du modèle analytique](star_schema.png)

**Pourquoi un schéma en étoile ?** Les analyses portent sur des mesures de ventes à agréger selon plusieurs axes descriptifs. Une table de faits centrale et des dimensions séparées rendent la granularité explicite, facilitent les filtres et regroupements SQL, et conviennent à un futur modèle Power BI. Cette organisation évite aussi de répéter tous les attributs des clients, produits et magasins dans chaque ligne de vente.

## 3. Granularité et identité de la table de faits

**Grain de `FactSales` : une ligne de commande, et non une commande entière.** Les données sources contiennent **62 884 lignes** pour **26 326 commandes distinctes**. Une commande peut contenir plusieurs produits : une agrégation préalable au niveau commande supprimerait le détail produit et empêcherait certaines analyses par article.

La clé primaire retenue est **(`OrderNumber`, `LineItem`)**. L'audit a confirmé l'unicité de cette combinaison ; aucun des deux attributs n'est unique séparément. Nous ne créons pas de clé artificielle `SalesKey`, car la clé composite suffit pour ce jeu de données figé et aucun besoin de référencement externe de la ligne de fait n'a été identifié. Les numéros `LineItem` ne sont pas renumérotés, même lorsque la séquence d'une commande présente des trous.

**Contrat de granularité :** le pipeline doit produire **62 884 lignes**, sans doublon de (`OrderNumber`, `LineItem`) et sans perte ni multiplication de lignes à la suite des jointures.

## 4. Dictionnaire des tables

### 4.1 `FactSales` — faits de vente

| Champ | Type PostgreSQL cible | Rôle / règle |
|---|---|---|
| `OrderNumber` | `INTEGER NOT NULL` | Identifiant de commande ; composante de la PK |
| `LineItem` | `INTEGER NOT NULL` | Numéro de ligne dans la commande ; composante de la PK |
| `CustomerKey` | `INTEGER NOT NULL` | FK vers `DimCustomer` |
| `ProductKey` | `INTEGER NOT NULL` | FK vers `DimProduct` |
| `StoreKey` | `INTEGER NOT NULL` | FK vers `DimStore` |
| `OrderDateKey` | `INTEGER NOT NULL` | FK vers `DimDate` pour la date de commande |
| `DeliveryDateKey` | `INTEGER NULL` | FK vers `DimDate` pour la date de livraison, facultative |
| `CurrencyCode` | `VARCHAR(3)` | Code devise de la ligne source ; attribut conservé pour traçabilité |
| `Quantity` | `INTEGER NOT NULL` | Quantité vendue ; mesure additive |
| `SalesAmountUSD` | `NUMERIC(14,2)` | Montant estimé des ventes en USD |
| `TotalCostUSD` | `NUMERIC(14,2)` | Coût estimé total en USD |
| `GrossProfitUSD` | `NUMERIC(14,2)` | Profit brut estimé en USD |

**Mesures calculées pendant l'ETL Python :**

```text
SalesAmountUSD = Quantity × UnitPriceUSD
TotalCostUSD   = Quantity × UnitCostUSD
GrossProfitUSD = SalesAmountUSD − TotalCostUSD
```

Les prix et coûts sont récupérés dans `Products` via `ProductKey`. Le calcul est effectué **avant** le chargement dans les tables analytiques PostgreSQL : cela simplifie les requêtes de restitution et rend les montants disponibles à plusieurs outils. Les montants sont traités avec une précision décimale adaptée ; la politique d'arrondi sera explicitée et testée dans l'ETL.

**Pourquoi ne pas stocker `GrossMarginRate` ?** Un ratio n'est pas additif. Il doit être calculé **après agrégation**, selon la formule `SUM(GrossProfitUSD) / NULLIF(SUM(SalesAmountUSD), 0)`, et non par somme ou moyenne simple des pourcentages des lignes. Le calcul pourra être réalisé dans SQL ou DAX selon le besoin.

### 4.2 `DimCustomer` — clients

**Clé primaire :** `CustomerKey`. **Grain :** un client par ligne. **Volume source :** 15 266 clients.

Champs : `CustomerKey`, `Gender`, `Name`, `City`, `StateCode`, `State`, `ZipCode`, `Country`, `Continent`, `Birthday`.

**Pourquoi conserver ces attributs ?** Ils permettent de segmenter les ventes selon le profil et la géographie du client. `Birthday` est conservé comme date d'origine plutôt qu'un âge courant figé : pour analyser l'âge au moment d'une vente historique, il faudra le calculer à partir de la date de naissance **et de la date de commande**. Les dix valeurs manquantes de `StateCode` repérées dans l'audit ne justifient pas de supprimer les clients.

### 4.3 `DimProduct` — catalogue produits

**Clé primaire :** `ProductKey`. **Grain :** un produit par ligne. **Volume source :** 2 517 produits.

Champs : `ProductKey`, `ProductName`, `Brand`, `Color`, `UnitCostUSD`, `UnitPriceUSD`, `SubcategoryKey`, `Subcategory`, `CategoryKey`, `Category`.

Les prix et coûts, initialement sous forme de texte avec `$` et séparateurs de milliers, sont nettoyés et convertis en numériques **avant chargement**. Les identifiants de catégorie et sous-catégorie sont conservés comme attributs descriptifs ; nous ne créons pas de dimensions séparées à ce stade.

**Pourquoi conserver les 25 produits sans ventes ?** Les supprimer empêcherait de répondre à « quels produits n'ont jamais été vendus ? » et fausserait la taille du catalogue. `DimProduct` contient donc **2 517** produits, dont **2 492** associés à des ventes et **25** sans ventes. Une dimension peut exister sans ligne correspondante dans la table de faits.

**Limite historique :** le catalogue fourni est un instantané. Les prix et coûts ne constituent pas un historique des tarifs transactionnels ; les marges calculées sont donc estimatives. Aucune gestion de versions de produits (SCD de type 2) n'est mise en œuvre pour ce dataset figé.

### 4.4 `DimStore` — magasins et canal de vente

**Clé primaire :** `StoreKey`. **Grain :** un magasin physique ou le canal Online par ligne. **Volume source :** 67 enregistrements (66 magasins physiques et une entrée Online).

Champs : `StoreKey`, `Country`, `State`, `SquareMeters`, `OpenDate`, `SalesChannel`.

`StoreKey = 0` désigne **Online** ; les autres clés désignent les magasins physiques. `SalesChannel` est dérivé (`Online` ou `Physical`) afin de faciliter les comparaisons entre canaux, sans créer une dimension supplémentaire. `SquareMeters` reste `NULL` pour Online, car la surface physique n'y est pas applicable. `OpenDate` est conservée plutôt qu'un âge de magasin figé.

**Pourquoi conserver les 9 magasins physiques sans ventes ?** Pour permettre les analyses de couverture et d'activité des magasins, y compris les points de vente sans transaction dans la période étudiée.

### 4.5 `DimDate` — calendrier

**Clé primaire :** `DateKey`, entier au format `YYYYMMDD`. **Grain :** un jour calendaire. **Période initiale :** du 01/01/2016 au 20/02/2021, à étendre si une date de livraison dépasse cette borne.

Champs : `DateKey`, `Date`, `Year`, `Quarter`, `Month`, `MonthName`, `Day`, `DayOfWeek`, `DayName`, `IsWeekend`.

**Pourquoi générer toutes les dates, même sans vente ?** Une dimension créée uniquement à partir des dates présentes dans `Sales` omettrait les jours sans transaction. Le calendrier complet permet des séries temporelles continues, des comparaisons de périodes homogènes et l'affichage explicite des jours à zéro vente (avec jointure appropriée et `COALESCE` dans SQL). Convention prévue : lundi = 1, dimanche = 7 ; `IsWeekend` vrai pour samedi et dimanche.

**Pourquoi une seule dimension pour deux dates ?** `OrderDateKey` et `DeliveryDateKey` décrivent deux rôles du même calendrier : c'est une *role-playing dimension*. Les deux FKs existent dans PostgreSQL. Dans Power BI, avec une seule table calendrier, la relation sur `OrderDateKey` sera normalement active et celle sur `DeliveryDateKey` inactive, activable dans les mesures concernées avec `USERELATIONSHIP()`. Cette notion **active/inactive relève de Power BI**, pas des contraintes FK PostgreSQL.

**Pourquoi `DeliveryDateKey` peut-il être `NULL` ?** L'audit a trouvé **49 719 dates de livraison absentes (79,06 %)**, correspondant aux ventes physiques. Remplacer ces valeurs par la date de commande inventerait une date de livraison et pourrait fausser les délais moyens. Les valeurs sont donc conservées comme `NULL` ; les analyses de délai devront sélectionner les transactions pertinentes.

### 4.6 `Exchange_Rates` — référentiel indépendant

**Clé primaire composite :** (`Date`, `Currency`). Champs : `Date`, `Currency`, `Exchange`. **Volume source :** 11 215 lignes, soit 2 243 jours × 5 devises (USD, EUR, GBP, CAD, AUD), du 01/01/2015 au 20/02/2021.

**Pourquoi hors de l'étoile ?** `UnitPriceUSD` et `UnitCostUSD` sont déjà en USD. Les trois mesures de `FactSales` peuvent donc être calculées sans taux de change. Le référentiel est conservé pour une conversion future demandée dans SQL ou Power BI, sans complexifier le modèle initial. Avant tout usage, il faudra confirmer le sens du taux (`Exchange`) et choisir la date de conversion. Une conversion de prix catalogue estimé ne reconstitue pas le montant réellement payé.

## 5. Relations, cardinalités et intégrité référentielle

| Dimension (côté 1) | Clé primaire | Clé étrangère dans `FactSales` (côté N) | Obligation côté fait |
|---|---|---|---|
| `DimCustomer` | `CustomerKey` | `CustomerKey` | Obligatoire |
| `DimProduct` | `ProductKey` | `ProductKey` | Obligatoire |
| `DimStore` | `StoreKey` | `StoreKey` | Obligatoire |
| `DimDate` (commande) | `DateKey` | `OrderDateKey` | Obligatoire |
| `DimDate` (livraison) | `DateKey` | `DeliveryDateKey` | Facultative (`NULL`) |

Chaque ligne de fait référence exactement un client, un produit, un canal/magasin et une date de commande. Une dimension peut être référencée par **zéro, une ou plusieurs** lignes de faits. Pour la livraison, une ligne de fait peut n'avoir **aucune** date renseignée. Les deux liens vers `DimDate` sont deux contraintes référentielles distinctes, même si la dimension physique est unique.

Les clés métier déjà uniques dans les dimensions sont conservées comme PK : aucun besoin de clés de substitution supplémentaires n'a été identifié dans ce modèle statique. La seule clé générée est `DimDate.DateKey`.

## 6. Pipeline de préparation cible

1. **Lire les CSV sources sans les modifier** depuis `data/raw/` ; appliquer les paramètres d'encodage identifiés à l'audit, notamment pour `Customers`.
2. **Harmoniser les types et noms de colonnes** ; convertir les dates et nettoyer les prix/coûts catalogue en valeurs numériques.
3. **Préparer les dimensions** `DimCustomer`, `DimProduct`, `DimStore` ; enrichir `DimStore` avec `SalesChannel`.
4. **Générer `DimDate`** sur une période couvrant les dates nécessaires.
5. **Construire `FactSales`** à partir de `Sales` ; joindre les prix et coûts de `Products` sur `ProductKey` ; générer `OrderDateKey` et `DeliveryDateKey` ; calculer les trois mesures USD.
6. **Exécuter les contrôles de transformation**, puis charger les dimensions avant la table de faits dans PostgreSQL afin de respecter les FKs.
7. **Conserver `Exchange_Rates` séparément** pour de futurs besoins de conversion.

Le choix de préparer les données avec Python/Pandas en amont de PostgreSQL facilite la réutilisation des mesures et la lisibilité des requêtes. Il ne garantit pas, à lui seul, de meilleures performances : celles-ci dépendront aussi du volume, des index et des plans d'exécution.

## 7. Contrôles qualité ETL et critères d'acceptation

L'audit initial vérifie les **sources** ; les contrôles ETL vérifient que le **code de transformation** n'a introduit ni perte ni duplication. Il ne s'agit pas de refaire l'investigation complète à chaque exécution, mais d'automatiser des assertions ciblées.

| Contrôle | Attendu |
|---|---|
| Nombre de lignes de `FactSales` | **62 884** |
| Unicité de (`OrderNumber`, `LineItem`) | Aucune duplication |
| Correspondances des FKs obligatoires | Aucune référence orpheline |
| Cardinalité de la jointure `Sales`–`Products` | Une correspondance produit par ligne de vente |
| Nombre de lignes `DimCustomer` | **15 266** |
| Nombre de lignes `DimProduct` | **2 517** (dont 25 sans ventes) |
| Nombre de lignes `DimStore` | **67** (dont Online) |
| `DimDate` | Une date unique par jour, sans interruption sur la plage retenue |
| `DeliveryDateKey` | `NULL` préservé quand la date source est absente |
| Mesures financières | Types numériques valides ; formules et arrondis vérifiés |
| Référentiel FX | Unicité (`Date`, `Currency`) |

Les volumes ci-dessus sont des **attendus pour le dataset actuel**, non des invariants universels pour un pipeline destiné à recevoir de nouveaux fichiers.

## 8. Limites et décisions reportées

- **Montants estimés** : les prix/coûts catalogue ne prouvent pas les montants facturés, remises, taxes, frais de livraison ou changements de prix historiques.
- **Historisation** : pas de SCD type 2 pour les clients, produits ou magasins ; le modèle porte sur un instantané de données.
- **Livraisons** : les dates manquantes ne sont pas imputées ; les délais de livraison ne s'analysent que sur les transactions pertinentes et datées.
- **Conversion de devises** : non intégrée aux mesures de base ; sens du taux et date de conversion à confirmer avant implémentation.
- **Performances** : index, contraintes SQL définitives et éventuels ajustements de types seront vérifiés lors de la création des tables et des requêtes.
- **Power BI** : la configuration active/inactive des deux relations temporelles sera mise en place dans le modèle sémantique, pas dans le diagramme relationnel PostgreSQL.

## 9. Traçabilité des décisions

| Décision | Alternative envisagée | Justification retenue |
|---|---|---|
| Grain = ligne de commande | Grain = commande | Préserver le détail produit et les analyses fines |
| PK composite de `FactSales` | `SalesKey` artificielle | Combinaison source déjà unique et stable |
| Dimensions avec clés sources | Clés de substitution partout | Dataset figé, sans historisation de versions |
| Tous les produits et magasins conservés | Exclure les éléments sans ventes | Permettre l'analyse des absences de ventes |
| `DimDate` complète | Dates issues uniquement de `Sales` | Conserver les jours sans transaction |
| Une `DimDate`, deux rôles | Deux calendriers physiques | Réutiliser les mêmes attributs calendaires |
| `DeliveryDateKey` nullable | Imputer la date de commande | Ne pas inventer une livraison |
| Mesures USD préparées avec Python | Calculer à chaque requête | Centraliser les règles et simplifier les restitutions |
| Ratio de marge calculé à la demande | Stocker un taux par ligne | Éviter les agrégations incorrectes de pourcentages |
| `Exchange_Rates` indépendant | Joindre les taux dans l'étoile initiale | Montants de référence déjà exprimés en USD |

## 10. Livrables et prochaines étapes

- **Livré en conception :** diagramme relationnel en étoile et documentation des choix.
- **À réaliser :** scripts Python de préparation, assertions ETL, schéma SQL PostgreSQL, chargement, vérification des volumes et de l'intégrité, puis analyses SQL et modèle Power BI.

**Références internes au dépôt :** `notebooks/01_data_audit.ipynb`, `data/raw/`, `docs/star_schema.png`.
