# Règles métier --- POS & Inventory Management System

## 1. Gestion des produits

### RM-001 --- Référence unique d'un produit

Chaque produit doit posséder une référence unique. Le système doit
refuser la création d'un produit si sa référence existe déjà.

### RM-002 --- Nom obligatoire

Le nom d'un produit est obligatoire. Le système doit refuser
l'enregistrement si ce champ est vide.

### RM-003 --- Désactivation d'un produit

Un produit ne doit pas être supprimé physiquement. L'Administrateur ou
le Gérant peut le désactiver afin de conserver son historique.

Un produit désactivé ne peut plus être vendu, mais ses anciennes
opérations doivent rester consultables. Il peut être réactivé
ultérieurement.

Un produit ne peut être réactivé que si sa catégorie est active.

### RM-004 --- Produit en rupture de stock

Un produit dont la quantité disponible est égale à zéro reste actif. Son
statut de stock devient « En rupture » et il ne peut pas être vendu tant
que son stock disponible n'est pas réapprovisionné.

Le statut du produit (Actif/Désactivé) doit être distingué de son statut
de stock (Disponible/En rupture).

### RM-044 --- Durée de garantie d'un produit

La durée de garantie est définie dans la fiche du produit et exprimée en
mois entiers.

La durée de garantie est facultative : - Une valeur NULL signifie que le
produit ne bénéficie d'aucune garantie. - Lorsqu'une durée est
renseignée, elle doit être un nombre entier strictement positif.

L'Administrateur ou le Gérant peut définir, modifier ou supprimer la
durée de garantie d'un produit.

## 2. Gestion des catégories

### RM-005 --- Nom unique d'une catégorie

Chaque catégorie doit avoir un nom unique. Le système doit refuser la
création d'une catégorie si son nom existe déjà.

### RM-006 --- Protection des catégories utilisées

Une catégorie associée à des produits ne peut pas être supprimée
physiquement. Elle peut être désactivée tout en conservant son
historique.

Une catégorie désactivée ne peut plus être proposée lors de la création
ou de la modification d'un produit. Elle peut être réactivée
ultérieurement.

La désactivation est refusée tant que la catégorie contient des produits
actifs.

### RM-060 --- Traçabilité des catégories

Chaque création, modification, désactivation ou réactivation d'une catégorie est enregistrée avec son auteur et sa date. La désactivation exige un motif.

## 3. Gestion des fournisseurs

### RM-007 --- Conservation des fournisseurs

Un fournisseur ne peut pas être supprimé physiquement. L'Administrateur
ou le Gérant peut uniquement le désactiver afin de conserver
l'historique des achats.

Un fournisseur désactivé ne peut plus être sélectionné pour une nouvelle
commande d'achat. Il peut être réactivé ultérieurement.

### RM-008 --- Désactivation conditionnelle d'un fournisseur

La désactivation d'un fournisseur est refusée s'il possède au moins une
commande d'achat non finalisée.

Les statuts concernés sont : - En préparation. - Commandée. -
Partiellement reçue.

Les commandes réceptionnées, clôturées partiellement ou annulées ne bloquent pas la désactivation
du fournisseur.

## 4. Gestion du stock

### RM-009 --- Traçabilité des mouvements de stock

Chaque mouvement de stock doit enregistrer : - Le produit concerné. - Le
type de mouvement (entrée ou sortie). - La quantité. - La date et
l'heure. - L'utilisateur responsable. - Le motif du mouvement.

Les mouvements doivent être conservés dans l'historique et ne doivent
pas être supprimés physiquement.

### RM-010 --- Interdiction du stock négatif

Un mouvement de sortie est refusé si la quantité demandée est supérieure
au stock disponible concerné.

### RM-011 --- Calcul automatique du nouveau stock

Lors d'un mouvement manuel, l'Administrateur ou le Gérant saisit une
quantité à ajouter ou à retirer.

Le système calcule automatiquement la nouvelle quantité en stock après
vérification de la disponibilité.

### RM-012 --- Alerte de stock faible

Le système déclenche une alerte lorsque la quantité en stock disponible
d'un produit est strictement inférieure à 10.

### RM-013 --- Réception des achats

Le stock disponible augmente uniquement après confirmation de la
réception effective des produits.

En cas de réception partielle, seules les quantités réellement reçues
sont ajoutées au stock disponible.

Chaque réception doit générer les mouvements de stock correspondants.

### RM-053 --- Séparation du stock disponible et du stock défectueux

Les produits retournés sous garantie et déclarés défectueux doivent être
transférés vers un stock défectueux distinct du stock disponible à la
vente.

Un produit enregistré dans le stock défectueux ne peut pas être vendu.

Le transfert doit être enregistré dans l'historique des mouvements de
stock.

