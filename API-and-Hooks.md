# API and Hooks

WooCommerce Abby Sync repose principalement sur les hooks WooCommerce et les appels API Abby.

Le plugin suit une architecture volontairement légère afin de :
- limiter les dépendances ;
- simplifier la maintenance ;
- garder une structure lisible.

---

# Philosophie technique

Le plugin ne cherche pas à :
- remplacer WooCommerce ;
- remplacer Abby ;
- créer un ERP ;
- multiplier les couches intermédiaires.

WooCommerce reste la source principale des données commerciales.

---

# Hooks WooCommerce

Le plugin écoute les changements de statut des commandes WooCommerce afin de déclencher la synchronisation.

Exemples de statuts possibles :
- processing ;
- completed.

---

# Workflow simplifié

Commande WooCommerce  
↓  
Hook WooCommerce  
↓  
Vérification synchronisation  
↓  
Création / vérification client Abby  
↓  
Création facture brouillon  
↓  
Transmission lignes produits  
↓  
Transmission TVA

---

# Données transmises

Le plugin transmet notamment :
- nom client ;
- email ;
- adresse ;
- lignes produits ;
- SKU ;
- quantités ;
- montants HT ;
- taux TVA ;
- numéro commande WooCommerce ;
- méthode de paiement.

---

# Prévention des doublons

Le plugin tente d’éviter :
- doublons clients ;
- doublons factures ;
- synchronisations multiples.

---

# Compatibilité

Compatible :
- WooCommerce récent ;
- WooCommerce HPOS ;
- WordPress récent.

---

# Architecture volontairement simple

Le plugin privilégie :
- simplicité ;
- stabilité ;
- lisibilité ;
- maintenance facile.

L’objectif est de rester :
- compréhensible ;
- extensible ;
- léger.

---

# Futures évolutions possibles

Les futures versions pourront inclure :
- logs API avancés ;
- hooks personnalisés ;
- resynchronisation ;
- dashboard ;
- extensions atelier ;
- workflows créatifs.

---

# Important

Le plugin utilise l’API Abby selon les capacités disponibles au moment du développement.

Les futures évolutions Abby peuvent nécessiter :
- adaptations ;
- mises à jour ;
- nouvelles méthodes de synchronisation.