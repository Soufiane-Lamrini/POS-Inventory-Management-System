# 04 — Dictionnaire de données (V1)

Source : MLD V1. PK = clé primaire, FK = clé étrangère. Les longueurs sont des propositions.

## Personne

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| PersonneId | Identifiant de la personne | INT IDENTITY | PK | — |
| Nom | Nom de famille | NVARCHAR(50) | NOT NULL | — |
| Prenom | Prénom | NVARCHAR(50) | NOT NULL | — |
| Telephone | Numéro de téléphone | NVARCHAR(20) | NOT NULL, unique | — |
| TelephoneUrgence | Téléphone d'urgence | NVARCHAR(20) | NULL | — |
| Email | Adresse électronique | NVARCHAR(254) | NULL, unique si renseigné | — |
| Adresse | Adresse postale | NVARCHAR(250) | NULL | — |
| DateCreation | Date de création de la fiche | DATETIME2 | NOT NULL | — |

## Client

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| PersonneId | Personne cliente | INT | PK, FK → Personne | — |
| CreeParUtilisateurId | Créateur de la fiche client | INT | FK → Utilisateur, NOT NULL | — |

## Utilisateur

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| PersonneId | Personne titulaire du compte | INT | PK, FK → Personne | — |
| NomUtilisateur | Identifiant de connexion | NVARCHAR(50) | NOT NULL, unique | — |
| MotDePasseHash | Mot de passe haché avec sel | NVARCHAR(255) | NOT NULL | Jamais en clair |
| DateCreationCompte | Date de création du compte | DATETIME2 | NOT NULL | — |
| EtatCompte | État du compte | NVARCHAR(20) | NOT NULL | — |
| NombreTentativesEchouees | Échecs consécutifs de connexion | INT | NOT NULL | Bloqué à 3, remis à 0 après succès |
| DerniereConnexion | Dernière connexion réussie | DATETIME2 | NULL | — |
| DateBlocage | Date du blocage | DATETIME2 | NULL | — |
| DateModificationMotDePasse | Dernier changement de mot de passe | DATETIME2 | NULL | — |
| RoleId | Rôle du compte | INT | FK → Role, NOT NULL | — |
| CreeParUtilisateurId | Créateur du compte | INT | FK → Utilisateur, NULL | NULL pour le premier Administrateur |

## Role

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| RoleId | Identifiant du rôle | INT IDENTITY | PK | — |
| NomRole | Nom du rôle | NVARCHAR(30) | NOT NULL, unique | — |
| Description | Description du rôle | NVARCHAR(200) | NULL | — |
| DateCreation | Date de création | DATETIME2 | NOT NULL | — |
| EtatRole | État du rôle | NVARCHAR(20) | NOT NULL | — |

## Permission

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| PermissionId | Identifiant de la permission | INT IDENTITY | PK | — |
| CodePermission | Code de la permission | NVARCHAR(50) | NOT NULL, unique | — |
| Description | Description | NVARCHAR(200) | NULL | — |

## RolePermissions

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| RoleId | Rôle concerné | INT | PK, FK → Role | — |
| PermissionId | Permission accordée | INT | PK, FK → Permission | — |

## Categorie

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| CategoryId | Identifiant de la catégorie | INT IDENTITY | PK | — |
| NomCategorie | Nom de la catégorie | NVARCHAR(100) | NOT NULL, unique | — |
| DateCreation | Date de création | DATETIME2 | NOT NULL | — |
| Etat | État de la catégorie | NVARCHAR(20) | NOT NULL | — |
| UtilisateurId | Créateur de la catégorie | INT | FK → Utilisateur, NOT NULL | — |
| DateDesactivation | Date de désactivation | DATETIME2 | NULL | NULL si active |
| DesactiveParUtilisateurId | Auteur de la désactivation | INT | FK → Utilisateur, NULL | NULL si active |
| MotifDesactivation | Motif de désactivation | NVARCHAR(250) | NULL | NULL si active |

