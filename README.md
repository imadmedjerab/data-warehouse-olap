# 🏨 Système d'Aide à la Décision — Data Warehouse & OLAP (Réservations Hôtelières)

Conception et mise en œuvre d'un entrepôt de données (Data Warehouse) pour l'analyse des réservations d'hôtels, avec pipeline ETL complet et cube OLAP pour l'aide à la décision.

## 📋 Contexte du projet

Ce projet a été réalisé dans le cadre du module Data Warehouse et OLAP (Master 1 ASD, Université d'Alger 1). L'objectif est de construire un système d'aide à la décision à partir d'une base de données de réservations hôtelières, en couvrant tout le pipeline : de la donnée brute jusqu'aux tableaux de bord d'analyse.

Les données couvrent la gestion des réservations, des clients, des chambres et des parkings, avec pour but d'analyser les tendances, d'optimiser l'occupation des chambres et d'améliorer les services offerts.

## 📊 Données initiales

Les données brutes proviennent de plusieurs fichiers hétérogènes :
- `out.hotel.csv` — Données principales des réservations
- `out.hotel.chambre21.xlsx` — Informations sur les chambres
- `out.hotel.date.xlsx` — Informations sur les dates
- `out.hotel_parking.csv` — Données sur les parkings
- `out.hotel.fait.reservation1.csv` — Détails des réservations finalisées
- `out.Hotel_client2` — Détails sur les clients

## 🧩 Modélisation multidimensionnelle

### Table des faits : `reservation`
Mesures clés :
- Montant des réservations (`montant`)
- Nombre de nuits (`nbr_nuits`)
- Réservations annulées (`est_annule`, distinct count)

### Dimensions
| Dimension | Attributs descriptifs |
|-----------|------------------------|
| **Clients**  | Nom, prénom, catégorie, entreprise, pays |
| **Chambres** | Type de chambre, nom de l'hôtel |
| **Parkings** | Nombre de places |
| **Dates**    | Jour, mois, année |

Le schéma retenu est un **schéma en étoile**, reliant directement la table de faits `reservation` aux quatre dimensions ci-dessus.

## 🔄 Pipeline ETL

Réalisé avec **Pentaho Data Integration**.

1. **Extraction** : import des fichiers CSV/Excel bruts, avec validation pour détecter doublons et valeurs manquantes.
2. **Transformation** :
   - Nettoyage : harmonisation des formats de date, suppression des réservations annulées pour certaines analyses
   - Enrichissement : calcul de la durée des séjours (`nbr_nuits = date_départ - date_arrivée`), catégorisation des montants en tranches (bas / moyen / élevé)
3. **Chargement** : insertion des données transformées dans les tables dimensionnelles et la table de faits de l'entrepôt (**MySQL**).

## 🧊 Cube OLAP

Construit avec **Pentaho Schema Workbench**, à partir du schéma `Schema1.xml` définissant les dimensions et le cube.

Agrégations configurées pour optimiser les performances :
- Somme des montants par client, chambre et période
- Nombre total de nuits par mois

## 📈 Analyse et visualisation

Les résultats sont exploités pour répondre à des problématiques métier (occupation des chambres, revenus par période, profil client) à travers des tableaux de bord et graphiques.


## 🛠️ Technologies utilisées

- **ETL** : Pentaho Data Integration
- **Cube OLAP** : Pentaho Schema Workbench
- **Base de données** : MySQL
- **Modélisation** : Schéma en étoile (dimensionnel)
- **Visualisation** : Power BI / Pentaho Report Designer

## 👤 Auteur

**Imad Meddjerab** — Junior Data Scientist
[LinkedIn](https://linkedin.com/in/imadmedjerab-8400a0341) | imadmedjerab94@gmail.com
