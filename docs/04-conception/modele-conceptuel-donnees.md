# POS & Inventory Management System
## Document de référence — MCD consolidé V1

**Version :** 1.1  
**Technologies prévues :** C#, WinForms, ADO.NET, SQL Server  
**Langue de l'application :** Français  
**Devise :** MAD (DH)

---

# 1. Présentation du projet

Le projet consiste à développer une application Desktop de gestion commerciale permettant de gérer :

- Les utilisateurs et leurs rôles.
- Les clients, produits, catégories et fournisseurs.
- Les ventes, factures et paiements.
- Les achats et les réceptions.
- Les stocks et leurs mouvements.
- Les retours et échanges sous garantie.
- Les historiques et les opérations sensibles.

La V1 sera une application mono-magasin et mono-caisse.

# 2. Liste des entités et attributs

## 2.1. Personne

| Attribut | Contraintes |
|---|---|
| PersonneId | Identifiant |
| Nom | Obligatoire |
| Prenom | Obligatoire |
| Telephone | Obligatoire, unique |
| TelephoneUrgence | Facultatif |
| Email | Facultatif, unique si renseigné |
| Adresse | Facultatif |
| DateCreation | Obligatoire |

## 2.2. Client

| Attribut | Contraintes |
|---|---|
| PersonneId | Identifiant partagé avec Personne |

`PersonneId` est simultanément la clé primaire et une clé étrangère vers `Personne`.

## 2.3. Utilisateur

| Attribut | Contraintes |
|---|---|
| PersonneId | Identifiant partagé avec Personne |
| NomUtilisateur | Obligatoire, unique |
| MotDePasseHash | Obligatoire |
| DateCreationCompte | Obligatoire |
| EtatCompte | Actif / Bloqué / Désactivé |
| NombreTentativesEchouees | Initialisé à 0 |
| DerniereConnexion | Facultatif |
| DateBlocage | Facultatif |
| DateModificationMotDePasse | Facultatif |
| RoleId | Référence vers Role |

## 2.4. Role

| Attribut | Contraintes |
|---|---|
| RoleId | Identifiant |
| NomRole | Obligatoire, unique |
| Description | Facultatif |
| DateCreation | Obligatoire |
| EtatRole | Actif / Désactivé |

## 2.4 bis. Permission

| Attribut | Contraintes |
|---|---|
| PermissionId | Identifiant |
| CodePermission | Obligatoire, unique (ex. VENTE_ANNULER) |
| Description | Facultatif |

`RolePermissions` n'est pas une entité du MCD : c'est l'association « Accorder » entre Role et Permission, qui devient une table au MLD.

## 2.5. HistoriqueRoleUtilisateur

| Attribut | Contraintes |
|---|---|
| HistoriqueRoleId | Identifiant |
| DateChangement | Obligatoire |
| Motif | Facultatif |
| UtilisateurId | Utilisateur concerné |
| AncienRoleId | Ancien rôle |
| NouveauRoleId | Nouveau rôle |
| ResponsableId | Administrateur responsable |

L'ancien rôle doit être différent du nouveau rôle.

## 2.6. HistoriqueEtatCompte

| Attribut | Contraintes |
|---|---|
| HistoriqueEtatId | Identifiant |
| AncienEtat | Obligatoire |
| NouvelEtat | Obligatoire |
| DateChangement | Obligatoire |
| Motif | Facultatif |
| UtilisateurId | Utilisateur concerné |
| ResponsableId | Utilisateur responsable |

Chaque changement d'état du compte doit être enregistré.

## 2.7. HistoriqueConnexion

| Attribut | Contraintes |
|---|---|
| HistoriqueConnexionId | Identifiant |
| DateTentative | Obligatoire |
| Resultat | Réussie / Échouée |
| UtilisateurId | Facultatif |

`AdresseIP` est reportée à la V2.

Une tentative avec un nom d'utilisateur inexistant peut être enregistrée sans association avec un utilisateur.

## 2.8. Produit

