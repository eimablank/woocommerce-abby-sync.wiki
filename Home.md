**# WooCommerce Abby Sync Wiki**

Bienvenue dans la documentation officielle de WooCommerce Abby Sync.

WooCommerce Abby Sync est une extension WordPress conçue pour synchroniser automatiquement les commandes WooCommerce avec Abby afin de simplifier les workflows comptables, la gestion de la TVA française et la création de factures brouillon.

Le projet est né d’un besoin réel : créer une architecture légère, stable et cohérente entre WooCommerce et Abby sans dépendre de plateformes d’automatisation complexes ou d’infrastructures externes de type Zapier ou Make.

**# Philosophie du plugin**

Le plugin suit une logique simple :

WooCommerce = environnement commercial
Abby = environnement comptable

WooCommerce reste la source principale pour :

* les produits ;
* les prix ;
* les clients ;
* les commandes ;
* les paiements ;
* les calculs de TVA.

Abby reçoit ensuite les informations nécessaires à la création des factures brouillon et au suivi comptable.

Cette approche permet :

* une meilleure cohérence des données ;
* une architecture plus légère ;
* moins de risques de doublons ;
* moins de dépendances externes ;
* une maintenance simplifiée.
* Fonctionnalités principales
* Synchronisation WooCommerce → Abby

Le plugin permet :

* la création automatique des clients Abby ;
* la création automatique des factures brouillon ;
* la transmission des lignes produits ;
* la transmission des montants HT ;
* la transmission des taux de TVA WooCommerce.
* Gestion de la TVA WooCommerce

Le plugin transmet directement les taux calculés par WooCommerce :

* 20 %
* 10 %
* 8.5 %
* 5.5 %
* 2.1 %
* 0 %

WooCommerce reste entièrement responsable du calcul fiscal.

**# Prévention des doublons**

Le plugin inclut une logique de prévention des :

* doublons clients ;
* doublons factures ;
* créations multiples lors des changements de statut WooCommerce.
* Compatible WooCommerce HPOS

**# Compatible avec :**

* WooCommerce HPOS (High Performance Order Storage)
* WordPress moderne
* WooCommerce récent

**# Pourquoi ce plugin existe**

De nombreuses solutions de synchronisation comptable reposent sur :

* Zapier ;
* Make ;
* automatisations externes ;
* scénarios complexes ;
* dépendances multiples.

WooCommerce Abby Sync adopte une approche volontairement plus simple :

* moins d’intermédiaires ;
* moins de complexité ;
* plus de lisibilité ;
* plus de stabilité.

Le plugin a été pensé pour :

* indépendants ;
* artistes ;
* designers ;
* artisans ;
* petites structures ;
* boutiques WooCommerce françaises.

**# Origine du projet**

Le plugin a été développé par Sandrine GERMAIN, architecte, designer et développeuse web française explorant les liens entre :

* architecture numérique ;
* workflows ;
* WooCommerce ;
* design système ;
* automatisation légère ;
* développement assisté par IA.

Le projet s’inscrit dans une réflexion plus large autour des environnements créatifs, des systèmes atelier et des architectures numériques cohérentes.

**# Liens officiels**
### Site officiel

[https://sandrinegermain.com](https://sandrinegermain.com)

**# GitHub**

https://github.com/[VOTRE-USERNAME]/woocommerce-abby-sync

**# Documentation**
### Installation

Voir :

* Wiki → Installation
* Configuration TVA France

Voir :

* Wiki → TVA France
* Dépannage

Voir :

* Wiki → Troubleshooting
* Roadmap

**# V1.0.0**
Synchronisation WooCommerce → Abby
Création clients
Création factures brouillon
Transmission TVA WooCommerce
Compatibilité HPOS

**# V1.1.0**
Logs avancés
Outils de resynchronisation
Interface diagnostic

**# V2.0.0**
Dashboard
Outils agence
Extensions atelier / workflows créatifs
Support

Les releases officielles, le support et les versions stables sont disponibles sur :

[https://sandrinegermain.com](https://sandrinegermain.com)
