# 02 — Analyse des besoins

## 1. Introduction

Cette étape consiste à identifier les acteurs du système et à définir leurs besoins fonctionnels et non fonctionnels.

Les besoins fonctionnels sont décrits sous forme de User Stories accompagnées de critères d'acceptation permettant de vérifier leur réalisation.

L'objectif est de transformer le périmètre défini lors du cadrage en exigences précises, compréhensibles et vérifiables.

## 2. Identification des acteurs

Le système comporte trois acteurs principaux :

| Acteur | Responsabilités |
|---|---|
| Administrateur | Accès à toutes les fonctionnalités, gestion des utilisateurs, des rôles et des permissions. |
| Gérant | Gestion des produits, catégories, fournisseurs, stock, achats, ventes, annulations et consultation des rapports. |
| Caissier | Enregistrement des ventes, encaissement, consultation des produits, des prix et des quantités en stock, consultation et impression des factures. |

### 2.1 Règles d'accès

- Chaque utilisateur doit s'authentifier avant d'accéder à l'application.
- Les fonctionnalités accessibles dépendent du rôle de l'utilisateur.
- Après trois tentatives de connexion échouées, le compte est bloqué jusqu'à l'intervention d'un Administrateur.
- Seul le Gérant ou l'Administrateur peut annuler une vente validée.
- Le Caissier peut consulter le stock, mais ne peut pas le modifier.
- Les opérations de gestion doivent être réservées aux utilisateurs autorisés.

## 3. Besoins fonctionnels

### Module 1 — Authentification et gestion des utilisateurs

#### US01 — Authentification

En tant qu'utilisateur, je veux me connecter à l'application afin d'accéder aux fonctionnalités autorisées selon mon rôle.

**Critères d'acceptation :**
- Saisie du nom d'utilisateur et du mot de passe.
- Possibilité d'afficher ou masquer le mot de passe.
- Accès autorisé si les identifiants sont corrects.
- Affichage d'un message d'erreur en cas d'identifiants incorrects.
- Blocage du compte après trois tentatives échouées, jusqu'à l'intervention d'un Administrateur.
- Après une authentification réussie, l'utilisateur accède uniquement aux fonctionnalités autorisées par son rôle.

#### US02 — Création d'un utilisateur

En tant qu'Administrateur, je veux créer un compte utilisateur afin de permettre à un nouvel employé d'accéder à l'application.

**Critères d'acceptation :**
- Saisie du nom, prénom, nom d'utilisateur et mot de passe.
- Vérification de l'unicité du nom d'utilisateur.
- Attribution d'un rôle : Administrateur, Gérant ou Caissier.
- Validation des informations avant l'enregistrement.
- Refus de création si des informations obligatoires sont manquantes ou invalides.
- Seul l'Administrateur est autorisé à créer un compte utilisateur.
- Après sa création, le nouvel utilisateur peut se connecter avec ses identifiants.

#### US03 — Gestion des rôles et permissions

En tant qu'Administrateur, je veux gérer les rôles et les permissions afin de contrôler l'accès aux fonctionnalités.

**Critères d'acceptation :**
- Consultation des rôles et permissions associés.
- Modification du rôle d'un utilisateur.
- Application des permissions correspondant au nouveau rôle.
- Refus d'accès aux fonctionnalités non autorisées.
- Seul l'Administrateur peut consulter les permissions des rôles et modifier le rôle d'un utilisateur.

### Module 2 — Produits et catégories

#### US04 — Ajouter un produit

En tant qu'Administrateur ou Gérant, je veux ajouter un produit afin de l'intégrer au catalogue.

**Critères d'acceptation :**
- Saisie du nom, de la référence, de la catégorie, du prix d'achat HT et de la quantité initiale.
- Calcul automatique du prix de vente TTC standard à partir du prix d'achat HT.
- Vérification de l'unicité de la référence.
- Vérification de l'existence et de l'état actif de la catégorie sélectionnée.
- Le prix d'achat HT doit être strictement positif.
- La quantité initiale doit être supérieure ou égale à zéro.
- Validation des données avant enregistrement.
- Le produit est actif après sa création.
- Si la quantité initiale est supérieure à zéro, enregistrement d'un mouvement initial d'entrée en stock.