| Attribut | Contraintes |
|---|---|
| ProductId | Identifiant |
| ReferenceProduit | Obligatoire, unique |
| NomProduit | Obligatoire |
| Description | Facultatif |
| PrixAchatHT | Strictement positif |
| PrixVenteHT | Supérieur ou égal à 0 |
| QuantiteEnStock | Supérieure ou égale à 0 |
| QuantiteDefectueuse | Supérieure ou égale à 0 |
| DureeGarantieMois | NULL (sans garantie) ou entier strictement positif |
| Etat | Actif / Désactivé |
| CategoryId | Référence vers Categorie |
| UtilisateurId | Créateur du produit |
| DateDesactivation | Renseignée si le produit est désactivé |
| DesactiveParUtilisateurId | Renseigné si le produit est désactivé |
| MotifDesactivation | Renseigné si le produit est désactivé |

Les trois champs de désactivation sont `NULL` pour un produit actif. La référence n'est pas modifiable après la création.

### 2.8 bis. HistoriqueProduit

| Attribut | Contraintes |
|---|---|
| HistoriqueProduitId | Identifiant |
| DateModification | Obligatoire |
| ChampModifie | Obligatoire |
| AncienneValeur | Facultatif |
| NouvelleValeur | Facultatif |
| ProductId | Référence vers Produit |
| UtilisateurId | Auteur de la modification |

Chaque modification, désactivation ou réactivation d'un produit est enregistrée.

## 2.9. Categorie

| Attribut | Contraintes |
|---|---|
| CategoryId | Identifiant |
| NomCategorie | Obligatoire, unique |
| DateCreation | Obligatoire |
| Etat | Actif / Désactivé |

Une catégorie ne peut être désactivée tant qu'elle contient des produits actifs.

## 2.10. Fournisseur

| Attribut | Contraintes |
|---|---|
| SupplierId | Identifiant |
| NomFournisseur | Obligatoire |
| Telephone | Obligatoire |
| Email | Facultatif |
| Adresse | Facultatif |
| DateCreation | Obligatoire |
| Etat | Actif / Désactivé |
| UtilisateurId | Créateur du fournisseur |

La désactivation est refusée tant qu'une commande est « En préparation », « Commandée » ou « Partiellement reçue ». Un fournisseur désactivé ne peut pas recevoir de nouvelle commande.

## 2.11. Vente

| Attribut | Contraintes |
|---|---|
| SaleId | Identifiant |
| DateVente | Obligatoire |
| TotalHT | Obligatoire |
| TotalTVA | Obligatoire |
| TotalTTC | Obligatoire |
| StatutVente | Validée / Annulée |
| DateAnnulation | Facultatif |
| AnnuleeParUtilisateurId | Facultatif |
| MotifAnnulation | Facultatif |
| UtilisateurId | Utilisateur responsable de la vente |
| ClientId | Facultatif |

Une vente anonyme est autorisée, sauf dans les cas où une fiche client est obligatoire selon les règles métier.

## 2.12. LigneVente

| Attribut | Contraintes |
|---|---|
| SaleLineId | Identifiant |
| Quantite | Strictement positive |
| ReferenceProduit | Copie historique, obligatoire |
| NomProduit | Copie historique, obligatoire |
| PrixUnitaireHT | Prix historique avant remise |
| PrixUnitaireTTC | Prix historique avant remise |
| TauxTVA | Taux appliqué |
| Remise | Taux entre 0 et 5 % |
| MontantRemiseTTC | Supérieur ou égal à 0 |
| MontantHT | Montant de la ligne après remise |
| MontantTVA | Montant de la ligne après remise |
| MontantTTC | Montant de la ligne après remise |
| DureeGarantieMois | Copie historique ; NULL ou strictement positive |
| DemandeurRemiseId | Facultatif |
| ApprobateurRemiseId | Facultatif |
| DateApprobationRemise | Facultatif |
| SaleId | Référence vers Vente |
| ProductId | Référence vers Produit |

Les trois champs d'approbation sont obligatoires si la remise est positive et `NULL` si elle est égale à zéro.

## 2.13. Achat

| Attribut | Contraintes |
|---|---|
| PurchaseId | Identifiant |
| DateAchat | Obligatoire |
| DateReceptionPrevue | Obligatoire |
| NomFournisseur | Copie historique, obligatoire |
| Statut | Obligatoire |
| TotalHT | Total initial commandé |
| DateCloture | Facultatif |
| ClotureParUtilisateurId | Facultatif |
| DateAnnulation | Renseignée si la commande est annulée |
| AnnuleeParUtilisateurId | Renseigné si la commande est annulée |
| MotifAnnulation | Renseigné si la commande est annulée |
| SupplierId | Référence vers Fournisseur |
| UtilisateurId | Créateur de l'achat |

