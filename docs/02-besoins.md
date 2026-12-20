# 02 — Analyse des besoins

## 1. Introduction

Cette étape consiste à identifier les acteurs du système et à définir leurs besoins fonctionnels et non fonctionnels.

Les besoins fonctionnels sont décrits sous forme de User Stories accompagnées de critères d'acceptation permettant de vérifier leur réalisation.

## 2. Identification des acteurs

Le système comporte trois acteurs principaux :

| Acteur | Responsabilités |
|---|---|
| Administrateur | Accès à toutes les fonctionnalités, gestion des utilisateurs, des rôles et des permissions. |
| Gérant | Gestion des produits, catégories, fournisseurs, stock, achats, ventes, annulations et rapports. |
| Caissier | Enregistrement des ventes, encaissement, impression des factures et consultation des produits et du stock. |

### 2.1 Règles d'accès

- Chaque utilisateur doit s'authentifier avant d'accéder à l'application.
- Les fonctionnalités accessibles dépendent du rôle de l'utilisateur.
- Après trois tentatives de connexion échouées, le compte est bloqué jusqu'à l'intervention d'un Administrateur.
- Seul le Gérant ou l'Administrateur peut annuler une vente validée.
- Le Caissier peut consulter le stock, mais ne peut pas le modifier.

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

#### US02 — Création d'un utilisateur

En tant qu'Administrateur, je veux créer un compte utilisateur afin de permettre à un nouvel employé d'accéder à l'application.

**Critères d'acceptation :**
- Saisie du nom, prénom, nom d'utilisateur et mot de passe.
- Vérification de l'unicité du nom d'utilisateur.
- Attribution d'un rôle : Administrateur, Gérant ou Caissier.
- Validation des informations avant l'enregistrement.
- Refus de création si des informations obligatoires sont manquantes ou invalides.

#### US03 — Gestion des rôles et permissions

En tant qu'Administrateur, je veux gérer les rôles et les permissions afin de contrôler l'accès aux fonctionnalités.

**Critères d'acceptation :**
- Consultation des rôles et permissions associés.
- Modification du rôle d'un utilisateur.
- Application des permissions correspondant au nouveau rôle.
- Refus d'accès aux fonctionnalités non autorisées.

### Module 2 — Produits et catégories

#### US04 — Ajouter un produit

En tant que Gérant, je veux ajouter un produit afin de l'intégrer au catalogue.

**Critères d'acceptation :**
- Saisie du nom, de la référence, de la catégorie, du prix d'achat, du prix de vente TTC et de la quantité initiale.
- Vérification de l'unicité de la référence.
- Vérification de l'existence de la catégorie.
- Validation des données avant enregistrement.
- Enregistrement d'un mouvement initial de stock.

#### US05 — Modifier un produit

En tant que Gérant, je veux modifier les informations d'un produit afin de maintenir le catalogue à jour.

**Critères d'acceptation :**
- Modification des informations autorisées.
- Référence non modifiable après création.
- Recalcul automatique du prix de vente TTC lorsque le prix d'achat change, selon la marge minimale définie de 5 % et la TVA retenue de 20 %.
- Validation avant enregistrement.

#### US06 — Désactivation d'un produit

En tant que Gérant, je veux désactiver un produit afin d'empêcher sa commercialisation sans supprimer son historique.

**Critères d'acceptation :**
- Un produit désactivé ne peut plus être vendu.
- Conservation de sa fiche et de son historique.
- Enregistrement de l'utilisateur, de la date et du motif de désactivation.
- Un produit en rupture de stock reste actif et peut être réapprovisionné.

#### US07 — Consultation des produits

En tant que Gérant, je veux consulter la liste des produits afin de suivre le catalogue.

**Critères d'acceptation :**
- Recherche par nom ou référence.
- Filtrage par catégorie.
- Affichage des prix, quantités et statuts de stock.
- Distinction entre produits actifs et désactivés.

#### US08 — Gestion des catégories

En tant que Gérant, je veux gérer les catégories afin d'organiser le catalogue.

**Critères d'acceptation :**
- Création et validation des catégories.
- Nom unique.
- Modification des informations.
- Refus de suppression si des produits sont associés.
- Désactivation logique des catégories inutilisées, avec possibilité de réactivation.
- Une catégorie désactivée n'est plus proposée lors de la création d'un produit.

### Module 3 — Gestion des fournisseurs

#### US09 — Gestion des fournisseurs