### RM-054 --- Conservation des produits défectueux

Un produit transféré vers le stock défectueux reste enregistré dans le
système jusqu'à sa réparation ou son traitement.

Il ne doit pas être supprimé physiquement au moment du retour ou de
l'échange.

Les opérations ultérieures de réparation ou de traitement devront être
tracées.

## 5. Gestion des achats

### RM-014 --- Fournisseur actif obligatoire

Une commande d'achat ne peut être créée qu'auprès d'un fournisseur
actif.

### RM-015 --- Réception partielle

Une commande peut être réceptionnée en plusieurs fois.

Son statut devient « Partiellement reçue » tant que toutes les quantités
commandées ne sont pas réceptionnées.

Lorsque toutes les quantités commandées sont réceptionnées, son statut
devient « Réceptionnée ».

### RM-016 --- Création préalable du produit

Tout nouveau produit doit être enregistré dans le catalogue avant sa
réception en stock.

### RM-017 --- Annulation d'une commande

Une commande d'achat peut être annulée uniquement si aucune quantité n'a
encore été réceptionnée.

Dès qu'une réception a commencé, la commande ne peut plus être annulée.

Toute quantité déjà réceptionnée doit rester dans l'historique des
mouvements de stock.

### RM-057 --- Clôture partielle d'une commande

Une commande partiellement reçue peut être clôturée. Son statut devient
« Clôturée partiellement ». Les quantités reçues sont conservées et
aucune nouvelle réception n'est autorisée. L'utilisateur et la date de la
clôture sont enregistrés.

## 6. Gestion des ventes

### RM-018 --- Vérification du stock

Une vente ne peut pas être validée si un produit est désactivé ou si sa
quantité disponible est insuffisante.

Un produit présent uniquement dans le stock défectueux n'est pas
considéré comme disponible à la vente.

### RM-019 --- Mise à jour automatique du stock

La validation d'une vente entraîne automatiquement la sortie des
quantités vendues du stock disponible.

Chaque sortie doit générer un mouvement de stock correspondant.

### RM-020 --- Cohérence transactionnelle d'une vente

L'enregistrement d'une vente, de ses lignes, de ses mouvements de stock,
de la mise à jour des quantités, du paiement et de la facture doit être
effectué de manière cohérente dans une transaction SQL.

Si une opération de la transaction échoue, toutes les modifications
effectuées dans cette transaction doivent être annulées.

Pour un paiement par carte, la confirmation du terminal doit être
obtenue avant l'enregistrement définitif de la transaction en base de
données. La confirmation externe du terminal ne fait pas partie de la
transaction SQL.

### RM-021 --- Annulation logique d'une vente

Une vente validée ne peut jamais être supprimée physiquement.

Seul un Administrateur ou un Gérant peut l'annuler logiquement, en
conservant son historique et en enregistrant les opérations inverses
nécessaires, notamment les mouvements de stock correspondants.

L'annulation d'une vente entraîne le remboursement intégral du client, par le même moyen de paiement. Les ventes annulées sont exclues du chiffre d'affaires et du total de caisse.

### RM-022 --- Vérification finale du stock

Le système doit vérifier à nouveau les quantités disponibles au moment
exact de la validation de la vente afin d'éviter les ventes simultanées
dépassant le stock disponible.

Cette vérification doit être effectuée de manière sécurisée dans la
transaction SQL.

### RM-045 --- Conservation de la garantie applicable à la vente

Au moment de la validation d'une vente, la durée de garantie applicable
à chaque produit vendu doit être conservée dans la ligne de vente.

Cette valeur historique ne doit pas être modifiée si la durée de
garantie de la fiche produit est modifiée ultérieurement.

Si le produit ne bénéficie d'aucune garantie au moment de la vente, la
valeur conservée dans la ligne de vente est NULL.

### RM-046 --- Association facultative d'un client à une vente

Une vente peut être réalisée avec un client enregistré ou avec un client
de passage sans création de fiche client.

L'association à un client enregistré devient obligatoire dans les
situations définies par la RM-047.

### RM-047 --- Situations nécessitant un compte client

Une fiche client enregistrée est obligatoire lorsque : - La vente
contient au moins un produit bénéficiant d'une garantie au moment de la
vente. - Le montant total TTC de la vente, après application d'une
éventuelle remise, est supérieur ou égal à 1 000 DH.

Dans les autres cas, le Caissier peut enregistrer la vente sans associer
de fiche client.

Le système doit contrôler ces conditions avant la validation de la
vente.

### RM-048 --- Autorisation des remises

Le Caissier peut demander une remise au Gérant, mais ne peut pas
l'accorder de sa propre initiative.

Toute remise doit être autorisée par le Gérant avant son application à
la vente.

La remise appliquée ne peut pas dépasser 5 % du prix de vente TTC
standard.