## HistoriqueCategorie

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| HistoriqueCategorieId | Identifiant de l'historique | INT IDENTITY | PK | — |
| DateModification | Date de la modification | DATETIME2 | NOT NULL | — |
| ChampModifie | Champ modifié | NVARCHAR(50) | NOT NULL | — |
| AncienneValeur | Valeur avant | NVARCHAR(500) | NULL | — |
| NouvelleValeur | Valeur après | NVARCHAR(500) | NULL | — |
| CategoryId | Catégorie modifiée | INT | FK → Categorie, NOT NULL | — |
| UtilisateurId | Auteur de la modification | INT | FK → Utilisateur, NOT NULL | — |

## Produit

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| ProductId | Identifiant du produit | INT IDENTITY | PK | — |
| ReferenceProduit | Référence du produit | NVARCHAR(50) | NOT NULL, unique | Non modifiable |
| NomProduit | Nom du produit | NVARCHAR(150) | NOT NULL | — |
| Description | Description | NVARCHAR(500) | NULL | — |
| PrixAchatHT | Prix d'achat hors taxe | DECIMAL(18,2) | NOT NULL | — |
| PrixVenteHT | Prix de vente hors taxe | DECIMAL(18,2) | NOT NULL | PrixAchatHT × 1,20 |
| QuantiteEnStock | Stock disponible | INT | NOT NULL | Tenu à jour avec les mouvements |
| QuantiteDefectueuse | Stock défectueux | INT | NOT NULL | Tenu à jour avec les mouvements |
| DureeGarantieMois | Garantie en mois | INT | NULL | — |
| Etat | État du produit | NVARCHAR(20) | NOT NULL | — |
| CategoryId | Catégorie du produit | INT | FK → Categorie, NOT NULL | — |
| UtilisateurId | Créateur du produit | INT | FK → Utilisateur, NOT NULL | — |
| DateDesactivation | Date de désactivation | DATETIME2 | NULL | — |
| DesactiveParUtilisateurId | Auteur de la désactivation | INT | FK → Utilisateur, NULL | — |
| MotifDesactivation | Motif de désactivation | NVARCHAR(250) | NULL | — |

## HistoriqueProduit

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| HistoriqueProduitId | Identifiant de l'historique | INT IDENTITY | PK | — |
| DateModification | Date de la modification | DATETIME2 | NOT NULL | — |
| ChampModifie | Champ modifié | NVARCHAR(50) | NOT NULL | — |
| AncienneValeur | Valeur avant | NVARCHAR(500) | NULL | — |
| NouvelleValeur | Valeur après | NVARCHAR(500) | NULL | — |
| ProductId | Produit modifié | INT | FK → Produit, NOT NULL | — |
| UtilisateurId | Auteur de la modification | INT | FK → Utilisateur, NOT NULL | — |

## Fournisseur

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| SupplierId | Identifiant du fournisseur | INT IDENTITY | PK | — |
| NomFournisseur | Nom de la société | NVARCHAR(150) | NOT NULL | — |
| Telephone | Téléphone | NVARCHAR(20) | NOT NULL | — |
| Email | Adresse électronique | NVARCHAR(254) | NULL | — |
| Adresse | Adresse | NVARCHAR(250) | NULL | — |
| DateCreation | Date de création | DATETIME2 | NOT NULL | — |
| Etat | État du fournisseur | NVARCHAR(20) | NOT NULL | — |
| UtilisateurId | Créateur du fournisseur | INT | FK → Utilisateur, NOT NULL | — |

## FournisseurCategorie

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| SupplierId | Fournisseur | INT | PK, FK → Fournisseur | — |
| CategoryId | Catégorie fournie | INT | PK, FK → Categorie | — |

## Vente

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| SaleId | Identifiant de la vente | INT IDENTITY | PK | — |
| DateVente | Date de la vente | DATETIME2 | NOT NULL | — |
| TotalHT | Total hors taxe | DECIMAL(18,2) | NOT NULL | Somme des MontantHT des lignes |
| TotalTVA | Total de la TVA | DECIMAL(18,2) | NOT NULL | Somme des MontantTVA des lignes |
| TotalTTC | Total toutes taxes comprises | DECIMAL(18,2) | NOT NULL | Somme des MontantTTC des lignes |
| StatutVente | Statut de la vente | NVARCHAR(20) | NOT NULL | — |
| DateAnnulation | Date d'annulation | DATETIME2 | NULL | — |
| AnnuleeParUtilisateurId | Auteur de l'annulation | INT | FK → Utilisateur, NULL | — |
| MotifAnnulation | Motif d'annulation | NVARCHAR(250) | NULL | — |
| UtilisateurId | Vendeur | INT | FK → Utilisateur, NOT NULL | — |
| ClientId | Client de la vente | INT | FK → Client, NULL | Obligatoire si garantie ou total ≥ 1 000 DH |

