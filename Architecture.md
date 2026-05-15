# Architecture

WooCommerce Abby Sync suit une architecture volontairement simple et légère.

Le plugin ne cherche pas à remplacer WooCommerce ni Abby.

Son rôle est de créer un pont cohérent entre :
- l’environnement commercial ;
- et l’environnement comptable.

---

# Philosophie générale

WooCommerce reste :
- la source produit ;
- la source client ;
- la source commande ;
- la source TVA ;
- la source paiement.

Abby reste :
- l’environnement comptable ;
- l’environnement de facturation ;
- le suivi administratif.

---

# Workflow général

Commande WooCommerce  
↓  
Validation commande  
↓  
Création / vérification client Abby  
↓  
Création facture brouillon Abby  
↓  
Transmission lignes produits  
↓  
Transmission TVA WooCommerce

---

# Pourquoi cette approche

De nombreuses architectures modernes reposent sur :
- Make ;
- Zapier ;
- webhooks multiples ;
- synchronisations externes ;
- automatisations complexes.

Cette approche peut devenir :
- difficile à maintenir ;
- opaque ;
- fragile ;
- coûteuse.

WooCommerce Abby Sync privilégie :
- moins d’intermédiaires ;
- moins de dépendances ;
- plus de lisibilité ;
- plus de stabilité.

---

# Gestion de la TVA

Le plugin ne recalcule jamais la TVA.

WooCommerce reste responsable :
- des règles fiscales ;
- des classes TVA ;
- des calculs ;
- des zones géographiques.

Le plugin transmet simplement :
- les montants ;
- les taux ;
- les informations de commande.

---

# Prévention des doublons

Le plugin inclut une logique simple pour éviter :
- doublons clients ;
- doublons factures ;
- créations multiples lors des changements de statut.

---

# Compatibilité HPOS

Le plugin est compatible :
- WooCommerce HPOS ;
- WordPress moderne ;
- WooCommerce récent.

---

# Philosophie technique

Le plugin reste volontairement :
- léger ;
- lisible ;
- modulaire ;
- simple à maintenir.

L’objectif n’est pas de créer un ERP complexe mais une synchronisation fiable et compréhensible.

---

# Vision future

Les futures évolutions pourront inclure :
- logs avancés ;
- outils de resynchronisation ;
- dashboard ;
- extensions atelier ;
- workflows créatifs ;
- outils agence.

Mais toujours dans une logique :
- simple ;
- cohérente ;
- stable.