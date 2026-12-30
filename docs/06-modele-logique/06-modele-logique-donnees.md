# MLD — POS & Inventory Management System (V1)

Notation : PK = clé primaire, FK = clé étrangère.

## Bloc 1 — Personnes, comptes et droits

**Personne** (PersonneId PK, Nom NOT NULL, Prenom NOT NULL, Telephone NOT NULL, TelephoneUrgence NULL, Email NULL, Adresse NULL, DateCreation NOT NULL)

**Client** (PersonneId PK FK → Personne, CreeParUtilisateurId FK → Utilisateur NOT NULL)

**Utilisateur** (PersonneId PK FK → Personne, NomUtilisateur NOT NULL, MotDePasseHash NOT NULL, DateCreationCompte NOT NULL, EtatCompte NOT NULL, NombreTentativesEchouees NOT NULL DEFAULT 0, DerniereConnexion NULL, DateBlocage NULL, DateModificationMotDePasse NULL, RoleId FK → Role NOT NULL, CreeParUtilisateurId FK → Utilisateur NULL)

**Role** (RoleId PK, NomRole NOT NULL, Description NULL, DateCreation NOT NULL, EtatRole NOT NULL)

**Permission** (PermissionId PK, CodePermission NOT NULL, Description NULL)

**RolePermissions** (RoleId FK → Role, PermissionId FK → Permission)
Clé primaire composée : (RoleId, PermissionId)

### Contraintes d'unicité

- Personne.Telephone
- Personne.Email, lorsqu'il est renseigné
- Utilisateur.NomUtilisateur
- Role.NomRole
- Permission.CodePermission

### Contraintes CHECK

```sql
-- Utilisateur
CHECK (EtatCompte IN (N'Actif', N'Bloqué', N'Désactivé'))
CHECK (NombreTentativesEchouees >= 0)

-- Role
CHECK (EtatRole IN (N'Actif', N'Désactivé'))
```

### Note d'implémentation

Dans SQL Server, une contrainte UNIQUE n'accepte qu'un seul NULL.
Pour l'email, utiliser un index unique filtré :

```sql
CREATE UNIQUE INDEX UX_Personne_Email
ON Personne (Email)
WHERE Email IS NOT NULL;
```

### Règle de nullabilité

CreeParUtilisateurId est NULL uniquement pour le premier Administrateur.
Ce cas est contrôlé par la BLL.

## Bloc 2 — Produits, catégories et fournisseurs

**Categorie** (CategoryId PK, NomCategorie NOT NULL, DateCreation NOT NULL, Etat NOT NULL, UtilisateurId FK → Utilisateur NOT NULL, DateDesactivation NULL, DesactiveParUtilisateurId FK → Utilisateur NULL, MotifDesactivation NULL)

**HistoriqueCategorie** (HistoriqueCategorieId PK, DateModification NOT NULL, ChampModifie NOT NULL, AncienneValeur NULL, NouvelleValeur NULL, CategoryId FK → Categorie NOT NULL, UtilisateurId FK → Utilisateur NOT NULL)

**Produit** (ProductId PK, ReferenceProduit NOT NULL, NomProduit NOT NULL, Description NULL, PrixAchatHT NOT NULL, PrixVenteHT NOT NULL, QuantiteEnStock NOT NULL, QuantiteDefectueuse NOT NULL, DureeGarantieMois NULL, Etat NOT NULL, CategoryId FK → Categorie NOT NULL, UtilisateurId FK → Utilisateur NOT NULL, DateDesactivation NULL, DesactiveParUtilisateurId FK → Utilisateur NULL, MotifDesactivation NULL)

**HistoriqueProduit** (HistoriqueProduitId PK, DateModification NOT NULL, ChampModifie NOT NULL, AncienneValeur NULL, NouvelleValeur NULL, ProductId FK → Produit NOT NULL, UtilisateurId FK → Utilisateur NOT NULL)

**Fournisseur** (SupplierId PK, NomFournisseur NOT NULL, Telephone NOT NULL, Email NULL, Adresse NULL, DateCreation NOT NULL, Etat NOT NULL, UtilisateurId FK → Utilisateur NOT NULL)

**FournisseurCategorie** (SupplierId FK → Fournisseur, CategoryId FK → Categorie)
Clé primaire composée : (SupplierId, CategoryId)

### Contraintes d'unicité

- Categorie.NomCategorie
- Produit.ReferenceProduit

### Contraintes CHECK