#### US05 — Modifier un produit

En tant qu'Administrateur ou Gérant, je veux modifier les informations d'un produit afin de maintenir le catalogue à jour.

**Critères d'acceptation :**
- Seul l'Administrateur ou le Gérant peut modifier un produit.
- Le nom, la catégorie et le prix d'achat HT peuvent être modifiés.
- La référence du produit ne peut pas être modifiée après sa création.
- Après modification du prix d'achat HT, le système recalcule automatiquement le prix de vente TTC standard.
- Le prix de vente HT standard doit intégrer une majoration de 20 % sur le prix d'achat HT, puis la TVA est ajoutée.
- Le Gérant peut accorder une réduction maximale de 5 % sur le prix de vente TTC standard.
- Le système refuse toute réduction supérieure à 5 %.
- Toute modification doit être enregistrée sans supprimer l'historique du produit.

#### US06 — Désactivation d'un produit

En tant qu'Administrateur ou Gérant, je veux désactiver un produit afin d'empêcher sa commercialisation sans supprimer son historique.

**Critères d'acceptation :**
- Seul l'Administrateur ou le Gérant peut désactiver ou réactiver un produit.
- Un produit désactivé ne peut plus être vendu.
- Conservation de sa fiche et de son historique.
- Enregistrement de l'utilisateur, de la date et du motif de désactivation.
- Un produit désactivé peut être réactivé par un utilisateur autorisé.
- Un produit en rupture de stock reste actif et peut être réapprovisionné.

#### US07 — Consultation des produits

En tant qu'Administrateur, Gérant ou Caissier, je veux consulter la liste des produits afin de connaître les informations du catalogue et les disponibilités.

**Critères d'acceptation :**
- Recherche par nom ou référence.
- Filtrage par catégorie.
- Affichage des prix, quantités et statuts de stock.
- Distinction entre produits actifs et désactivés.
- Le Caissier peut consulter les informations des produits, mais ne peut pas les modifier ni modifier le stock.

#### US08 — Gestion des catégories

En tant qu'Administrateur ou Gérant, je veux gérer les catégories afin d'organiser le catalogue.

**Critères d'acceptation :**
- Seul l'Administrateur ou le Gérant peut créer, modifier, désactiver ou réactiver une catégorie.
- Création et validation des catégories.
- Le nom d'une catégorie doit être unique.
- Modification des informations.
- Refus de suppression physique si des produits sont associés.
- Désactivation logique des catégories inutilisées, avec possibilité de réactivation.
- Une catégorie désactivée n'est plus proposée lors de la création d'un produit.

### Module 3 — Gestion des fournisseurs

#### US09 — Gestion des fournisseurs

En tant que Gérant, je veux gérer les fournisseurs afin de suivre les partenaires commerciaux et conserver l'historique de nos transactions.

**Critères d'acceptation :**
- Création d'un fournisseur avec nom de société, coordonnées et catégories de produits fournies.
- Validation des informations avant enregistrement.
- Modification des informations du fournisseur.
- Consultation et recherche des fournisseurs.
- Consultation de l'historique des achats.
- Désactivation logique au lieu de suppression physique.
- Refus de désactivation tant que des commandes d'achat sont dans l'un des statuts suivants : En préparation, Commandée ou Partiellement reçue.
- Un fournisseur désactivé peut être réactivé par un utilisateur autorisé.

### Module 4 — Gestion du stock

#### US10 — Gestion du stock

En tant que Gérant, je veux gérer et consulter le stock afin de contrôler les quantités disponibles.

**Critères d'acceptation :**
- Seul l'Administrateur ou le Gérant peut effectuer des mouvements manuels de stock.
- Enregistrement des entrées et sorties manuelles de stock.
- Ajustement par saisie d'une quantité à ajouter ou à retirer, le système calcule la nouvelle quantité.
- Consultation des quantités disponibles.
- Alerte lorsque le stock est inférieur à 10 unités.
- Historique de chaque mouvement avec produit, type, quantité, date, utilisateur responsable et motif.
- Refus de toute sortie entraînant un stock négatif.
- Le Caissier peut consulter les quantités disponibles, mais ne peut pas effectuer de mouvements de stock.

