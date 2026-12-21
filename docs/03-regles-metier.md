# Règles métier — POS & Inventory Management System

## 1. Gestion des produits

### RM-001 — Référence unique d'un produit
Chaque produit doit posséder une référence unique.
Le système doit refuser la création d'un produit si sa référence existe déjà.

### RM-002 — Nom obligatoire
Le nom d'un produit est obligatoire.
Le système doit refuser l'enregistrement si ce champ est vide.

### RM-003 — Désactivation d'un produit
Un produit ne doit pas être supprimé physiquement.
L'Administrateur ou le Gérant peut le désactiver afin de conserver son historique.

Un produit désactivé ne peut plus être vendu, mais ses anciennes opérations doivent rester consultables. Il peut être réactivé ultérieurement.

### RM-004 — Produit en rupture de stock
Un produit dont la quantité en stock est égale à zéro reste actif.
Son statut de stock devient « En rupture » et il ne peut pas être vendu tant que son stock n'est pas réapprovisionné.

Le statut du produit (Actif/Désactivé) doit être distingué de son statut de stock (Disponible/En rupture).

## 2. Gestion des catégories

### RM-005 — Nom unique d'une catégorie
Chaque catégorie doit avoir un nom unique.
Le système doit refuser la création d'une catégorie si son nom existe déjà.

### RM-006 — Protection des catégories utilisées
Une catégorie associée à des produits ne peut pas être supprimée physiquement.
Elle peut être désactivée tout en conservant son historique.

Une catégorie désactivée ne peut plus être proposée lors de la création ou de la modification d'un produit. Elle peut être réactivée ultérieurement.

## 3. Gestion des fournisseurs

### RM-007 — Conservation des fournisseurs
Un fournisseur ne peut pas être supprimé physiquement.
L'Administrateur ou le Gérant peut uniquement le désactiver afin de conserver l'historique des achats.

Un fournisseur désactivé ne peut plus être sélectionné pour une nouvelle commande d'achat. Il peut être réactivé ultérieurement.

### RM-008 — Désactivation conditionnelle d'un fournisseur
La désactivation d'un fournisseur est refusée s'il possède au moins une commande d'achat non finalisée.

Les statuts concernés sont :
- En préparation.
- Commandée.
- Partiellement reçue.

Les commandes réceptionnées ou annulées ne bloquent pas la désactivation du fournisseur.

## 4. Gestion du stock

### RM-009 — Traçabilité des mouvements de stock
Chaque mouvement de stock doit enregistrer :
- Le produit concerné.
- Le type de mouvement (entrée ou sortie).
- La quantité.
- La date et l'heure.
- L'utilisateur responsable.
- Le motif du mouvement.

Les mouvements doivent être conservés dans l'historique et ne doivent pas être supprimés physiquement.

### RM-010 — Interdiction du stock négatif
Un mouvement de sortie est refusé si la quantité demandée est supérieure au stock disponible.

### RM-011 — Calcul automatique du nouveau stock
Lors d'un mouvement manuel, l'Administrateur ou le Gérant saisit une quantité à ajouter ou à retirer.

Le système calcule automatiquement la nouvelle quantité en stock après vérification de la disponibilité.

### RM-012 — Alerte de stock faible
Le système déclenche une alerte lorsque la quantité en stock d'un produit est strictement inférieure à 10.

### RM-013 — Réception des achats
Le stock augmente uniquement après confirmation de la réception effective des produits.

En cas de réception partielle, seules les quantités réellement reçues sont ajoutées au stock.

Chaque réception doit générer les mouvements de stock correspondants.

## 5. Gestion des achats

### RM-014 — Fournisseur actif obligatoire
Une commande d'achat ne peut être créée qu'auprès d'un fournisseur actif.

### RM-015 — Réception partielle
Une commande peut être réceptionnée en plusieurs fois.

Son statut devient « Partiellement reçue » tant que toutes les quantités commandées ne sont pas réceptionnées.