```sql
-- Categorie, Produit et Fournisseur
CHECK (Etat IN (N'Actif', N'Désactivé'))

-- Categorie
CHECK (
    (Etat = N'Actif'
        AND DateDesactivation IS NULL
        AND DesactiveParUtilisateurId IS NULL
        AND MotifDesactivation IS NULL)
    OR
    (Etat = N'Désactivé'
        AND DateDesactivation IS NOT NULL
        AND DesactiveParUtilisateurId IS NOT NULL
        AND MotifDesactivation IS NOT NULL)
)

-- Produit
CHECK (PrixAchatHT > 0)
CHECK (PrixVenteHT >= 0)
CHECK (QuantiteEnStock >= 0)
CHECK (QuantiteDefectueuse >= 0)
CHECK (DureeGarantieMois > 0)   -- NULL reste accepté

CHECK (
    (Etat = N'Actif'
        AND DateDesactivation IS NULL
        AND DesactiveParUtilisateurId IS NULL
        AND MotifDesactivation IS NULL)
    OR
    (Etat = N'Désactivé'
        AND DateDesactivation IS NOT NULL
        AND DesactiveParUtilisateurId IS NOT NULL
        AND MotifDesactivation IS NOT NULL)
)
```

## Bloc 3 — Ventes, paiements et factures

**Vente** (SaleId PK, DateVente NOT NULL, TotalHT NOT NULL, TotalTVA NOT NULL, TotalTTC NOT NULL, StatutVente NOT NULL, DateAnnulation NULL, AnnuleeParUtilisateurId FK → Utilisateur NULL, MotifAnnulation NULL, UtilisateurId FK → Utilisateur NOT NULL, ClientId FK → Client NULL)

**LigneVente** (SaleLineId PK, Quantite NOT NULL, ReferenceProduit NOT NULL, NomProduit NOT NULL, PrixUnitaireHT NOT NULL, PrixUnitaireTTC NOT NULL, TauxTVA NOT NULL, Remise NOT NULL, MontantRemiseTTC NOT NULL, MontantHT NOT NULL, MontantTVA NOT NULL, MontantTTC NOT NULL, DureeGarantieMois NULL, DemandeurRemiseId FK → Utilisateur NULL, ApprobateurRemiseId FK → Utilisateur NULL, DateApprobationRemise NULL, SaleId FK → Vente NOT NULL, ProductId FK → Produit NOT NULL)

**Paiement** (PaymentId PK, DatePaiement NOT NULL, MontantPaye NOT NULL, ModePaiement NOT NULL, MontantRecu NULL, UtilisateurId FK → Utilisateur NOT NULL, SaleId FK → Vente NOT NULL)

**Facture** (InvoiceId PK, NumeroFacture NOT NULL, DateFacture NOT NULL, StatutFacture NOT NULL, NomClient NULL, PrenomClient NULL, TelephoneClient NULL, AdresseClient NULL, SaleId FK → Vente NOT NULL, ClientId FK → Client NULL)

### Contraintes d'unicité

- Facture.NumeroFacture
- Facture.SaleId
- Paiement.SaleId

### Contraintes CHECK

```sql
-- Vente
CHECK (StatutVente IN (N'Validée', N'Annulée'))
CHECK (TotalHT >= 0 AND TotalTVA >= 0 AND TotalTTC >= 0)
CHECK (
    (StatutVente = N'Validée'
        AND DateAnnulation IS NULL
        AND AnnuleeParUtilisateurId IS NULL
        AND MotifAnnulation IS NULL)
    OR
    (StatutVente = N'Annulée'
        AND DateAnnulation IS NOT NULL
        AND AnnuleeParUtilisateurId IS NOT NULL
        AND MotifAnnulation IS NOT NULL)
)

-- LigneVente
CHECK (Quantite > 0)
CHECK (PrixUnitaireHT >= 0 AND PrixUnitaireTTC >= 0 AND TauxTVA >= 0)
CHECK (MontantHT >= 0 AND MontantTVA >= 0 AND MontantTTC >= 0)
CHECK (Remise BETWEEN 0 AND 0.05)
CHECK (MontantRemiseTTC >= 0)
CHECK (DureeGarantieMois > 0)   -- NULL reste accepté
CHECK (
    (Remise = 0
        AND MontantRemiseTTC = 0
        AND DemandeurRemiseId IS NULL
        AND ApprobateurRemiseId IS NULL
        AND DateApprobationRemise IS NULL)
    OR
    (Remise > 0
        AND DemandeurRemiseId IS NOT NULL
        AND ApprobateurRemiseId IS NOT NULL
        AND DateApprobationRemise IS NOT NULL)
)

-- Paiement
CHECK (MontantPaye > 0)
CHECK (
    (ModePaiement = N'Espèces'
        AND MontantRecu IS NOT NULL
        AND MontantRecu >= MontantPaye)
    OR
    (ModePaiement = N'Carte'
        AND MontantRecu IS NULL)
)

-- Facture
CHECK (StatutFacture IN (N'Émise', N'Annulée'))
```

