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
Le Gérant peut le désactiver afin de conserver son historique.

### RM-004 — Produit en rupture de stock
Un produit dont la quantité en stock est égale à zéro reste actif.
Son statut devient « En rupture » et il ne peut pas être vendu tant que son stock n'est pas réapprovisionné.

## 2. Gestion des catégories

### RM-005 — Nom unique d'une catégorie
Chaque catégorie doit avoir un nom unique.

### RM-006 — Protection des catégories utilisées
Une catégorie associée à des produits ne peut pas être supprimée.
Elle peut être désactivée tout en conservant son historique.

## 3. Gestion des fournisseurs

### RM-007 — Conservation des fournisseurs
Un fournisseur ne peut pas être supprimé physiquement.
Le Gérant peut uniquement le désactiver afin de conserver l'historique des achats.

### RM-008 — Désactivation conditionnelle d'un fournisseur
La désactivation d'un fournisseur est refusée s'il possède des commandes d'achat non finalisées.

## 4. Gestion du stock

### RM-009 — Traçabilité des mouvements de stock
Chaque mouvement de stock doit enregistrer :
- Le produit concerné.
- Le type de mouvement (entrée ou sortie).
- La quantité.
- La date et l'heure.
- L'utilisateur responsable.
- Le motif du mouvement.

### RM-010 — Interdiction du stock négatif
Un mouvement de sortie est refusé si la quantité demandée est supérieure au stock disponible.

### RM-011 — Calcul automatique du nouveau stock
Lors d'un mouvement manuel, le Gérant saisit une quantité à ajouter ou à retirer.
Le système calcule automatiquement la nouvelle quantité en stock.

### RM-012 — Alerte de stock faible
Le système déclenche une alerte lorsque la quantité en stock d'un produit est strictement inférieure à 10.

### RM-013 — Réception des achats
Le stock augmente uniquement après confirmation de la réception effective des produits.
En cas de réception partielle, seules les quantités réellement reçues sont ajoutées au stock.

## 5. Gestion des achats

### RM-014 — Fournisseur actif obligatoire
Une commande d'achat ne peut être créée qu'auprès d'un fournisseur actif.

### RM-015 — Réception partielle
Une commande peut être réceptionnée en plusieurs fois.
Son statut devient « Partiellement reçue » tant que toutes les quantités commandées ne sont pas réceptionnées.

### RM-016 — Création préalable du produit
Tout nouveau produit doit être enregistré dans le catalogue avant sa réception en stock.

### RM-017 — Annulation d'une commande
Une commande d'achat peut être annulée uniquement si elle n'a pas encore été réceptionnée.
Toute quantité déjà réceptionnée doit rester dans l'historique des mouvements de stock.

## 6. Gestion des ventes

### RM-018 — Vérification du stock
Une vente ne peut pas être validée si un produit est désactivé ou si sa quantité disponible est insuffisante.

### RM-019 — Mise à jour automatique du stock
La validation d'une vente entraîne automatiquement la sortie des quantités vendues du stock.

### RM-020 — Cohérence transactionnelle d'une vente
L'enregistrement d'une vente, de ses lignes et de ses mouvements de stock doit être effectué dans une seule transaction SQL.
Si une opération échoue, toutes les modifications doivent être annulées.

### RM-021 — Annulation logique d'une vente
Une vente validée ne peut jamais être supprimée physiquement.
Seul un Administrateur ou un Gérant peut l'annuler logiquement, en conservant son historique et en enregistrant les opérations inverses nécessaires.

### RM-022 — Vérification finale du stock
Le système doit vérifier à nouveau les quantités disponibles au moment exact de la validation de la vente afin d'éviter les ventes simultanées dépassant le stock disponible.

## 7. Gestion des paiements

### RM-023 — Un seul moyen de paiement
Chaque vente doit être réglée avec un seul moyen de paiement : espèces ou carte bancaire.
Les paiements mixtes ne sont pas autorisés dans la V1.

### RM-024 — Paiement en espèces
Le montant reçu doit être supérieur ou égal au montant total TTC de la vente.
Le système calcule automatiquement la monnaie à rendre.

### RM-025 — Paiement par carte bancaire
Un paiement par carte est considéré comme effectué uniquement après confirmation de sa réussite.

### RM-026 — Validation du paiement
Une vente est considérée comme payée uniquement après confirmation du paiement.

## 8. Gestion des factures et des clients

### RM-027 — Numéro de facture unique
Chaque facture doit posséder un numéro unique généré automatiquement.

### RM-028 — Association facture-vente
Chaque facture doit être associée à une seule vente.

### RM-029 — Conservation des factures
Une facture ne peut pas être supprimée physiquement.
Si la vente associée est annulée, la facture est conservée et marquée comme annulée.

### RM-030 — Informations du client
Chaque vente doit être associée à un client enregistré.
Le nom, le prénom et le numéro de téléphone sont obligatoires.
L'adresse reste facultative.

### RM-031 — Unicité du téléphone
Le numéro de téléphone d'un client doit être unique.

### RM-032 — Conservation des informations facturées
Les informations affichées sur une facture doivent rester inchangées, même si les informations du client ou du produit sont modifiées ultérieurement.

## 9. Gestion des prix et de la TVA

### RM-033 — Prix de vente TTC
Le prix de vente d'un produit est enregistré en TTC.
Le système calcule automatiquement le prix HT et le montant de la TVA.

### RM-034 — Gestion du prix de vente et bénéfice minimum
Le système calcule automatiquement un prix de vente TTC minimum garantissant un bénéfice de 5 % sur le prix d'achat HT.

Le Gérant peut fixer manuellement un prix de vente TTC supérieur à ce minimum.

Tout prix inférieur au minimum calculé est refusé par le système.

Lorsqu'un prix d'achat est modifié, le système recalcule le prix minimum et met à jour le prix de vente si celui-ci devient inférieur au nouveau minimum.

Le Gérant peut éventuellement fixer un prix de vente supérieur à ce minimum.
### RM-035 — Conservation du prix historique
Le prix appliqué à une vente doit être conservé dans les lignes de vente et ne doit pas être modifié par les changements ultérieurs du prix du produit.

## 10. Gestion des accès

### RM-036 — Respect des rôles
Chaque utilisateur ne peut accéder qu'aux fonctionnalités autorisées par son rôle.

### RM-037 — Protection des ventes
Seuls l'Administrateur et le Gérant peuvent annuler une vente validée.

### RM-038 — Protection du stock
Seul le Gérant et l'Administrateur peuvent effectuer des mouvements manuels de stock.

### RM-039 — Blocage après échecs de connexion
Après trois tentatives de connexion consécutives échouées, le compte utilisateur est bloqué jusqu'à l'intervention d'un Administrateur.

## 11. Cohérence et traçabilité des données

### RM-040 — Conservation de l'historique
Les opérations commerciales validées (ventes, achats, factures et mouvements de stock) doivent être conservées afin de garantir la traçabilité.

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