Statuts autorisés :

- En préparation
- Commandée
- Partiellement reçue
- Réceptionnée
- Clôturée partiellement
- Annulée

## 2.14. LigneAchat

| Attribut | Contraintes |
|---|---|
| PurchaseLineId | Identifiant |
| ReferenceProduit | Copie historique, obligatoire |
| NomProduit | Copie historique, obligatoire |
| QuantiteCommandee | Strictement positive |
| PrixUnitaireAchatHT | Prix convenu |
| PurchaseId | Référence vers Achat |
| ProductId | Référence vers Produit |

## 2.15. ReceptionAchat

| Attribut | Contraintes |
|---|---|
| ReceptionId | Identifiant |
| DateReception | Obligatoire |
| NumeroBonLivraison | Facultatif |
| Commentaire | Facultatif |
| PurchaseId | Référence vers Achat |
| UtilisateurId | Utilisateur réceptionnaire |

## 2.16. LigneReception

| Attribut | Contraintes |
|---|---|
| ReceptionLineId | Identifiant |
| QuantiteRecue | Strictement positive |
| ReceptionId | Référence vers ReceptionAchat |
| PurchaseLineId | Référence vers LigneAchat |

La quantité totale reçue ne peut jamais dépasser la quantité commandée.

## 2.17. Paiement

| Attribut | Contraintes |
|---|---|
| PaymentId | Identifiant |
| DatePaiement | Obligatoire |
| MontantPaye | Strictement positif |
| ModePaiement | Espèces / Carte |
| MontantRecu | Facultatif selon le mode |
| UtilisateurId | Utilisateur responsable de l'encaissement |
| SaleId | Référence vers Vente |

`MontantRecu` est obligatoire pour les paiements en espèces et `NULL` pour les paiements par carte.

## 2.18. Facture

| Attribut | Contraintes |
|---|---|
| InvoiceId | Identifiant |
| NumeroFacture | Obligatoire, unique |
| DateFacture | Obligatoire |
| SaleId | Référence vers Vente |
| ClientId | Facultatif |
| StatutFacture | Émise / Annulée |
| NomClient | Copie historique |
| PrenomClient | Copie historique |
| TelephoneClient | Copie historique |
| AdresseClient | Copie historique, facultative |

Pour un client de passage, `ClientId` et les copies du client sont `NULL`.

Chaque vente possède une facture unique.

## 2.19. MouvementStock

| Attribut | Contraintes |
|---|---|
| StockMovementId | Identifiant |
| DateMouvement | Obligatoire |
| TypeMouvement | Entrée / Sortie |
| TypeStock | Disponible / Défectueux |
| Quantite | Strictement positive |
| QuantiteAvant | Obligatoire |
| QuantiteApres | Obligatoire |
| Motif | Obligatoire |
| OrigineMouvement | Obligatoire |
| ProductId | Référence vers Produit |
| UtilisateurId | Responsable |
| SaleId | Facultatif |
| ReceptionId | Facultatif |
| WarrantyReturnId | Facultatif |

Origines autorisées :

- Vente
- ReceptionAchat
- RetourGarantie
- AjustementManuel
- StockInitial

Une seule référence d'origine peut être renseignée, sauf pour un ajustement manuel ou un stock initial, où les trois références sont `NULL`.

## 2.20. RetourGarantie

| Attribut | Contraintes |
|---|---|
| WarrantyReturnId | Identifiant |
| DateRetour | Obligatoire |
| MotifRetour | Obligatoire |
| QuantiteRetournee | Strictement positive |
| StatutRetour | Obligatoire |
| DateEchange | Facultatif |
| Commentaire | Facultatif |
| SaleLineId | Référence vers LigneVente |
| UtilisateurId | Gérant ou Administrateur ayant autorisé le retour |
| EchangeParUtilisateurId | Renseigné lorsque l'échange est effectué |

Statuts :

- En attente de réapprovisionnement
- Échange effectué

---

## 2.21. Parametre

| Attribut | Contraintes |
|---|---|
| ParametreId | Identifiant |
| CodeParametre | Obligatoire, unique (ex. TAUX_TVA) |
| Valeur | Obligatoire, DECIMAL, supérieure ou égale à 0 |
| DateModification | Obligatoire |
| UtilisateurId | Auteur de la dernière modification |

