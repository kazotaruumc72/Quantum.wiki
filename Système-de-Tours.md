# 🏯 Système de Tours

Le système de tours de Quantum propose un gameplay RPG avec une progression par étages, des objectifs de kills, et des combats de boss.

---

## 🏗️ Architecture d'une Tour

Une tour est composée de plusieurs **Floors** (étages). Chaque étage peut avoir ses propres caractéristiques :
- 🎯 **Objectif de kills** - Nombre de mobs à tuer pour passer au suivant
- 👾 **Type de mobs** - Mobs spécifiques à tracker
- 👹 **Statut Boss** - Définit si l'étage est un boss (étage ou final)
- 🎁 **Rewards** - Récompenses à la complétion

---

## 📊 Progression Globale (Scoreboard)

Le plugin intègre un système de suivi en temps réel affichable sur le scoreboard :
- ✅ **Tours complétées** (ex: 2/4)
- ✅ **Pourcentage de complétion** (ex: 50.0%)
- ✅ **Statistiques par tour** (Feu, Glace, Nature, Ombre, etc.)

---

## 📊 Placeholders PlaceholderAPI

### Progression Globale
| Placeholder | Description | Exemple |
|-------------|-------------|---------|
| `%quantum_towers_completed%` | Nombre de tours terminées | `2` |
| `%quantum_towers_total%` | Nombre total de tours configurées | `4` |
| `%quantum_towers_percentage%` | Pourcentage global de complétion | `50.0` |
| `%quantum_total_floors_completed%` | Étages totaux complétés | `45/100` |

### Tour Actuelle (Dynamique)
| Placeholder | Description | Exemple |
|-------------|-------------|---------|
| `%quantum_tower_current%` | Nom de la tour où se trouve le joueur | `Tour de Feu` |
| `%quantum_tower_floor%` | Numéro de l'étage actuel | `12` |
| `%quantum_tower_progress%` | Progression dans la tour | `12/25` |
| `%quantum_tower_percentage%` | Pourcentage de la tour actuelle | `48%` |
| `%quantum_tower_status%` | Statut (En cours, BOSS, etc.) | `BOSS D'ÉTAGE` |

### Kills (Étage Actuel)
| Placeholder | Description | Exemple |
|-------------|-------------|---------|
| `%quantum_tower_kills_current%` | Kills effectués sur l'étage | `8` |
| `%quantum_tower_kills_required%` | Kills requis pour l'étage | `10` |
| `%quantum_tower_kills_progress%` | Barre de progression | `8/10` |

### Par ID de Tour (Spécifique)
| Placeholder | Description |
|-------------|-------------|
| `%quantum_tower_<id>_progress%` | Progression d'une tour spécifique |
| `%quantum_tower_<id>_percentage%` | Pourcentage d'une tour spécifique |
| `%quantum_tower_<id>_completed%` | Statut complété (true/false) |

---

## 🎯 Système de Kill Tracking

La progression dans les tours est liée au système de **Kill Tracking** basé sur les zones WorldGuard :

1. Le joueur entre dans une zone définie pour une tour.
2. Quantum détecte les kills de mobs spécifiés.
3. Le compteur d'étage augmente automatiquement.
4. Une fois l'objectif atteint, le joueur passe à l'étage suivant.

---

## 👹 Boss & Events

### Boss d'Étage
Certains étages sont marqués comme **Boss Floors**. Ils peuvent déclencher :
- 🔊 Des sons spécifiques
- 📺 Des titres/messages à l'écran
- 🎁 Des récompenses plus importantes

### Boss Final
Le dernier étage d'une tour est le **Boss Final**. Sa complétion marque la tour comme **Terminée**.

---

## 🎁 Récompenses

Les récompenses peuvent être configurées pour chaque étage :
- 💰 Argent (Vault)
- 📦 Items (Storage Quantum ou Inventaire)
- 🛡️ Commandes personnalisées
- ✨ Points / Expérience

---

## ⚙️ Configuration Scoreboard

Quantum propose un scoreboard moderne style **Hypixel** sans numéros rouges :

```yaml
lines:
  - "&7&m                    "
  - "&6&lQUANTUM"
  - ""
  - "&f⚡ Votre Progression"
  - "  &7Tours terminées:"
  - "  &6%quantum_towers_completed%/%quantum_towers_total%"
  - "  &e(%quantum_towers_percentage%%)"
  - ""
  - "&f⚔ Tour Actuelle"
  - "  &7%quantum_tower_current%"
  - "  &7Étage: &f%quantum_tower_floor%"
  - "  &7Kills: &a%quantum_tower_kills_progress%"
  - "&7&m                    "
```

---

## 🔧 Cas d'Usage : MMORPG

Ce système est idéal pour des serveurs RPG/MMORPG :
- 🏰 **Donjons par étages**
- 🗺️ **Progression de zone**
- 📈 **Système de rangs** lié aux tours
- 🏆 **Achievements** de complétion

---

## 🔗 Liens Utiles

- [[Kill Tracking]] - Détails sur la détection des kills
- [[PlaceholderAPI]] - Liste complète des placeholders
- [[Scoreboard]] - Personnalisation du scoreboard
- [[Système de Storage]] - Récompenses d'items storage