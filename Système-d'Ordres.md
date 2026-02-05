# 📦 Système d'Ordres

Le système d'ordres de Quantum permet aux joueurs de commercer entre eux en créant des ordres d'achat et de vente sécurisés.

---

## 🎯 Concept

Plutôt que d'échanger directement, les joueurs utilisent le **Storage Global** comme intermédiaire :
1. Un acheteur crée un **Ordre d'Achat** pour un item.
2. Un vendeur consulte les ordres et vend ses items.
3. Le système transfère automatiquement les items du storage du vendeur vers l'inventaire de l'acheteur.
4. L'argent est transféré instantanément via Vault.

---

## 🛠️ Workflow de Création

### 1. Démarrer la Recherche
- Ouvrir `/storage`
- Activer le **MODE RECHERCHE** via le bouton dédié.

### 2. Sélectionner l'Item
- Cliquer sur l'item que vous souhaitez acheter dans le storage.
- Un menu de configuration s'ouvre.

### 3. Configurer l'Ordre
- **Quantité** : Définissez combien d'unités vous voulez.
- **Prix unitaire** : Définissez le prix par item.
- **Prix total** : Calculé automatiquement.

### 4. Validation
- L'argent est retiré immédiatement de votre compte (Vault).
- L'ordre est publié dans la catégorie correspondante.

---

## 💰 Workflow de Vente

### 1. Consulter les Ordres
- Utiliser la commande `/quantum orders <catégorie>`.
- Par exemple : `/quantum orders cultures`.

### 2. Vendre des Items
- Activer le **MODE VENTE** dans le menu storage.
- **Shift-click** sur un item de votre inventaire.
- Sélectionnez l'ordre auquel vous voulez vendre.
- Confirmez la transaction.

### 3. Finalisation
- Les items sont retirés de votre inventaire.
- L'argent est déposé sur votre compte.
- L'acheteur reçoit ses items (ou ils sont mis en attente).

---

## 📂 Catégories d'Ordres

Les ordres sont organisés par catégories pour faciliter la navigation :
- 🌾 **Cultures** - Blé, carottes, etc.
- ⛏️ **Minerais** - Diamants, fer, or, etc.
- 📦 **Autre** - Tout ce qui ne rentre pas ailleurs.

---

## ⚡ Fonctionnalités Avancées

### Pagination
- **21 ordres par page** (3 rangées de 7).
- Boutons **Précédent** et **Suivant** automatiques.
- Tri par date (plus récents en premier).

### Gestion des Ordres
- **Shift + Clic Gauche (Admin)** : Supprimer n'importe quel ordre.
- **Shift + Clic Droit (Propriétaire)** : Annuler son propre ordre (remboursement automatique).

---

## 📊 Historique et Statistiques

Quantum suit chaque transaction pour vous donner une visibilité complète.

### Commandes Historique
- `/quantum history` - Votre historique complet.
- `/quantum history buy` - Vos achats uniquement.
- `/quantum history sell` - Vos ventes uniquement.

### Commandes Statistiques
- `/quantum stats` - Statistiques globales.
- `/quantum stats today` - Statistiques du jour.
- `/quantum stats week` - Statistiques de la semaine.

---

## 📊 Placeholders Statistiques

Utilisables dans le scoreboard ou les menus :
- `%quantum_stats_total_buy%` - Total dépensé en achats.
- `%quantum_stats_total_sell%` - Total gagné en ventes.
- `%quantum_stats_profit%` - Profit net (Ventes - Achats).
- `%quantum_stats_orders_created%` - Nombre d'ordres créés.

---

## ⚙️ Configuration

Les catégories et paramètres sont configurables dans `orders.yml` et `config.yml`.

### Exemple de catégorie :
```yaml
categories:
  cultures:
    display_name: "&6&lCultures"
    material: WHEAT
    slot: 11
  minerais:
    display_name: "&b&lMinerais"
    material: DIAMOND
    slot: 13
```

---

## 🔒 Sécurité des Transactions

- ✅ **Anti-Dupe** - Vérification stricte des inventaires et du storage.
- ✅ **Transactions Atomiques** - Si le transfert échoue, l'argent est remboursé.
- ✅ **Support Vault** - Intégration avec tous les plugins d'économie.
- ✅ **Validation Offline** - Fonctionne même si un joueur est déconnecté.

---

## 🔗 Liens Utiles

- [[Système de Storage]] - Le coeur du système
- [[Commandes]] - Liste complète
- [[PlaceholderAPI]] - Tous les placeholders
- [[Configuration]] - Personnalisation avancée