Valeur initiale : `TAUX_TVA` = 20 %. Seul l'Administrateur peut la modifier. Un changement de taux ne modifie pas les ventes passées.

---

# 3. Dictionnaire des associations et cardinalités

Les cardinalités sont indiquées sous la forme (min,max).

## 3.1. Personnes et comptes

| Association | Première entité | Deuxième entité |
|---|---|---|
| Spécialisation Client | Personne (0,1) | Client (1,1) |
| Spécialisation Utilisateur | Personne (0,1) | Utilisateur (1,1) |
| Attribution du rôle | Role (0,N) | Utilisateur (1,1) |
| Accorder (RolePermissions) | Role (0,N) | Permission (0,N) |
| Modifier un paramètre | Utilisateur (0,N) | Parametre (1,1) |
| Création d'un compte | Utilisateur créateur (0,N) | Utilisateur créé (0,1) |
| Création d'une fiche client | Utilisateur (0,N) | Client (1,1) |

Une personne peut être à la fois client et utilisateur.

## 3.2. Historiques et sécurité

| Association | Première entité | Deuxième entité |
|---|---|---|
| Utilisateur concerné par changement de rôle | Utilisateur (0,N) | HistoriqueRoleUtilisateur (1,1) |
| Ancien rôle | Role (0,N) | HistoriqueRoleUtilisateur (1,1) |
| Nouveau rôle | Role (0,N) | HistoriqueRoleUtilisateur (1,1) |
| Administrateur responsable | Utilisateur (0,N) | HistoriqueRoleUtilisateur (1,1) |
| Historique d'état du compte | Utilisateur (0,N) | HistoriqueEtatCompte (1,1) |
| Responsable du changement d'état | Utilisateur (0,N) | HistoriqueEtatCompte (1,1) |
| Historique de connexion | Utilisateur (0,N) | HistoriqueConnexion (0,1) |

## 3.3. Produits et fournisseurs

| Association | Première entité | Deuxième entité |
|---|---|---|
| Appartenance à une catégorie | Categorie (0,N) | Produit (1,1) |
| Création d'un produit | Utilisateur (0,N) | Produit (1,1) |
| Création d'un fournisseur | Utilisateur (0,N) | Fournisseur (1,1) |
| Catégories fournies | Fournisseur (0,N) | Categorie (0,N) |
| Historique d'un produit | Produit (0,N) | HistoriqueProduit (1,1) |
| Auteur d'une modification | Utilisateur (0,N) | HistoriqueProduit (1,1) |
| Désactivation d'un produit | Utilisateur (0,N) | Produit (0,1) |

La relation directe Fournisseur–Produit est supprimée. Elle est déduite des achats et des lignes d'achat.

## 3.4. Ventes et factures

| Association | Première entité | Deuxième entité |
|---|---|---|
| Effectuer une vente | Utilisateur (0,N) | Vente (1,1) |
| Vente d'un client | Client (0,N) | Vente (0,1) |
| Contenir des lignes | Vente (1,N) | LigneVente (1,1) |
| Concerner un produit | Produit (0,N) | LigneVente (1,1) |
| Générer une facture | Vente (1,1) | Facture (1,1) |
| Facture d'un client | Client (0,N) | Facture (0,1) |
| Avoir un paiement | Vente (1,1) | Paiement (1,1) |
| Encaisser un paiement | Utilisateur (0,N) | Paiement (1,1) |
| Annuler une vente | Utilisateur (0,N) | Vente (0,1) |

## 3.5. Achats et réceptions

| Association | Première entité | Deuxième entité |
|---|---|---|
| Effectuer un achat | Utilisateur (0,N) | Achat (1,1) |
| Clôturer un achat | Utilisateur (0,N) | Achat (0,1) |
| Annuler un achat | Utilisateur (0,N) | Achat (0,1) |
| Concerner un fournisseur | Fournisseur (0,N) | Achat (1,1) |
| Contenir des lignes | Achat (1,N) | LigneAchat (1,1) |
| Concerner un produit | Produit (0,N) | LigneAchat (1,1) |
| Posséder des réceptions | Achat (0,N) | ReceptionAchat (1,1) |
| Enregistrer une réception | Utilisateur (0,N) | ReceptionAchat (1,1) |
| Contenir des lignes reçues | ReceptionAchat (1,N) | LigneReception (1,1) |
| Correspondre à une ligne commandée | LigneAchat (0,N) | LigneReception (1,1) |