### Module 5 — Gestion des achats

#### US11 — Gestion des achats

En tant que Gérant, je veux créer et suivre les commandes d'achat afin d'approvisionner le magasin.

**Critères d'acceptation :**
- Création d'une commande avec fournisseur, produits, quantités, date de commande et date de réception prévue.
- Vérification du fournisseur et des produits.
- Modification de la commande avant le début de la réception.
- Confirmation des quantités réellement reçues.
- Création préalable de la fiche produit si le produit reçu est nouveau.
- Mise à jour automatique du stock après réception des quantités réellement reçues.
- Enregistrement des mouvements de stock.
- Gestion des statuts : En préparation, Commandée, Partiellement reçue, Réceptionnée et Annulée.
- Possibilité de réception partielle.
- Une commande ne peut pas être annulée après le début de sa réception.

### Module 6 — Gestion des ventes

#### US12 — Gestion des ventes

En tant que Caissier, je veux enregistrer les ventes afin de commercialiser les produits et conserver un historique des transactions.

**Critères d'acceptation :**
- Recherche et ajout de produits au panier.
- Modification des quantités et retrait de produits du panier.
- Association de la vente à un client enregistré.
- Calcul automatique des montants et du total TTC.
- Vérification du stock disponible.
- Refus de vente de produits désactivés ou en rupture.
- Validation de la vente après confirmation du paiement.
- Déduction automatique des quantités vendues du stock.
- Conservation de l'historique des ventes.
- Une vente validée ne peut pas être supprimée physiquement ni modifiée directement.
- Seul le Gérant ou l'Administrateur peut annuler logiquement une vente validée.
- L'annulation doit conserver une trace et enregistrer les opérations inverses nécessaires sur le stock.
- Vérification définitive du stock au moment de la validation, dans une transaction SQL.

### Module 7 — Gestion des paiements

#### US13 — Gestion des paiements

En tant que Caissier, je veux enregistrer le paiement d'une vente afin de finaliser la transaction.

**Critères d'acceptation :**
- Sélection d'un seul moyen de paiement : espèces ou carte bancaire.
- Calcul automatique de la monnaie à rendre pour les paiements en espèces.
- Vérification que le montant reçu en espèces est supérieur ou égal au total à payer.
- Pour un paiement par carte, enregistrement uniquement après confirmation de la validation par le terminal.
- Enregistrement du moyen de paiement, du montant, de la date et de l'utilisateur responsable.
- Un seul moyen de paiement par vente.
- Le paiement ne peut pas être considéré comme confirmé si le résultat de l'opération est un refus ou un échec.

### Module 8 — Gestion des factures et des clients

#### US14 — Gestion des factures et des clients

En tant que Caissier, je veux générer une facture associée à chaque vente afin de fournir un justificatif au client et conserver une trace de la transaction.

**Critères d'acceptation :**
- Génération automatique d'un numéro de facture unique.
- Affichage de la date, des produits, quantités, prix unitaires, montants HT, TVA et total TTC.
- Association de la facture à une vente précise.
- Enregistrement des informations du client : nom, prénom, téléphone et adresse facultative.
- Numéro de téléphone obligatoire et unique.
- Consultation et impression des factures.
- Conservation des factures après annulation d'une vente, avec indication de leur statut.
- Conservation de l'historique des ventes associé au client.
- Les informations historiques de la facture doivent rester inchangées même si les informations du produit ou du client sont modifiées ultérieurement.

### Module 9 — Tableau de bord et rapports

#### US15 — Tableau de bord

En tant que Gérant, je veux consulter un tableau de bord afin de suivre l'activité commerciale et l'état du stock.