En tant que Gérant, je veux gérer les fournisseurs afin de suivre les partenaires commerciaux et conserver l'historique de nos transactions.

**Critères d'acceptation :**
- Création d'un fournisseur avec nom de société, coordonnées et catégories de produits fournies.
- Validation des informations.
- Modification des informations.
- Consultation et recherche des fournisseurs.
- Consultation de l'historique des achats.
- Désactivation logique au lieu de suppression physique.
- Refus de désactivation tant que des commandes d'achat ne sont pas finalisées.

### Module 4 — Gestion du stock

#### US10 — Gestion du stock

En tant que Gérant, je veux gérer et consulter le stock afin de contrôler les quantités disponibles.

**Critères d'acceptation :**
- Entrées et sorties manuelles de stock.
- Ajustement par saisie d'une quantité à ajouter ou à retirer.
- Consultation des quantités disponibles.
- Alerte lorsque le stock est inférieur à 10 unités.
- Historique de chaque mouvement avec produit, type, quantité, date, utilisateur responsable et motif.
- Refus de toute sortie entraînant un stock négatif.

### Module 5 — Gestion des achats

#### US11 — Gestion des achats

En tant que Gérant, je veux créer et suivre les commandes d'achat afin d'approvisionner le magasin.

**Critères d'acceptation :**
- Création d'une commande avec fournisseur, produits, quantités, date de commande et date de réception prévue.
- Vérification du fournisseur et des produits.
- Modification de la commande avant réception.
- Confirmation des quantités réellement reçues.
- Création préalable de la fiche produit si le produit reçu est nouveau.
- Mise à jour automatique du stock après réception.
- Enregistrement des mouvements de stock.
- Gestion des statuts : En préparation, Commandée, Partiellement reçue, Réceptionnée et Annulée.
- Possibilité de réception partielle.

### Module 6 — Gestion des ventes

#### US12 — Gestion des ventes

En tant que Caissier, je veux enregistrer les ventes afin de commercialiser les produits et conserver un historique des transactions.

**Critères d'acceptation :**
- Recherche et ajout de produits au panier.
- Modification des quantités et retrait de produits du panier.
- Calcul automatique des montants et du total TTC.
- Vérification du stock disponible.
- Refus de vente de produits désactivés ou en rupture.
- Validation de la vente.
- Déduction automatique des quantités vendues du stock.
- Conservation de l'historique des ventes.
- Conservation des ventes validées et gestion de leur annulation logique.
- Vérification définitive du stock au moment de la validation, dans une transaction SQL.

### Module 7 — Gestion des paiements

#### US13 — Gestion des paiements

En tant que Caissier, je veux enregistrer le paiement d'une vente afin de finaliser la transaction.

**Critères d'acceptation :**
- Sélection d'un moyen de paiement : espèces ou carte bancaire.
- Calcul automatique de la monnaie à rendre pour les paiements en espèces.
- Vérification du montant reçu.
- Confirmation du paiement par carte après validation du terminal.
- Enregistrement du moyen de paiement, du montant, de la date et de l'utilisateur responsable.
- Un seul moyen de paiement par vente.

### Module 8 — Gestion des factures et des clients

#### US14 — Gestion des factures et des clients

En tant que Caissier, je veux générer une facture associée à chaque vente afin de fournir un justificatif au client et conserver une trace de la transaction.

**Critères d'acceptation :**
- Génération automatique d'un numéro de facture unique.
- Affichage de la date, des produits, quantités, prix, montants HT, TVA et total TTC.
- Association de la facture à une vente précise.
- Enregistrement des informations du client : nom, prénom, téléphone et adresse facultative.
- Numéro de téléphone obligatoire et unique.
- Consultation et impression des factures.
- Conservation des factures après annulation d'une vente, avec indication de leur statut.
- Conservation de l'historique des ventes associé au client.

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

## 5. Exigences non fonctionnelles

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

## 6. Priorisation des besoins

Les User Stories seront classées selon trois niveaux :

- **Essentielle :** indispensable au fonctionnement de la première version.
- **Souhaitable :** améliore l'utilisation du système, mais n'empêche pas son fonctionnement.
- **Optionnelle :** fonctionnalité complémentaire pouvant être ajoutée ultérieurement.

La priorisation détaillée sera établie dans le backlog du projet.

## 7. Conclusion

Cette analyse définit les besoins fonctionnels et non fonctionnels du système POS & Inventory Management System. Elle constitue la base de la prochaine étape : la conception des données et des modèles nécessaires à l'implémentation.