### Règles contrôlées hors CHECK (BLL et transaction)

- MontantPaye est égal au TotalTTC de la vente.
- L'approbateur d'une remise est un Gérant.
- Vente.ClientId et Facture.ClientId sont identiques.
- Les ventes annulées sont remboursées et exclues du chiffre d'affaires et du total de caisse.
- Les montants sont arrondis à 2 décimales à chaque ligne (MidpointRounding.AwayFromZero) : MontantRemiseTTC puis MontantTTC, ensuite MontantHT = MontantTTC ÷ (1 + TauxTVA), et MontantTVA = MontantTTC − MontantHT. Les totaux sont la somme des lignes.

## Bloc 4 — Achats et réceptions

**Achat** (PurchaseId PK, DateAchat NOT NULL, DateReceptionPrevue NOT NULL, NomFournisseur NOT NULL, Statut NOT NULL, TotalHT NOT NULL, DateCloture NULL, ClotureParUtilisateurId FK → Utilisateur NULL, DateAnnulation NULL, AnnuleeParUtilisateurId FK → Utilisateur NULL, MotifAnnulation NULL, SupplierId FK → Fournisseur NOT NULL, UtilisateurId FK → Utilisateur NOT NULL)

**LigneAchat** (PurchaseLineId PK, ReferenceProduit NOT NULL, NomProduit NOT NULL, QuantiteCommandee NOT NULL, PrixUnitaireAchatHT NOT NULL, PurchaseId FK → Achat NOT NULL, ProductId FK → Produit NOT NULL)

**ReceptionAchat** (ReceptionId PK, DateReception NOT NULL, NumeroBonLivraison NULL, Commentaire NULL, PurchaseId FK → Achat NOT NULL, UtilisateurId FK → Utilisateur NOT NULL)

**LigneReception** (ReceptionLineId PK, QuantiteRecue NOT NULL, ReceptionId FK → ReceptionAchat NOT NULL, PurchaseLineId FK → LigneAchat NOT NULL)

### Contraintes d'unicité

- LigneReception (ReceptionId, PurchaseLineId)

### Contraintes CHECK

```sql
-- Achat
CHECK (Statut IN (N'En préparation', N'Commandée', N'Partiellement reçue',
                  N'Réceptionnée', N'Clôturée partiellement', N'Annulée'))
CHECK (TotalHT >= 0)
CHECK (
    (Statut = N'Clôturée partiellement'
        AND DateCloture IS NOT NULL AND ClotureParUtilisateurId IS NOT NULL)
    OR
    (Statut <> N'Clôturée partiellement'
        AND DateCloture IS NULL AND ClotureParUtilisateurId IS NULL)
)
CHECK (
    (Statut = N'Annulée'
        AND DateAnnulation IS NOT NULL
        AND AnnuleeParUtilisateurId IS NOT NULL
        AND MotifAnnulation IS NOT NULL)
    OR
    (Statut <> N'Annulée'
        AND DateAnnulation IS NULL
        AND AnnuleeParUtilisateurId IS NULL
        AND MotifAnnulation IS NULL)
)

-- LigneAchat
CHECK (QuantiteCommandee > 0)
CHECK (PrixUnitaireAchatHT >= 0)

-- LigneReception
CHECK (QuantiteRecue > 0)
```

### Règles contrôlées dans la transaction

- La quantité reçue cumulée ne dépasse pas la quantité commandée.
- Une ligne de réception appartient au même achat que sa réception.
- Le fournisseur est actif à la création de la commande.
- Aucune réception après clôture ou annulation.

## Bloc 5 — Stock, retours, historiques et paramètres

**RetourGarantie** (WarrantyReturnId PK, DateRetour NOT NULL, MotifRetour NOT NULL, QuantiteRetournee NOT NULL, StatutRetour NOT NULL, DateEchange NULL, Commentaire NULL, SaleLineId FK → LigneVente NOT NULL, UtilisateurId FK → Utilisateur NOT NULL, EchangeParUtilisateurId FK → Utilisateur NULL)

