# P3 – Requêtez une base de données avec SQL

**Création et interrogation d'une base de données d'assurance habitation | Parcours Data Analyst – OpenClassrooms | Octobre 2026**

*Cas professionnel fictif et exercice guidé réalisés dans le cadre de la formation.*

## Sommaire

1. [Contexte et besoins métiers](#1-contexte-et-besoins-métiers)
2. [Données et périmètre](#2-données-et-périmètre)
3. [Démarche et méthodologie](#3-démarche-et-méthodologie)
4. [Outils et technologies](#4-outils-et-technologies)
5. [Résultats de l'analyse](#5-résultats-de-lanalyse)
6. [Impact métier et recommandations](#6-impact-métier-et-recommandations)
7. [Limites et prochaines pistes](#7-limites-et-prochaines-pistes)
8. [Compétences mobilisées](#8-compétences-mobilisées)
9. [Livrables et preuves associées](#9-livrables-et-preuves-associées)

---

## 1. Contexte et besoins métiers

Dans le scénario de cet exercice, une entreprise du secteur de l'assurance souhaite mieux accompagner ses clients en étudiant les caractéristiques des contrats d'assurance habitation et leur répartition géographique.

L'objectif est de centraliser les données de contrats et le référentiel des communes dans une base relationnelle, puis de répondre à douze questions métiers à l'aide de requêtes SQL. Les indicateurs portent notamment sur les cotisations, les types de contrats, les surfaces des logements et la distribution géographique du portefeuille.

## 2. Données et périmètre

| Fichier CSV fourni | Contenu | Volumétrie initiale |
|---|---|---:|
| Contrat | Caractéristiques du logement, adresse, type de contrat, formule, valeur déclarée des biens et cotisation mensuelle | 30 335 lignes |
| Region | Référentiel géographique : communes, départements et régions | 38 916 lignes |

La clé de rapprochement est le code département-commune (`Code_dep_code_commune`). Chaque contrat est rattaché à une commune ; une commune peut regrouper plusieurs contrats.

La période de collecte des contrats n'étant pas précisée dans les livrables, les résultats décrivent uniquement le jeu de données étudié.

## 3. Démarche et méthodologie

1. Explorer la structure des deux fichiers CSV et construire un dictionnaire de données précisant les types, les tailles et les contraintes de chaque champ.
2. Concevoir le schéma relationnel EER dans MySQL Workbench : deux tables, clés primaires et relation 1:N matérialisée par une clé étrangère.
3. Générer le script DDL par Forward Engineering et créer les tables dans MySQL en respectant l'ordre de création et les contraintes d'intégrité.
4. Alimenter la base à l'aide de `LOAD DATA INFILE`, en UTF-8, en chargeant la table Region avant la table Contrat.
5. Contrôler la volumétrie chargée et analyser les lignes rejetées par les contraintes d'intégrité référentielle.
6. Rédiger les douze requêtes SQL, vérifier leurs résultats et présenter la méthodologie suivie.

## 4. Outils et technologies

| Outil / méthode | Utilisation |
|---|---|
| MySQL | Création, chargement et interrogation de la base relationnelle |
| MySQL Workbench | Dictionnaire mis en œuvre dans le diagramme EER, génération du DDL, exécution et contrôle des requêtes |
| SQL – DDL | CREATE TABLE, clés primaires et étrangères, contraintes NOT NULL |
| SQL – requêtes | SELECT, WHERE, DISTINCT, JOIN, GROUP BY, HAVING, COUNT, AVG, ROUND, ORDER BY, LIMIT |
| InnoDB | Gestion des contraintes d'intégrité référentielle |
| CSV / UTF-8 | Intégration des fichiers sources |

## 5. Résultats de l'analyse

### Création et contrôle du chargement

![Schéma relationnel EER des tables Contrat et Region](Visuels/vignette.png)

*Extrait du support de présentation : conception du schéma relationnel.*

| Table | Lignes attendues | Lignes chargées | Taux de chargement |
|---|---:|---:|---:|
| Region | 38 916 | 38 916 | 100 % |
| Contrat | 30 335 | 30 326 | 99,97 % |

Le contrôle a identifié **9 contrats non intégrés**, rattachés au département 974 (La Réunion). Selon la documentation du projet, un écart de format des codes géographiques (cinq caractères au lieu de six) a entraîné leur rejet par la clé étrangère. Ce constat illustre l'importance des contraintes d'intégrité et de la normalisation des clés.

### Indicateurs obtenus par les requêtes SQL

| Indicateur | Résultat dans le jeu de données chargé |
|---|---:|
| Contrats de résidence principale | 25 612 |
| Cotisation mensuelle moyenne | 19,33 € |
| Contrats de formule Integral en Pays de la Loire | 589 |
| Surface moyenne des logements associés aux contrats à Paris | 51,77 m² |

Les douze requêtes documentées permettent également de classer les départements selon la cotisation moyenne, d'identifier les communes comptant au moins 150 contrats et de comparer les volumes de contrats par région.

Ces résultats sont ceux présentés dans les livrables du projet ; ils ne constituent pas une estimation du marché national de l'assurance.

## 6. Impact métier et recommandations

La structuration relationnelle permet de rapprocher les informations contractuelles et géographiques, de produire des indicateurs de suivi et de faciliter la comparaison des caractéristiques du portefeuille.

Les analyses peuvent aider les équipes métiers à identifier les concentrations de contrats, à comparer les niveaux de cotisation et à orienter des analyses commerciales complémentaires.

**Recommandations :**

- Harmoniser les codes géographiques avant le chargement pour éviter les rejets.
- Documenter les anomalies et compléter les contrôles de rapprochement avant toute exploitation métier.
- Utiliser des requêtes agrégées pour restituer les résultats sans exposer inutilement les données individuelles.

## 7. Limites et prochaines pistes

- Les neuf contrats rejetés ne sont pas inclus dans les résultats. Leur correction et leur réintégration nécessiteraient une nouvelle validation.
- La représentativité du jeu de données et sa période de collecte ne sont pas établies ; aucune extrapolation à l'ensemble du marché n'est possible.
- Le regroupement des communes par leur seul nom peut réunir des communes homonymes. Une prochaine étape serait d'utiliser leur identifiant géographique unique pour les agrégations.
- Les fichiers CSV sources et le script SQL autonome ne figurent pas dans ce dépôt. Les instructions et les résultats SQL sont disponibles dans les documents techniques ; leur réexécution nécessite les sources autorisées.

## 8. Compétences mobilisées

- Explorer la structure et les types de données de fichiers sources.
- Construire un dictionnaire de données et définir les contraintes de gestion.
- Concevoir un schéma relationnel, définir les clés primaires et étrangères et créer physiquement les tables.
- Charger les données dans un SGBD et contrôler l'intégrité référentielle.
- Formuler des requêtes SQL avec filtres, agrégations, tris et jointures pour répondre à des questions métiers.
- Documenter les choix techniques et restituer les résultats de manière structurée.

## 9. Livrables et preuves associées

| Livrable | Description | Accès |
|---|---|---|
| Document technique | Dictionnaire de données, schéma relationnel, code SQL de création des tables et captures de la base | [Consulter le document](Livrables/Hamidouche_Imane_1_document_technique_102026.pdf) |
| Liste des requêtes SQL | Douze questions métiers, code SQL et résultats associés | [Consulter les requêtes](Livrables/Hamidouche_Imane_2_liste_requetes_102026.pdf) |
| Présentation de la méthodologie | Démarche, contrôles de chargement et synthèse des résultats | [Consulter la présentation PDF](Livrables/Hamidouche_Imane_3_methodologie_102026.pdf) |
| Grille d'autoévaluation | Vérification des attendus pédagogiques du projet | [Consulter la grille](Livrables/Hamidouche_Imane_4_grille_autoevaluation_102026.pdf) |

Pour la diffusion publique, les lignes de données individuelles et les adresses visibles dans deux captures ont été masquées dans les copies PDF du document technique et de la présentation. Le code SQL, les schémas et les résultats agrégés ont été conservés.

---

[Retour au portfolio professionnel](https://github.com/imane-hmd)
