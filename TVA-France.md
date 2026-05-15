# TVA France

WooCommerce Abby Sync utilise directement les taux de TVA calculés par WooCommerce.

Le plugin ne recalcule pas la fiscalité.

Cette approche permet :
- une meilleure cohérence ;
- moins d’erreurs ;
- une compatibilité complète avec WooCommerce.

---

# Principe général

WooCommerce calcule  
↓  
Le plugin transmet  
↓  
Abby comptabilise

---

# Taux compatibles

Le plugin transmet :
- 20 %
- 10 %
- 8.5 %
- 5.5 %
- 2.1 %
- 0 %

et tous les taux configurés dans WooCommerce.

---

# Configuration recommandée

## France

### Produits numériques

TVA standard : 20 %

### Œuvres originales

Selon votre statut fiscal :

TVA réduite possible

### Export hors UE

0 %

---

# Zone Euro

WooCommerce permet :
- TVA pays UE ;
- OSS ;
- règles pays spécifiques ;
- géolocalisation.

Le plugin suit les calculs WooCommerce.

---

# Hors Union Européenne

En général :

0 % TVA

selon :
- réglementation ;
- type produit ;
- statut entreprise ;
- destination.

---

# Important

Le plugin :
- ne remplace pas un comptable ;
- ne fournit pas de conseil fiscal ;
- ne modifie pas les règles WooCommerce.

---

# Recommandation

Toujours :
- tester les commandes ;
- vérifier les factures ;
- vérifier les règles fiscales locales.

---

# Classes WooCommerce

| Classe | Usage |
|---|---|
| Standard | Produits numériques |
| Œuvre originale | Art |
| Export | Hors UE |
| Taux réduit | Cas spécifiques |

---

# Philosophie

Le plugin reste volontairement léger.

La logique fiscale reste centralisée dans WooCommerce afin :
- d’éviter les conflits ;
- d’éviter les recalculs ;
- d’éviter les incohérences comptables.