Lorsque toutes les quantités commandées sont réceptionnées, son statut devient « Réceptionnée ».

### RM-016 — Création préalable du produit
Tout nouveau produit doit être enregistré dans le catalogue avant sa réception en stock.

### RM-017 — Annulation d'une commande
Une commande d'achat peut être annulée uniquement si aucune quantité n'a encore été réceptionnée.

Dès qu'une réception a commencé, la commande ne peut plus être annulée.

Toute quantité déjà réceptionnée doit rester dans l'historique des mouvements de stock.

## 6. Gestion des ventes

### RM-018 — Vérification du stock
Une vente ne peut pas être validée si un produit est désactivé ou si sa quantité disponible est insuffisante.

### RM-019 — Mise à jour automatique du stock
La validation d'une vente entraîne automatiquement la sortie des quantités vendues du stock.

Chaque sortie doit générer un mouvement de stock correspondant.

### RM-020 — Cohérence transactionnelle d'une vente
L'enregistrement d'une vente, de ses lignes, de ses mouvements de stock, de la mise à jour des quantités, du paiement et de la facture doit être effectué de manière cohérente dans une transaction SQL.

Si une opération de la transaction échoue, toutes les modifications effectuées dans cette transaction doivent être annulées.

Pour un paiement par carte, la confirmation du terminal doit être obtenue avant l'enregistrement définitif de la transaction en base de données. La confirmation externe du terminal ne fait pas partie de la transaction SQL.

### RM-021 — Annulation logique d'une vente
Une vente validée ne peut jamais être supprimée physiquement.

Seul un Administrateur ou un Gérant peut l'annuler logiquement, en conservant son historique et en enregistrant les opérations inverses nécessaires, notamment les mouvements de stock correspondants.

### RM-022 — Vérification finale du stock
Le système doit vérifier à nouveau les quantités disponibles au moment exact de la validation de la vente afin d'éviter les ventes simultanées dépassant le stock disponible.

Cette vérification doit être effectuée de manière sécurisée dans la transaction SQL.

## 7. Gestion des paiements

### RM-023 — Un seul moyen de paiement
Chaque vente doit être réglée avec un seul moyen de paiement : espèces ou carte bancaire.

Les paiements mixtes ne sont pas autorisés dans la V1.

### RM-024 — Paiement en espèces
Le montant reçu doit être supérieur ou égal au montant total TTC de la vente.

Le système calcule automatiquement la monnaie à rendre.

### RM-025 — Paiement par carte bancaire
Un paiement par carte est considéré comme effectué uniquement après confirmation de sa réussite par le terminal de paiement.

En cas d'échec ou d'absence de confirmation, le paiement ne doit pas être considéré comme effectué.

### RM-026 — Validation du paiement
Une vente est considérée comme payée uniquement après confirmation du paiement.

Le paiement doit être enregistré avec son moyen de paiement, son montant, sa date et l'utilisateur responsable.

## 8. Gestion des factures et des clients

### RM-027 — Numéro de facture unique
Chaque facture doit posséder un numéro unique généré automatiquement.

### RM-028 — Association facture-vente
Chaque facture doit être associée à une seule vente.

Une vente ne doit pas être associée à plusieurs factures dans la V1.

### RM-029 — Conservation des factures
Une facture ne peut pas être supprimée physiquement.

Si la vente associée est annulée, la facture est conservée et marquée comme annulée.

### RM-030 — Informations du client
Chaque vente doit être associée à un client enregistré.

Le nom, le prénom et le numéro de téléphone sont obligatoires.
L'adresse reste facultative.

### RM-031 — Unicité du téléphone
Le numéro de téléphone d'un client doit être unique.

Le système doit refuser l'enregistrement d'un client si ce numéro est déjà associé à un autre client.

### RM-032 — Conservation des informations facturées
Les informations affichées sur une facture doivent rester inchangées, même si les informations du client ou du produit sont modifiées ultérieurement.

Les informations historiques nécessaires à la facture doivent donc être conservées au moment de la vente.