**Critères d'acceptation :**
- Affichage du chiffre d'affaires.
- Affichage du nombre de ventes effectuées par jour.
- Affichage des produits les plus vendus.
- Affichage des produits en rupture de stock.
- Affichage des alertes de stock inférieur à 10 unités.
- Actualisation des indicateurs à partir des données enregistrées.
- Consultation des indicateurs sur une période donnée.

## 4. Règles métier générales

- Aucune vente validée ne peut être supprimée physiquement.
- Toute annulation de vente doit conserver une trace et corriger les effets sur le stock.
- Les produits, catégories et fournisseurs sont conservés par désactivation logique lorsque leur suppression physique n'est pas autorisée.
- Les mouvements de stock doivent être traçables.
- Une commande d'achat ne doit augmenter le stock qu'après confirmation de réception.
- Une vente doit être enregistrée et son stock mis à jour dans une même transaction SQL.
- Une vente ne peut être considérée comme payée que si le paiement est confirmé.
- Les opérations sensibles doivent être réservées aux utilisateurs autorisés.
- Le stock ne peut jamais devenir négatif.
- Le prix de vente standard est calculé à partir du prix d'achat HT, selon la majoration définie, puis la TVA est appliquée.
- Une réduction accordée sur le prix de vente standard ne peut pas dépasser 5 %.

## 5. Exigences non fonctionnelles

Les exigences non fonctionnelles définissent les qualités attendues du système et les contraintes à respecter pendant son développement.

### 5.1 Sécurité

- Authentification obligatoire.
- Mots de passe stockés sous forme de hash sécurisé.
- Contrôle des accès selon les rôles.
- Requêtes SQL paramétrées.
- Protection contre les accès non autorisés.

### 5.2 Intégrité des données

- Utilisation de clés primaires et étrangères.
- Respect des contraintes d'unicité.
- Interdiction des quantités de stock négatives.
- Utilisation des transactions SQL pour les opérations critiques.
- Conservation de l'historique des opérations.
- Cohérence entre les ventes, les paiements, les factures et les mouvements de stock.

### 5.3 Performance

- Affichage rapide des listes de produits.
- Recherche efficace par nom et référence.
- Calcul et validation des ventes sans retard perceptible.
- Actualisation correcte des indicateurs du tableau de bord.

### 5.4 Maintenabilité

- Architecture en trois couches : UI, BLL et DAL.
- Séparation de la logique métier et de l'accès aux données.
- Code organisé et réutilisable.
- Gestion centralisée des erreurs.
- Respect des principes de qualité et de lisibilité du code.

## 6. Priorisation des besoins

Les User Stories sont classées selon trois niveaux :

- **Essentielle :** indispensable au fonctionnement de la première version.
- **Souhaitable :** améliore l'utilisation du système, mais n'empêche pas son fonctionnement.
- **Optionnelle :** fonctionnalité complémentaire pouvant être ajoutée ultérieurement.

### 6.1 Priorisation initiale des User Stories

| User Story | Priorité |
|---|---|
| US01 — Authentification | Essentielle |
| US02 — Création d'un utilisateur | Essentielle |
| US03 — Gestion des rôles et permissions | Essentielle |
| US04 — Ajouter un produit | Essentielle |
| US05 — Modifier un produit | Essentielle |
| US06 — Désactivation d'un produit | Essentielle |
| US07 — Consultation des produits | Essentielle |
| US08 — Gestion des catégories | Essentielle |
| US09 — Gestion des fournisseurs | Essentielle |
| US10 — Gestion du stock | Essentielle |
| US11 — Gestion des achats | Essentielle |
| US12 — Gestion des ventes | Essentielle |
| US13 — Gestion des paiements | Essentielle |
| US14 — Gestion des factures et des clients | Essentielle |
| US15 — Tableau de bord | Souhaitable |

Cette priorisation constitue une première version du backlog. Elle pourra être affinée à mesure que les besoins seront détaillés.

## 7. Conclusion

Cette analyse définit les besoins fonctionnels et non fonctionnels du système POS & Inventory Management System.

Elle constitue la base des prochaines étapes de conception, notamment l'élaboration du dictionnaire de données, du modèle conceptuel de données et des modèles UML nécessaires à l'implémentation.
