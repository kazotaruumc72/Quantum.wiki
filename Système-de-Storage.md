# 💾 Système de Storage

Le système de stockage virtuel de Quantum permet aux joueurs de stocker une quantité **illimitée** d'items avec un contrôle total par les administrateurs.

---

## 🎯 Vue d'ensemble

Le storage fonctionne avec une architecture à **3 niveaux d'accès** :

### 👥 **Joueurs** (Lecture seule)
- ✅ Visualisent le contenu
- ✅ Recherchent et filtrent les items
- ✅ Utilisent les placeholders
- ❌ Ne peuvent PAS déposer ou retirer directement

### 🔑 **Admins** (`quantum.admin`)
- ✅ Accès complet via GUI interactif
- ✅ Dépôt/retrait par drag & drop
- ✅ Gestion via commandes

### 🖥️ **Console**
- ✅ Contrôle total avec ciblage joueur
- ✅ Automatisation possible

---

## 📝 Commandes

### Joueurs

```bash
/storage  # Ouvrir le GUI de visualisation
/store    # Alias
/st       # Alias court
```

### Admins

#### Transfer (Ajouter au storage)

```bash
# Pour soi-même
/qstorage transfer hand              # Item dans la main
/qstorage transfer hand 32           # 32 items de la main
/qstorage transfer all               # Tout l'inventaire

# Items spécifiques
/qstorage transfer diamond 64               # Auto-détection
/qstorage transfer minecraft:diamond 64     # Item vanilla
/qstorage transfer nexo:custom_sword 10     # Item Nexo
```

#### Remove (Retirer du storage)

```bash
/qstorage remove diamond 32
/qstorage remove minecraft:iron_ingot 64
/qstorage remove nexo:ruby 10
```

### Console

```bash
# Ajouter pour un joueur
qstorage transfer minecraft:diamond 64 Notch
qstorage transfer nexo:ruby 10 Steve

# Retirer pour un joueur
qstorage remove minecraft:diamond 32 Notch
qstorage remove nexo:custom_item 5 Steve
```

---

## 🎮 3 Modes du Storage

### 👁️ MODE VIEW (Par défaut)

**Description :**
- Affiche le contenu du storage
- Lecture seule pour joueurs
- Gestion complète pour admins

**Actions Joueurs :**
- Visualiser les items
- Utiliser la recherche et les filtres
- Consulter les quantités

**Actions Admins :**
- ✅ **Drag & drop** : Déposer des items
- ✅ **Clic gauche** : Retirer 1 stack (64 max)
- ✅ **Clic droit** : Retirer 1 item
- ✅ **Shift + Clic** : Retirer TOUT
- ✅ **Shift-click depuis inventaire** : Déposer dans le storage

---

### 🔍 MODE RECHERCHE

**Description :**
- Créer des ordres d'achat depuis le storage
- Cliquer sur un item pour configurer un ordre

**Workflow :**
1. Activer le mode RECHERCHE
2. Cliquer sur l'item désiré
3. Configurer prix et quantité
4. L'argent est retiré immédiatement
5. L'ordre est publié dans la catégorie appropriée

---

### 💰 MODE VENTE

**Description :**
- Vendre des items de son inventaire aux ordres existants
- Shift-click pour sélectionner un ordre

**Workflow :**
1. Activer le mode VENTE
2. Shift-click sur un item de votre inventaire
3. Sélectionner l'ordre ciblé
4. Confirmer la transaction
5. Items transférés, argent reçu automatiquement

---

## 🔍 Recherche et Filtres

### Recherche par Nom

1. Ouvrir `/storage`
2. Cliquer sur le bouton **🔍 RECHERCHE**
3. Taper le nom de l'item dans le chat
4. Résultats instantanés

**Exemple :**
```
Recherche : "diamond"
Résultats : Diamond, Diamond Sword, Diamond Pickaxe, etc.
```

### Filtre par Type

Bouton **FILTRE TYPE** :
- 🌐 **Tous** - Afficher tous les items
- 🔷 **Nexo uniquement** - Items custom Nexo seulement
- 🟦 **Minecraft uniquement** - Items vanilla seulement

### Tri des Items