## LigneVente

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| SaleLineId | Identifiant de la ligne | INT IDENTITY | PK | — |
| Quantite | Quantité vendue | INT | NOT NULL | — |
| ReferenceProduit | Référence copiée | NVARCHAR(50) | NOT NULL | Copie au moment de la vente |
| NomProduit | Nom copié | NVARCHAR(150) | NOT NULL | Copie au moment de la vente |
| PrixUnitaireHT | Prix unitaire HT | DECIMAL(18,2) | NOT NULL | Avant remise |
| PrixUnitaireTTC | Prix unitaire TTC | DECIMAL(18,2) | NOT NULL | Avant remise |
| TauxTVA | Taux de TVA appliqué | DECIMAL(5,4) | NOT NULL | Copie du paramètre TAUX_TVA |
| Remise | Taux de remise | DECIMAL(5,4) | NOT NULL | — |
| MontantRemiseTTC | Montant de la remise | DECIMAL(18,2) | NOT NULL | Quantite × PrixUnitaireTTC × Remise |
| MontantHT | Montant HT de la ligne | DECIMAL(18,2) | NOT NULL | MontantTTC ÷ (1 + TauxTVA) |
| MontantTVA | Montant de TVA | DECIMAL(18,2) | NOT NULL | MontantTTC − MontantHT |
| MontantTTC | Montant TTC de la ligne | DECIMAL(18,2) | NOT NULL | Quantite × PrixUnitaireTTC − MontantRemiseTTC |
| DureeGarantieMois | Garantie copiée | INT | NULL | Copie au moment de la vente |
| DemandeurRemiseId | Caissier demandeur | INT | FK → Utilisateur, NULL | — |
| ApprobateurRemiseId | Gérant approbateur | INT | FK → Utilisateur, NULL | — |
| DateApprobationRemise | Date d'approbation | DATETIME2 | NULL | — |
| SaleId | Vente | INT | FK → Vente, NOT NULL | — |
| ProductId | Produit vendu | INT | FK → Produit, NOT NULL | — |

## Paiement

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| PaymentId | Identifiant du paiement | INT IDENTITY | PK | — |
| DatePaiement | Date du paiement | DATETIME2 | NOT NULL | — |
| MontantPaye | Montant payé | DECIMAL(18,2) | NOT NULL | Égal au TotalTTC de la vente |
| ModePaiement | Mode de paiement | NVARCHAR(10) | NOT NULL | — |
| MontantRecu | Espèces reçues | DECIMAL(18,2) | NULL | Monnaie = MontantRecu − MontantPaye, non stockée |
| UtilisateurId | Encaisseur | INT | FK → Utilisateur, NOT NULL | — |
| SaleId | Vente réglée | INT | FK → Vente, NOT NULL, unique | — |

## Facture

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| InvoiceId | Identifiant de la facture | INT IDENTITY | PK | — |
| NumeroFacture | Numéro de facture | NVARCHAR(30) | NOT NULL, unique | Généré automatiquement, format à définir |
| DateFacture | Date de la facture | DATETIME2 | NOT NULL | — |
| StatutFacture | Statut de la facture | NVARCHAR(20) | NOT NULL | — |
| NomClient | Nom copié | NVARCHAR(50) | NULL | Copie au moment de la vente |
| PrenomClient | Prénom copié | NVARCHAR(50) | NULL | Copie au moment de la vente |
| TelephoneClient | Téléphone copié | NVARCHAR(20) | NULL | Copie au moment de la vente |
| AdresseClient | Adresse copiée | NVARCHAR(250) | NULL | Copie au moment de la vente |
| SaleId | Vente facturée | INT | FK → Vente, NOT NULL, unique | — |
| ClientId | Client facturé | INT | FK → Client, NULL | Identique à Vente.ClientId |