## 3.6. Stock et retours sous garantie

| Association | Première entité | Deuxième entité |
|---|---|---|
| Concerner un produit | Produit (0,N) | MouvementStock (1,1) |
| Enregistrer un mouvement | Utilisateur (0,N) | MouvementStock (1,1) |
| Mouvement lié à une vente | Vente (0,N) | MouvementStock (0,1) |
| Mouvement lié à une réception | ReceptionAchat (0,N) | MouvementStock (0,1) |
| Mouvement lié à un retour | RetourGarantie (0,N) | MouvementStock (0,1) |
| Concerner une ligne vendue | LigneVente (0,N) | RetourGarantie (1,1) |
| Traiter un retour | Utilisateur (0,N) | RetourGarantie (1,1) |
| Effectuer un échange | Utilisateur (0,N) | RetourGarantie (0,1) |

---

# 4. Contraintes d'intégrité principales

## 4.1. Unicité

- `Personne.Telephone` : unique et obligatoire.
- `Personne.Email` : unique lorsqu'il est renseigné.
- `Utilisateur.NomUtilisateur` : unique.
- `Role.NomRole` : unique.
- `Permission.CodePermission` : unique.
- `Parametre.CodeParametre` : unique.
- Le couple (`RoleId`, `PermissionId`) est unique dans `RolePermissions`.
- `Produit.ReferenceProduit` : unique.
- `Categorie.NomCategorie` : unique.
- `Facture.NumeroFacture` : unique.

## 4.2. Prix et quantités

- Les prix ne peuvent pas être négatifs.
- Les stocks disponibles et défectueux ne peuvent pas être négatifs.
- Les quantités des lignes de vente, d'achat, de réception, de retour et de mouvement doivent être strictement positives.
- Les montants monétaires seront stockés avec `DECIMAL(18,2)` dans SQL Server.

## 4.3. Ventes

- Une vente contient au moins une ligne.
- Une vente possède exactement un paiement et une facture.
- Le montant payé correspond au total TTC final.
- Une vente validée ne peut pas être modifiée ou supprimée.
- Une vente annulée conserve ses lignes et ses informations historiques.
- Seul un Admin ou un Gérant peut annuler une vente.
- Une fiche client est obligatoire si la vente contient un produit sous garantie ou si le total TTC après remise est supérieur ou égal à 1 000 DH.
- Un produit désactivé ou en quantité insuffisante ne peut pas être vendu.
- Le stock est revérifié dans la transaction SQL au moment de la validation.
- La vente, ses lignes, les mouvements, les stocks, le paiement et la facture sont enregistrés dans une même transaction.
- L'annulation d'une vente passe la facture à « Annulée ».
- Une vente ayant fait l'objet d'un retour sous garantie ne peut pas être annulée.
- L'annulation génère les mouvements de stock inverses.

## 4.4. Achats

- Une commande peut être reçue partiellement.
- Une commande ne peut être créée qu'auprès d'un fournisseur actif.
- Une commande ne peut plus être annulée après le début de sa réception.
- La quantité reçue cumulée ne dépasse jamais la quantité commandée.
- La clôture partielle conserve la quantité réellement reçue.
- Après clôture, aucune nouvelle réception n'est autorisée.
- `DateCloture` et `ClotureParUtilisateurId` sont renseignés lors de la clôture partielle.

## 4.5. Stock

- Chaque mouvement possède un produit et un utilisateur responsable.
- Une entrée augmente le stock.
- Une sortie diminue le stock.
- Une sortie ne peut pas rendre le stock négatif.
- La mise à jour du stock et l'enregistrement du mouvement doivent être effectués dans une transaction SQL.
- `QuantiteAvant` et `QuantiteApres` conservent l'évolution historique.

## 4.6. Retours sous garantie

