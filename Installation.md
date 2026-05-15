**# Prérequis**

Avant d’installer WooCommerce Abby Sync, assurez-vous d’avoir :

* WordPress installé ;
* WooCommerce installé et configuré ;
* un compte Abby actif ;
* une clé API Abby valide.

**# Installation du plugin**
## 1. Télécharger le plugin [woocommerce-abby-sync](https://github.com/eimablank/woocommerce-abby-sync)

Téléchargez le fichier ZIP officiel depuis :

GitHub
ou [sandrinegermain.com](https://sandrinegermain.com)

## 2. Installer dans WordPress

Dans l’administration WordPress :

Extensions → Ajouter → Téléverser une extension

Sélectionnez le fichier ZIP puis cliquez sur :

Installer maintenant

## Ensuite :

Activer
Configuration Abby

## Après activation :

WooCommerce → Abby Sync
Ajouter la clé API Abby

## Dans l’onglet :

Réglages

Ajoutez votre clé API Abby puis sauvegardez.

## Tester la connexion

Cliquez sur :

Tester la connexion Abby

Le plugin vérifie alors :

* la validité de la clé ;
* l’accès API ;
* la communication avec Abby.

**# Configuration WooCommerce**
## Taxes

Le plugin utilise directement les taxes calculées par WooCommerce.

WooCommerce reste la source fiscale principale.

## Configurer :

WooCommerce → Réglages → TVA

## Statuts de commandes

Le plugin déclenche la synchronisation lors du changement de statut WooCommerce configuré dans le plugin.

Exemple :

Processing
Completed

## Compatibilité HPOS

WooCommerce Abby Sync est compatible :

WooCommerce HPOS

Pour vérifier :

WooCommerce → Réglages → Avancé → Fonctionnalités
Vérification finale

Effectuez une commande test WooCommerce.

Le plugin doit :

* créer le client Abby ;
* créer une facture brouillon ;
* transmettre les lignes produits ;
* transmettre la TVA.

**# Conseils**
## Recommandé
* garder WooCommerce comme source produit ;
* laisser WooCommerce gérer les taxes ;
* utiliser des classes TVA propres ;
* éviter les automatisations multiples externes.

**# Support**

Support officiel :
[https://sandrinegermain.com](https://sandrinegermain.com)