## Achat

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| PurchaseId | Identifiant de la commande | INT IDENTITY | PK | — |
| DateAchat | Date de commande | DATETIME2 | NOT NULL | — |
| DateReceptionPrevue | Date de réception prévue | DATE | NOT NULL | — |
| NomFournisseur | Nom copié du fournisseur | NVARCHAR(150) | NOT NULL | Copie à la commande |
| Statut | Statut de la commande | NVARCHAR(30) | NOT NULL | — |
| TotalHT | Total commandé HT | DECIMAL(18,2) | NOT NULL | Somme de QuantiteCommandee × PrixUnitaireAchatHT |
| DateCloture | Date de clôture partielle | DATETIME2 | NULL | — |
| ClotureParUtilisateurId | Auteur de la clôture | INT | FK → Utilisateur, NULL | — |
| DateAnnulation | Date d'annulation | DATETIME2 | NULL | — |
| AnnuleeParUtilisateurId | Auteur de l'annulation | INT | FK → Utilisateur, NULL | — |
| MotifAnnulation | Motif d'annulation | NVARCHAR(250) | NULL | — |
| SupplierId | Fournisseur | INT | FK → Fournisseur, NOT NULL | — |
| UtilisateurId | Créateur de la commande | INT | FK → Utilisateur, NOT NULL | — |

## LigneAchat

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| PurchaseLineId | Identifiant de la ligne | INT IDENTITY | PK | — |
| ReferenceProduit | Référence copiée | NVARCHAR(50) | NOT NULL | Copie à la commande |
| NomProduit | Nom copié | NVARCHAR(150) | NOT NULL | Copie à la commande |
| QuantiteCommandee | Quantité commandée | INT | NOT NULL | — |
| PrixUnitaireAchatHT | Prix convenu HT | DECIMAL(18,2) | NOT NULL | — |
| PurchaseId | Commande | INT | FK → Achat, NOT NULL | — |
| ProductId | Produit commandé | INT | FK → Produit, NOT NULL | — |

## ReceptionAchat

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| ReceptionId | Identifiant de la réception | INT IDENTITY | PK | — |
| DateReception | Date de réception | DATETIME2 | NOT NULL | — |
| NumeroBonLivraison | Numéro du bon de livraison | NVARCHAR(50) | NULL | — |
| Commentaire | Commentaire | NVARCHAR(500) | NULL | — |
| PurchaseId | Commande reçue | INT | FK → Achat, NOT NULL | — |
| UtilisateurId | Réceptionnaire | INT | FK → Utilisateur, NOT NULL | — |

## LigneReception

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| ReceptionLineId | Identifiant de la ligne | INT IDENTITY | PK | — |
| QuantiteRecue | Quantité reçue | INT | NOT NULL | Cumul ≤ quantité commandée |
| ReceptionId | Réception | INT | FK → ReceptionAchat, NOT NULL | — |
| PurchaseLineId | Ligne commandée | INT | FK → LigneAchat, NOT NULL | — |

## RetourGarantie

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| WarrantyReturnId | Identifiant du retour | INT IDENTITY | PK | — |
| DateRetour | Date de la demande | DATETIME2 | NOT NULL | Doit précéder la fin de garantie |
| MotifRetour | Motif du retour | NVARCHAR(250) | NOT NULL | — |
| QuantiteRetournee | Quantité retournée | INT | NOT NULL | Cumul ≤ quantité vendue |
| StatutRetour | Statut de la demande | NVARCHAR(40) | NOT NULL | — |
| DateEchange | Date de l'échange | DATETIME2 | NULL | — |
| Commentaire | Commentaire | NVARCHAR(500) | NULL | — |
| SaleLineId | Ligne vendue concernée | INT | FK → LigneVente, NOT NULL | — |
| UtilisateurId | Autorisateur du retour | INT | FK → Utilisateur, NOT NULL | — |
| EchangeParUtilisateurId | Auteur de l'échange | INT | FK → Utilisateur, NULL | — |