- Le retour concerne une vente associée à un client identifié.
- La durée de garantie est déterminée à partir de la valeur historique de `LigneVente`.
- La quantité totale retournée ne dépasse pas la quantité vendue.
- L'échange concerne le même produit.
- Aucun remboursement ni échange partiel n'est autorisé.
- Le produit retourné entre dans le stock défectueux.
- La garantie ne doit pas être expirée à la date de la demande.
- Un produit défectueux reste enregistré jusqu'à sa réparation ou son traitement.
- Le produit de remplacement sort du stock disponible.
- Si le stock disponible est insuffisant, le retour reste en attente.

## 4.7. Remises

- Une remise est comprise entre 0 et 5 %.
- Une remise positive exige un demandeur, un approbateur autorisé et une date d'approbation.
- Les champs d'approbation sont `NULL` en l'absence de remise.
- Seul le Gérant peut approuver une remise.
- La remise est demandée par le Caissier.

## 4.8. Conservation historique

- Les prix et la durée de garantie sont conservés dans les lignes de vente.
- Le prix d'achat convenu est conservé dans les lignes d'achat.
- Les lignes de vente conservent la référence, le nom, les prix et les montants.
- Les factures conservent leur numéro, leur date et les informations du client.
- Les achats conservent le nom du fournisseur et des produits.
- Les mouvements conservent les quantités avant et après.
- Un produit utilisé dans une opération historique ne peut pas être supprimé physiquement : il doit être désactivé.

---

# 5. Règles de gestion complémentaires

## 5.1. Comptes et utilisateurs

- Après trois tentatives de connexion consécutives échouées, le compte est bloqué. Une connexion réussie remet le compteur à zéro.
- Le déblocage nécessite une intervention de l'Admin.
- Un compte désactivé est distinct d'un compte bloqué.
- Les changements d'état sont historisés.
- Les rôles utilisés ne sont pas supprimés physiquement.

## 5.2. Tarification

Prix de vente standard TTC :

`PrixAchatHT × 1,20 × (1 + TauxTVA)`, avec le taux lu dans `Parametre`

Exemple : 100 DH HT donnent 144 DH TTC.

Le Gérant peut accorder une remise maximale de 5 % sur le prix standard TTC.

## 5.3. Alertes de stock

Une alerte est déclenchée lorsque le stock disponible est strictement inférieur à 10 unités.

Un stock égal à zéro ne désactive pas automatiquement le produit.

## 5.4. Paiements

- Modes autorisés : espèces et carte.
- En espèces, le montant reçu doit être supérieur ou égal au montant à payer.
- La monnaie à rendre est calculée automatiquement et n'est pas conservée.
- Le paiement par carte est enregistré après confirmation du terminal.

## 5.5. Catégories

Une catégorie ne peut être désactivée tant qu'elle contient des produits actifs.

Les produits doivent être déplacés vers une autre catégorie ou désactivés au préalable.

---

# 6. Décisions reportées à V2

Les éléments suivants ne font pas partie du périmètre V1 :

- `AdresseIP` dans l'historique des connexions.
- Application Web avec ASP.NET Core Web API.
- Entity Framework Core.
- Interface React.
- API et architecture Web.
- Déploiement Web et fonctionnalités Cloud.

---

# 7. Points techniques à traiter lors du MLD et de l'implémentation

Les règles suivantes nécessiteront une attention particulière :

1. La spécialisation Personne–Client–Utilisateur utilise des clés primaires partagées.
2. Les clés étrangères nommées `UtilisateurId` référencent `Utilisateur(PersonneId)`.
3. Les réceptions doivent contenir uniquement des lignes appartenant au même achat.
4. Les trois références facultatives de `MouvementStock` doivent respecter l'origine du mouvement.
5. La cohérence entre `Vente.ClientId` et `Facture.ClientId` doit être garantie.
6. Les cumuls de quantités reçues et retournées nécessitent des contrôles transactionnels.
7. Les autorisations liées aux rôles doivent être vérifiées dans la logique métier.
8. Les opérations de stock doivent être atomiques.
9. Les opérations de paiement par carte nécessitent de gérer la confirmation externe du terminal.
10. Les montants de vente doivent être calculés avec des règles d'arrondi cohérentes.

---

# 8. Points à préciser

- Les règles de réparation ou de traitement des produits défectueux.
- La politique d'arrondi des montants HT, TVA et TTC.
- La confirmation du taux de TVA de 20 %.

---

# 9. État du document

Version 1.1 : MCD mis en cohérence avec les règles métier. À relire avant la transformation en MLD.