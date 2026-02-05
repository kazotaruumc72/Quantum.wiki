# 🎯 Kill Tracking

Le système de **Kill Tracking** de Quantum permet de suivre les éliminations de monstres par les joueurs dans des zones spécifiques, principalement utilisé pour la progression dans les [[Système de Tours]].

---

## 📍 Fonctionnement

Le système repose sur l'intégration avec **WorldGuard** :
1. Une zone (Region) est définie dans WorldGuard.
2. Quantum surveille les évènements de mort de mobs dans cette zone.
3. Si le mob tué correspond aux critères de l'étage actuel du joueur, son compteur augmente.

---

## 🛠️ Configuration par Zone

Dans la configuration des tours, vous définissez les zones de tracking :

```yaml
zones:
  fire_tower_zone:
    region: "fire_dungeon"
    mobs:
      - BLAZE
      - MAGMA_CUBE
    goal: 25
```

---

## 📊 Placeholders de Tracking

Vous pouvez afficher l'état du tracking n'importe où via PlaceholderAPI :

### Quota de Kills
```
%quantum_killed_<mob>_<amount>%
```
Retourne `true` ou `false` si le joueur a atteint le quota.

**Exemples :**
- `%quantum_killed_zombie_10%` -> `true` si 10+ zombies tués.
- `%quantum_killed_skeleton_50%` -> `false` si moins de 50 squelettes tués.

### Support des IDs Custom
Le système supporte les IDs avec underscores :
- `%quantum_killed_wither_skeleton_20%`

---

## 🏯 Intégration avec les Tours

C'est l'utilisation principale du Kill Tracking. Chaque étage d'une tour utilise ce système pour valider la progression :

1. **Entrée en zone** : Le plugin détecte la région WorldGuard.
2. **Identification** : Il identifie la tour et l'étage du joueur.
3. **Tracking** : Chaque kill valide incrémente `%quantum_tower_kills_current%`.
4. **Validation** : Quand `current >= required`, l'étage est complété.

---

## ⚙️ Paramètres Techniques

- ⚡ **Optimisé** : La détection est asynchrone pour ne pas ralentir le serveur.
- 🔄 **Persistance** : Les compteurs sont sauvegardés en base de données.
- 🛡️ **WorldGuard** : Requis pour la détection spatiale.
- 👾 **MythicMobs** : Support expérimental des IDs MythicMobs.

---

## 🔗 Liens Utiles

- [[Système de Tours]] - Utilisation du tracking
- [[PlaceholderAPI]] - Liste des placeholders
- [[API Développeur]] - Accéder aux données de tracking via code