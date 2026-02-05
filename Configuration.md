# ⚙️ Configuration

Quantum est hautement configurable via ses différents fichiers YAML. Chaque aspect du plugin peut être adapté à vos besoins.

---

## 📂 Structure des Fichiers

```text
plugins/Quantum/
├── config.yml              # Configuration principale
├── messages.yml            # Traductions et messages
├── storage.yml             # Paramètres du storage
├── orders.yml              # Catégories et prix des ordres
├── towers.yml              # Configuration des tours et étages
├── menus/                  # Dossier des GUIs personnalisés
│   ├── main_storage.yml
│   ├── order_category.yml
│   └── confirmation.yml
└── data/                   # Données locales (SQLite)
```

---

## 🛠️ Fichier `config.yml`

```yaml
# Configuration de la base de données
database:
  type: sqlite  # mysql ou sqlite
  host: localhost
  port: 3306
  database: quantum
  username: root
  password: ''

# Paramètres généraux
settings:
  language: fr
  check_updates: true
  debug_mode: false

# Intégrations
hooks:
  nexo: true
  placeholderapi: true
  vault: true
  worldguard: true
```

---

## 🏯 Fichier `towers.yml`

Définit les tours et la progression.

```yaml
towers:
  fire_tower:
    display_name: "&c&lTour de Feu"
    region: "fire_zone"
    floors:
      1:
        mobs: [BLAZE, MAGMA_CUBE]
        goal: 10
        reward_money: 100
      2:
        mobs: [WITHER_SKELETON]
        goal: 5
        boss: true
        reward_item: "nexo:fire_sword"
```

---

## 📦 Fichier `orders.yml`

Définit les catégories du marché.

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

## 🎨 Menus Personnalisés

Les menus se trouvent dans le dossier `/menus`. Vous pouvez modifier :
- 🏷️ **Titres** (support des animations)
- 📐 **Tailles** (9, 18, 27, 36, 45, 54 slots)
- 💎 **Items** (matériau, CMD, display name, lore)
- ⚡ **Actions** (commandes, messages, sons)
- 📋 **Requirements** (permissions, argent requis)

---

## 🔄 Hot Reload

Vous pouvez recharger la configuration sans redémarrer le serveur :

```bash
/quantum reload  # Recharge tous les fichiers
```

---

## 🔗 Liens Utiles

- [[Commandes]] - Pour tester vos changements
- [[Menus Dynamiques]] - Guide complet sur les GUIs
- [[PlaceholderAPI]] - Placeholders utilisables en config