## MouvementStock

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| StockMovementId | Identifiant du mouvement | INT IDENTITY | PK | — |
| DateMouvement | Date du mouvement | DATETIME2 | NOT NULL | — |
| TypeMouvement | Sens du mouvement | NVARCHAR(10) | NOT NULL | — |
| TypeStock | Stock concerné | NVARCHAR(15) | NOT NULL | — |
| Quantite | Quantité déplacée | INT | NOT NULL | — |
| QuantiteAvant | Stock avant | INT | NOT NULL | — |
| QuantiteApres | Stock après | INT | NOT NULL | QuantiteAvant ± Quantite |
| Motif | Motif | NVARCHAR(250) | NOT NULL | — |
| OrigineMouvement | Origine du mouvement | NVARCHAR(30) | NOT NULL | — |
| ProductId | Produit concerné | INT | FK → Produit, NOT NULL | — |
| UtilisateurId | Responsable | INT | FK → Utilisateur, NOT NULL | — |
| SaleId | Vente d'origine | INT | FK → Vente, NULL | — |
| ReceptionId | Réception d'origine | INT | FK → ReceptionAchat, NULL | — |
| WarrantyReturnId | Retour d'origine | INT | FK → RetourGarantie, NULL | — |

## HistoriqueRoleUtilisateur

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| HistoriqueRoleId | Identifiant | INT IDENTITY | PK | — |
| DateChangement | Date du changement | DATETIME2 | NOT NULL | — |
| Motif | Motif | NVARCHAR(250) | NULL | — |
| UtilisateurId | Compte concerné | INT | FK → Utilisateur, NOT NULL | — |
| AncienRoleId | Ancien rôle | INT | FK → Role, NOT NULL | — |
| NouveauRoleId | Nouveau rôle | INT | FK → Role, NOT NULL | — |
| ResponsableId | Administrateur responsable | INT | FK → Utilisateur, NOT NULL | — |

## HistoriqueEtatCompte

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| HistoriqueEtatId | Identifiant | INT IDENTITY | PK | — |
| AncienEtat | État avant | NVARCHAR(20) | NOT NULL | — |
| NouvelEtat | État après | NVARCHAR(20) | NOT NULL | — |
| DateChangement | Date du changement | DATETIME2 | NOT NULL | — |
| Motif | Motif | NVARCHAR(250) | NULL | — |
| UtilisateurId | Compte concerné | INT | FK → Utilisateur, NOT NULL | — |
| ResponsableId | Responsable du changement | INT | FK → Utilisateur, NULL | NULL si changement automatique (blocage après 3 échecs) |

## HistoriqueConnexion

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| HistoriqueConnexionId | Identifiant | INT IDENTITY | PK | — |
| DateTentative | Date de la tentative | DATETIME2 | NOT NULL | — |
| Resultat | Résultat | NVARCHAR(10) | NOT NULL | — |
| UtilisateurId | Compte visé | INT | FK → Utilisateur, NULL | NULL si nom inconnu |

## Parametre

| Code | Désignation | Type | Contraintes | Règle |
|---|---|---|---|---|
| ParametreId | Identifiant | INT IDENTITY | PK | — |
| CodeParametre | Code du paramètre | NVARCHAR(50) | NOT NULL, unique | — |
| Valeur | Valeur du paramètre | DECIMAL(5,4) | NOT NULL | TAUX_TVA = 0,20 au départ |
| DateModification | Dernière modification | DATETIME2 | NOT NULL | — |
| UtilisateurId | Auteur de la modification | INT | FK → Utilisateur, NOT NULL | — |

## Énumérations

| Donnée | Valeurs |
|---|---|
| EtatCompte, AncienEtat, NouvelEtat | Actif, Bloqué, Désactivé |
| EtatRole, Etat (catégorie, produit, fournisseur) | Actif, Désactivé |
| Resultat | Réussie, Échouée |
| StatutVente | Validée, Annulée |
| StatutFacture | Émise, Annulée |
| ModePaiement | Espèces, Carte |
| Statut (achat) | En préparation, Commandée, Partiellement reçue, Réceptionnée, Clôturée partiellement, Annulée |
| StatutRetour | En attente de réapprovisionnement, Échange effectué |
| TypeMouvement | Entrée, Sortie |
| TypeStock | Disponible, Défectueux |
| OrigineMouvement | Vente, ReceptionAchat, RetourGarantie, AjustementManuel, StockInitial |

## Politique d'arrondi

Les montants sont arrondis à 2 décimales à chaque ligne (MidpointRounding.AwayFromZero) : MontantRemiseTTC puis MontantTTC, ensuite MontantHT = MontantTTC ÷ (1 + TauxTVA), et MontantTVA = MontantTTC − MontantHT. Les totaux sont la somme des lignes.