Bouton **TRI** :
- 🕒 **Récent** - Ordre d'ajout (par défaut)
- 🔽 **Quantité (↓)** - Plus grande quantité d'abord
- 🔼 **Quantité (↑)** - Plus petite quantité d'abord
- 🔤 **Alphabétique** - Ordre A-Z

### Réinitialiser

Bouton **↻ RÉINITIALISER** - Efface tous les filtres actifs

---

## 📊 PlaceholderAPI

### Items Nexo
```
%quantum_amt_nexo-<item_id>%
```

**Exemples :**
```
%quantum_amt_nexo-custom_sword%
%quantum_amt_nexo-ruby%
%quantum_amt_nexo-magic_wand%
```

### Items Minecraft
```
%quantum_amt_minecraft-<material>%
```

**Exemples :**
```
%quantum_amt_minecraft-diamond%
%quantum_amt_minecraft-iron_ingot%
%quantum_amt_minecraft-gold_block%
```

### Auto-détection
```
%quantum_amt_<item>%
```

Cherche d'abord dans Nexo, puis Minecraft.

### Statistiques Storage
```
%quantum_storage_items%        # Nombre d'items différents
%quantum_storage_total%        # Quantité totale d'items
```

---

## 🔧 Syntaxe des Items

Quantum utilise une **syntaxe explicite** pour éviter les conflits :

| Type | Syntaxe | Exemple |
|------|---------|--------|
| **Nexo** | `nexo:<id>` | `nexo:custom_sword` |
| **Minecraft** | `minecraft:<material>` | `minecraft:diamond` |
| **Auto** | `<nom>` | `diamond` (cherche Nexo puis Minecraft) |

---

## ⚡ Pagination

- **28 items par page** affichés
- Boutons de navigation automatiques
- Indicateur "Page X/Y"
- Navigation fluide entre les pages

---

## 💾 Base de Données

Le storage est sauvegardé dans la base de données configurée :
- 📦 **SQLite** (par défaut) - Fichier local
- 🔧 **MySQL** - Base de données externe

**Configuration dans `config.yml` :**
```yaml
database:
  type: sqlite  # ou mysql
  host: localhost
  port: 3306
  database: quantum
  username: root
  password: ''
```

---

## ⚙️ Cas d'Usage

### Pour les Joueurs
- 👁️ Consulter le storage global du serveur
- 🔍 Rechercher des items spécifiques
- 📊 Voir les quantités disponibles via placeholders
- 💰 Créer des ordres d'achat
- 🛠️ Vendre des items aux ordres

### Pour les Admins
- 📦 Gérer le stock central du serveur
- 🎯 Récompenser les joueurs via commandes
- 🛡️ Contrôler l'économie
- 🔄 Automatiser avec la console

### Pour les Systèmes
- 🤖 Quêtes avec récompenses automatiques
- 🏪 Shops connectés au storage
- 🎯 Events avec attribution d'items
- 📈 Systèmes d'économie avancés

---

## 🔒 Sécurité

- ✅ **GUI Read-Only** - Joueurs ne peuvent pas modifier
- ✅ **Permissions strictes** - Seuls les admins gèrent
- ✅ **Validation des items** - Vérification automatique
- ✅ **Logging** - Toutes les actions sont enregistrées
- ✅ **Transactions sécurisées** - Rollback en cas d'erreur

---

## 🐛 Troubleshooting

### Les items ne s'affichent pas
- Vérifiez que Nexo est bien installé (pour items custom)
- Vérifiez la syntaxe : `nexo:id` ou `minecraft:material`
- Consultez les logs pour les erreurs

### Impossible de déposer des items
- Vérifiez que vous avez la permission `quantum.admin`
- Vérifiez que vous êtes en MODE VIEW (pas RECHERCHE ou VENTE)

### Placeholders ne fonctionnent pas
- Vérifiez que PlaceholderAPI est installé
- Exécutez `/papi reload`
- Testez avec `/papi parse <joueur> %quantum_amt_diamond%`

---

## 🔗 Liens Utiles

- [[Système d'Ordres]] - Trading entre joueurs
- [[Commandes]] - Liste complète
- [[PlaceholderAPI]] - Tous les placeholders
- [[Configuration]] - Paramètres avancés