Le système doit conserver la remise appliquée, l'identité du Caissier
qui l'a demandée et celle du Gérant qui l'a autorisée.

## 7. Gestion des paiements

### RM-023 --- Un seul moyen de paiement

Chaque vente doit être réglée avec un seul moyen de paiement : espèces
ou carte bancaire.

Les paiements mixtes ne sont pas autorisés dans la V1.

### RM-024 --- Paiement en espèces

Le montant reçu doit être supérieur ou égal au montant total TTC de la
vente.

Le système calcule automatiquement la monnaie à rendre.

### RM-025 --- Paiement par carte bancaire

Un paiement par carte est considéré comme effectué uniquement après
confirmation de sa réussite par le terminal de paiement.

En cas d'échec ou d'absence de confirmation, le paiement ne doit pas
être considéré comme effectué.

### RM-026 --- Validation du paiement

Une vente est considérée comme payée uniquement après confirmation du
paiement.

Le paiement doit être enregistré avec son moyen de paiement, son
montant, sa date et l'utilisateur responsable.

## 8. Gestion des factures et des clients

### RM-027 --- Numéro de facture unique

Chaque facture doit posséder un numéro unique généré automatiquement.

### RM-028 --- Association facture-vente

Chaque facture doit être associée à une seule vente.

Une vente ne doit pas être associée à plusieurs factures dans la V1.

### RM-029 --- Conservation des factures

Une facture ne peut pas être supprimée physiquement.

Si la vente associée est annulée, la facture est conservée et marquée
comme annulée.

### RM-030 --- Informations du client enregistré

Lorsqu'une fiche client est créée, le nom, le prénom et le numéro de
téléphone sont obligatoires.

L'adresse reste facultative.

Une vente à un client de passage peut ne contenir aucune association à
une fiche client, sous réserve du respect de la RM-047.

### RM-031 --- Unicité du téléphone

Le numéro de téléphone d'un client enregistré doit être unique.

Le système doit refuser l'enregistrement d'un client si ce numéro est
déjà associé à un autre client.

### RM-032 --- Conservation des informations facturées

Les informations affichées sur une facture doivent rester inchangées,
même si les informations du client ou du produit sont modifiées
ultérieurement.

Les informations historiques nécessaires à la facture doivent donc être
conservées au moment de la vente.

### RM-055 --- Recherche d'une vente pour un retour sous garantie

Pour traiter un retour sous garantie, le Gérant ou l'Administrateur doit
pouvoir retrouver la vente à partir du compte client enregistré.

Le numéro de facture peut faciliter la recherche, mais sa présentation
par le client n'est pas obligatoire si la vente peut être retrouvée dans
le système à partir de son compte client.

Le système doit permettre de vérifier que le produit retourné figure
bien dans la vente retrouvée.

## 9. Gestion des prix et de la TVA

### RM-033 --- Calcul automatique du prix de vente TTC

Le prix d'achat d'un produit est enregistré en HT.

Le système calcule automatiquement le prix de vente standard selon les
règles suivantes :

-   Une majoration de 20 % est appliquée au prix d'achat HT.
-   La TVA est ensuite ajoutée au prix de vente HT.
-   Le taux de TVA initial utilisé dans la V1 est de 20 %, sous réserve
    de confirmation de sa conformité à la réglementation applicable.

Formules :

Prix de vente HT standard = Prix d'achat HT × 1,20

Prix de vente TTC standard = Prix de vente HT standard × 1,20

### RM-034 --- Politique de prix et remise maximale

Le système calcule automatiquement le prix de vente TTC standard à
partir du prix d'achat HT, selon la majoration de 20 % et le taux de TVA
défini dans la RM-033.

Une remise peut être accordée sur le prix de vente TTC standard
uniquement après autorisation du Gérant, conformément à la RM-048.

La remise ne peut pas dépasser 5 % du prix de vente TTC standard.

Le prix de vente après remise ne peut donc pas être inférieur à 95 % du
prix de vente TTC standard.

Exemple :

Pour un produit dont le prix d'achat est de 100 DH HT : - Prix de vente
HT standard : 120 DH. - TVA à 20 % : 24 DH. - Prix de vente TTC standard
: 144 DH. - Remise maximale de 5 % : 7,20 DH. - Prix TTC après remise
maximale : 136,80 DH.

Lorsqu'un prix d'achat est modifié, le système doit recalculer
automatiquement le prix de vente TTC standard selon cette politique.

### RM-035 --- Conservation du prix historique

Le prix appliqué à une vente doit être conservé dans les lignes de vente
et ne doit pas être modifié par les changements ultérieurs du prix du
produit.

Les montants HT, TVA, TTC et les éventuelles remises appliquées doivent
également être conservés dans les informations historiques de la vente.