**MouvementStock** (StockMovementId PK, DateMouvement NOT NULL, TypeMouvement NOT NULL, TypeStock NOT NULL, Quantite NOT NULL, QuantiteAvant NOT NULL, QuantiteApres NOT NULL, Motif NOT NULL, OrigineMouvement NOT NULL, ProductId FK → Produit NOT NULL, UtilisateurId FK → Utilisateur NOT NULL, SaleId FK → Vente NULL, ReceptionId FK → ReceptionAchat NULL, WarrantyReturnId FK → RetourGarantie NULL)

**HistoriqueRoleUtilisateur** (HistoriqueRoleId PK, DateChangement NOT NULL, Motif NULL, UtilisateurId FK → Utilisateur NOT NULL, AncienRoleId FK → Role NOT NULL, NouveauRoleId FK → Role NOT NULL, ResponsableId FK → Utilisateur NOT NULL)

**HistoriqueEtatCompte** (HistoriqueEtatId PK, AncienEtat NOT NULL, NouvelEtat NOT NULL, DateChangement NOT NULL, Motif NULL, UtilisateurId FK → Utilisateur NOT NULL, ResponsableId FK → Utilisateur NULL)

ResponsableId est NULL pour un changement automatique (blocage après 3 échecs).

**HistoriqueConnexion** (HistoriqueConnexionId PK, DateTentative NOT NULL, Resultat NOT NULL, UtilisateurId FK → Utilisateur NULL)

**Parametre** (ParametreId PK, CodeParametre NOT NULL, Valeur NOT NULL, DateModification NOT NULL, UtilisateurId FK → Utilisateur NOT NULL)

### Contraintes d'unicité

- Parametre.CodeParametre

### Contraintes CHECK

```sql
-- RetourGarantie
CHECK (QuantiteRetournee > 0)
CHECK (
    (StatutRetour = N'En attente de réapprovisionnement'
        AND DateEchange IS NULL AND EchangeParUtilisateurId IS NULL)
    OR
    (StatutRetour = N'Échange effectué'
        AND DateEchange IS NOT NULL AND EchangeParUtilisateurId IS NOT NULL)
)

-- MouvementStock
CHECK (TypeMouvement IN (N'Entrée', N'Sortie'))
CHECK (TypeStock IN (N'Disponible', N'Défectueux'))
CHECK (Quantite > 0 AND QuantiteAvant >= 0 AND QuantiteApres >= 0)
CHECK (
    (TypeMouvement = N'Entrée' AND QuantiteApres = QuantiteAvant + Quantite)
    OR
    (TypeMouvement = N'Sortie' AND QuantiteApres = QuantiteAvant - Quantite)
)
CHECK (
    (OrigineMouvement = N'Vente'
        AND SaleId IS NOT NULL AND ReceptionId IS NULL AND WarrantyReturnId IS NULL)
    OR
    (OrigineMouvement = N'ReceptionAchat'
        AND SaleId IS NULL AND ReceptionId IS NOT NULL AND WarrantyReturnId IS NULL)
    OR
    (OrigineMouvement = N'RetourGarantie'
        AND SaleId IS NULL AND ReceptionId IS NULL AND WarrantyReturnId IS NOT NULL)
    OR
    (OrigineMouvement IN (N'AjustementManuel', N'StockInitial')
        AND SaleId IS NULL AND ReceptionId IS NULL AND WarrantyReturnId IS NULL)
)

-- Historiques
CHECK (AncienRoleId <> NouveauRoleId)
CHECK (AncienEtat <> NouvelEtat)
CHECK (Resultat IN (N'Réussie', N'Échouée'))

-- Parametre
CHECK (Valeur >= 0)
```

### Règles contrôlées dans la transaction ou la BLL

- La quantité totale retournée ne dépasse pas la quantité vendue.
- Le retour concerne une vente avec un client et une garantie non expirée.
- La mise à jour du stock et le mouvement sont enregistrés ensemble.
- Une vente ayant un retour ne peut pas être annulée.
- Un produit ne peut être réactivé que si sa catégorie est active.

## Types à définir au MPD

- Montants : DECIMAL(18,2).
- Taux : la remise et TauxTVA sont des fractions (0.05 et 0.20). Utiliser DECIMAL(5,4), y compris pour Parametre.Valeur.