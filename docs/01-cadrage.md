# 01 — Cadrage du projet

## 1. Présentation du projet

**Nom du projet :** POS & Inventory Management System

**Version :** V1 — Desktop

**Type :** Application de gestion commerciale et de stock.

**Technologies :**
- C#
- Windows Forms
- ADO.NET
- SQL Server
- T-SQL

**Architecture :** Architecture en trois couches (UI, BLL, DAL).

**Méthodologie de conception :** MERISE et UML.

**Langue de l'interface :** Français.

**Devise :** Dirham marocain (DH).

## 2. Vision du projet

Le projet consiste à développer une application Desktop destinée à faciliter la gestion des opérations commerciales d'un magasin.

L'application permettra de centraliser la gestion des produits, des catégories, des fournisseurs, des achats, des ventes, des paiements et du stock au sein d'un système unique.

Elle aura pour objectif d'améliorer le suivi des activités commerciales, de garantir la cohérence des données et de conserver un historique fiable des opérations réalisées.

## 3. Problématique

La gestion manuelle ou dispersée des ventes et du stock peut entraîner plusieurs difficultés :

- Manque de visibilité sur les quantités réellement disponibles.
- Difficulté à suivre les entrées et sorties de stock.
- Risque d'erreurs lors de l'enregistrement des ventes.
- Difficulté à suivre les commandes et les fournisseurs.
- Absence d'un historique centralisé des transactions.
- Difficulté à analyser les performances commerciales du magasin.

Le système proposé vise à répondre à ces problématiques en automatisant et en centralisant les principales opérations de gestion.

## 4. Objectifs du projet

Les principaux objectifs sont :

- Centraliser les informations relatives aux produits et aux fournisseurs.
- Faciliter l'enregistrement et le suivi des ventes.
- Automatiser la mise à jour du stock.
- Gérer les commandes d'achat et leur réception.
- Assurer la traçabilité des mouvements de stock.
- Gérer les paiements et générer les factures.
- Fournir des indicateurs permettant de suivre l'activité du magasin.
- Garantir la sécurité et l'intégrité des données.

## 5. Périmètre fonctionnel de la V1

La première version du système comprendra les modules suivants :

| Module | Description |
|---|---|
| Authentification et utilisateurs | Connexion, gestion des comptes, rôles et permissions. |
| Produits et catégories | Création, modification, consultation et désactivation. |
| Fournisseurs | Gestion des fournisseurs et suivi des transactions. |
| Gestion du stock | Suivi des quantités, mouvements et alertes. |
| Achats | Création des commandes, suivi de leurs états et gestion des réceptions complètes ou partielles. |
| Ventes | Gestion du panier, validation, historique et annulation logique des ventes validées par les utilisateurs autorisés. |
| Paiements | Gestion des paiements en espèces et par carte bancaire. |
| Factures et clients | Gestion des clients et génération des factures. |
| Retours sous garantie | Échange du même produit, stock défectueux et suivi des demandes en attente. |
| Tableau de bord et rapports | Suivi du chiffre d'affaires, des ventes et du stock. |

## 6. Fonctionnalités exclues de la V1

Afin de maîtriser la complexité du projet, les fonctionnalités suivantes ne seront pas intégrées dans cette première version :

- Gestion de plusieurs magasins.
- Gestion de plusieurs caisses.
- Paiements en ligne.
- Paiements mixtes.
- Programme de fidélité.
- Gestion des ventes à crédit.
- Gestion des dettes fournisseurs.
- Lecture automatique des codes-barres par scanner.
- Application Web ou mobile.
- API REST.
- Hébergement Cloud.

Ces fonctionnalités pourront être étudiées dans de futures versions.

## 7. Contraintes techniques

Le développement de la V1 reposera exclusivement sur les technologies suivantes :

- C# pour la logique applicative.
- Windows Forms pour l'interface utilisateur.
- ADO.NET pour l'accès aux données.
- SQL Server pour la gestion de la base de données.
- T-SQL pour les requêtes et les procédures stockées.

L'application adoptera une architecture en trois couches :

1. **UI (User Interface) :** gestion de l'interface utilisateur.
2. **BLL (Business Logic Layer) :** gestion des règles métier et des validations.
3. **DAL (Data Access Layer) :** communication avec la base de données.

Les technologies Entity Framework, ASP.NET Core et les frameworks Frontend Web sont exclues de cette version.

## 8. Hypothèses et décisions initiales

Les décisions suivantes définissent les conditions initiales du projet :

| Élément | Décision |
|---|---|
| Nombre de magasins | Un seul magasin |
| Nombre de caisses | Une seule caisse |
| Devise | Dirham marocain (DH) |
| Langue | Français |
| Prix d'achat | Saisi en HT |
| Prix de vente HT standard | Prix d'achat HT majoré de 20 % |
| Prix de vente TTC standard | Prix de vente HT + TVA |
| TVA initiale | 20 %, hypothèse à confirmer |
| Remise maximale | 5 % sur le prix de vente TTC standard, autorisée par le Gérant |
| Annulation des ventes | Annulation logique uniquement, autorisée au Gérant et à l'Administrateur, avec conservation de l'historique et enregistrement des opérations inverses nécessaires. |
| Suppression des produits | Désactivation logique uniquement, jamais de suppression physique |
| Suppression des catégories | Désactivation logique |
| Suppression des fournisseurs | Désactivation logique |
| Réception des achats | Réception complète ou partielle autorisée ; seules les quantités effectivement reçues augmentent le stock. |
| Alerte de stock | Stock disponible strictement inférieur à 10 unités |
| Fiche client | Obligatoire si un produit est sous garantie ou si le total TTC après remise atteint 1 000 DH |
| Retours sous garantie | Échange du même produit uniquement, sans remboursement |

### Utilisateurs de l'application

| Rôle | Utilisation principale |
|---|---|
| Administrateur | Toutes les fonctionnalités, dont les comptes et les rôles. |
| Gérant | Produits, fournisseurs, stock, achats, ventes, retours, annulations et rapports. |
| Caissier | Ventes, encaissement, consultation du stock et des factures. |

### Planning

La V1 est planifiée sur 45 jours, à raison de 2 à 3 heures de travail concentré par jour.

## 9. Évolutivité du projet

La V1 sera développée comme une application Desktop avec Windows Forms, ADO.NET et SQL Server.

Une évolution vers une application Web pourra être envisagée dans une future version après l'apprentissage d'ASP.NET Core, des API REST et d'Entity Framework Core.

Cette évolution permettra de réutiliser les règles métier et les connaissances acquises lors du développement de la première version, tout en adaptant l'architecture aux besoins d'une application Web.

## 10. Conclusion

Ce cadrage définit les objectifs, le périmètre fonctionnel, les contraintes techniques et les principales décisions du projet POS & Inventory Management System.

Il constitue la base de l'analyse des besoins et de la phase de conception qui suivront.