## 10. Gestion des retours sous garantie

### RM-049 --- Conditions d'éligibilité d'un retour sous garantie

Un retour dans le cadre de la procédure de garantie est accepté
uniquement si : - Le client possède un compte enregistré. - La vente
d'origine a été retrouvée dans le système. - Le produit retourné figure
dans les lignes de cette vente. - Le produit bénéficiait d'une garantie
au moment de la vente. - La période de garantie n'est pas expirée à la
date de la demande de retour.

La date de fin de garantie est calculée à partir de la date d'achat et
de la durée de garantie conservée dans la ligne de vente.

Si la durée de garantie conservée est NULL, le produit ne bénéficie pas
de la garantie prévue par cette procédure.

### RM-050 --- Autorisation d'un retour sous garantie

Seul le Gérant ou l'Administrateur peut autoriser un retour sous
garantie.

Le système doit conserver l'identité de l'utilisateur qui a autorisé le
retour, la date, le produit concerné et le motif communiqué.

### RM-051 --- Échange du même produit uniquement

Un retour accepté dans le cadre de la garantie donne lieu à un échange
du même produit uniquement.

Aucun remboursement n'est effectué dans le cadre de cette procédure.

Le nouvel exemplaire remis au client doit correspondre au même produit
que celui retourné.

### RM-052 --- Échange en attente de réapprovisionnement

Si aucun exemplaire identique n'est disponible dans le stock disponible,
la demande d'échange reste en attente de réapprovisionnement.

Après réception d'un nouvel exemplaire identique, l'échange peut être
effectué.

La demande doit conserver son état afin que son suivi soit possible.

### RM-056 --- Entrée du produit retourné dans le stock défectueux

Lorsqu'un produit est retourné et accepté dans le cadre de la garantie,
il entre dans le stock défectueux. Il a déjà été sorti du stock
disponible lors de la vente. Il ne peut pas être vendu tant qu'il est
dans le stock défectueux.

L'exemplaire de remplacement sort du stock disponible au moment de
l'échange.

Chacune de ces deux opérations génère un mouvement de stock traçable.

### RM-058 --- Annulation après un retour sous garantie

Une vente ayant fait l'objet d'un retour sous garantie ne peut pas être
annulée.

### RM-059 --- Quantité retournée

La quantité totale retournée pour une ligne de vente ne dépasse pas la
quantité vendue.

## 11. Gestion des accès

### RM-036 --- Respect des rôles

Chaque utilisateur ne peut accéder qu'aux fonctionnalités autorisées par
son rôle.

Les rôles de la V1 sont : - Administrateur. - Gérant. - Caissier.

Le système doit empêcher l'exécution des opérations non autorisées.

### RM-037 --- Protection des ventes

Seuls l'Administrateur et le Gérant peuvent annuler une vente validée.

### RM-038 --- Protection du stock

Seul l'Administrateur et le Gérant peuvent effectuer des mouvements
manuels de stock.

Le Caissier peut uniquement consulter les quantités et les statuts de
stock.

### RM-039 --- Blocage après échecs de connexion

Après trois tentatives de connexion consécutives échouées, le compte
utilisateur est bloqué jusqu'à l'intervention d'un Administrateur.

## 12. Cohérence et traçabilité des données

### RM-040 --- Conservation de l'historique

Les opérations commerciales validées (ventes, achats, factures, retours
et mouvements de stock) doivent être conservées afin de garantir la
traçabilité.

Elles ne doivent pas être supprimées physiquement.

### RM-041 --- Protection des opérations historiques

Les modifications ultérieures des produits, fournisseurs ou clients ne
doivent pas altérer les informations historiques des transactions déjà
enregistrées.

### RM-042 --- Cohérence des quantités

La quantité en stock disponible ne peut jamais être négative, quelles
que soient les opérations effectuées.

### RM-043 --- Identification des opérations

Toute opération sensible doit permettre d'identifier l'utilisateur
responsable ainsi que la date et l'heure de son exécution.

## 13. Hypothèses et points à préciser

-   Le taux de TVA de 20 % est utilisé comme hypothèse initiale pour la
    V1. Il devra être confirmé selon la réglementation fiscale
    applicable.
-   Les montants sont arrondis à 2 décimales à chaque ligne (MidpointRounding.AwayFromZero) : MontantRemiseTTC puis MontantTTC, ensuite MontantHT = MontantTTC ÷ (1 + TauxTVA), et MontantTVA = MontantTTC − MontantHT. Les totaux sont la somme des lignes.
-   Les règles détaillées de réparation ou de traitement final des
    produits défectueux seront précisées avant le développement de cette
    fonctionnalité.
-   La procédure décrite ici concerne les retours sous garantie. Les
    éventuels retours hors garantie ne sont pas définis dans cette
    version.