## 9. Gestion des prix et de la TVA

### RM-033 — Calcul automatique du prix de vente TTC
Le prix d'achat d'un produit est enregistré en HT.

Le système calcule automatiquement le prix de vente standard selon les règles suivantes :

- Une majoration de 20 % est appliquée au prix d'achat HT.
- La TVA est ensuite ajoutée au prix de vente HT.
- Le taux de TVA initial utilisé dans la V1 est de 20 %, sous réserve de confirmation de sa conformité à la réglementation applicable.

Formules :

Prix de vente HT standard = Prix d'achat HT × 1,20

Prix de vente TTC standard = Prix de vente HT standard × 1,20

### RM-034 — Politique de prix et remise maximale
Le système calcule automatiquement le prix de vente TTC standard à partir du prix d'achat HT, selon la majoration de 20 % et le taux de TVA défini dans la RM-033.

Le Gérant peut accorder une remise sur le prix de vente TTC standard, dans la limite de 5 %.

Toute remise supérieure à 5 % doit être refusée par le système.

Le prix de vente après remise ne peut donc pas être inférieur à 95 % du prix de vente TTC standard.

Exemple :

Pour un produit dont le prix d'achat est de 100 DH HT :
- Prix de vente HT standard : 120 DH.
- TVA à 20 % : 24 DH.
- Prix de vente TTC standard : 144 DH.
- Remise maximale de 5 % : 7,20 DH.
- Prix TTC après remise maximale : 136,80 DH.

Lorsqu'un prix d'achat est modifié, le système doit recalculer automatiquement le prix de vente TTC standard selon cette politique.

### RM-035 — Conservation du prix historique
Le prix appliqué à une vente doit être conservé dans les lignes de vente et ne doit pas être modifié par les changements ultérieurs du prix du produit.

Les montants HT, TVA, TTC et les éventuelles remises appliquées doivent également être conservés dans les informations historiques de la vente.

## 10. Gestion des accès

### RM-036 — Respect des rôles
Chaque utilisateur ne peut accéder qu'aux fonctionnalités autorisées par son rôle.

Les rôles de la V1 sont :
- Administrateur.
- Gérant.
- Caissier.

Le système doit empêcher l'exécution des opérations non autorisées.

### RM-037 — Protection des ventes
Seuls l'Administrateur et le Gérant peuvent annuler une vente validée.

### RM-038 — Protection du stock
Seul l'Administrateur et le Gérant peuvent effectuer des mouvements manuels de stock.

Le Caissier peut uniquement consulter les quantités et les statuts de stock.

### RM-039 — Blocage après échecs de connexion
Après trois tentatives de connexion consécutives échouées, le compte utilisateur est bloqué jusqu'à l'intervention d'un Administrateur.

## 11. Cohérence et traçabilité des données

### RM-040 — Conservation de l'historique
Les opérations commerciales validées (ventes, achats, factures et mouvements de stock) doivent être conservées afin de garantir la traçabilité.

Elles ne doivent pas être supprimées physiquement.

### RM-041 — Protection des opérations historiques
Les modifications ultérieures des produits, fournisseurs ou clients ne doivent pas altérer les informations historiques des transactions déjà enregistrées.

### RM-042 — Cohérence des quantités
La quantité en stock ne peut jamais être négative, quelles que soient les opérations effectuées.

### RM-043 — Identification des opérations
Toute opération sensible doit permettre d'identifier l'utilisateur responsable ainsi que la date et l'heure de son exécution.

## 12. Hypothèses à confirmer

- Le taux de TVA de 20 % est utilisé comme hypothèse initiale pour la V1. Il devra être confirmé selon la réglementation fiscale applicable.
- La politique d'arrondi des montants HT, TVA et TTC sera définie lors de la conception de la base de données.
- La procédure de traitement des retours de produits sera précisée avant le développement du module des ventes.
- Le traitement du reliquat d'une commande partiellement réceptionnée sera défini avant le développement du module des achats.