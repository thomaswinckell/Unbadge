# Unbadge — Spécifications fonctionnelles

## Vision

Application iOS minimaliste de gestion de tâches dont la proposition de valeur repose sur le **badge de l'icône** : l'utilisateur voit en permanence le nombre de tâches restantes directement sur son écran d'accueil, sans ouvrir l'app.

---

## Fonctionnalités principales

### 1. Liste de tâches active

- L'écran principal affiche la liste des tâches non complétées.
- Chaque tâche est représentée par une ligne avec une case à cocher et un libellé.
- L'utilisateur peut **créer une nouvelle tâche** via un champ de saisie (texte libre).
- L'utilisateur peut **cocher une tâche** pour la marquer comme complétée.
- Les tâches cochées disparaissent de la liste active avec une courte animation de transition.

### 2. Archive

- Un second écran (ou onglet) affiche les **tâches complétées**, triées par date de complétion (plus récentes en haut).
- Depuis l'archive, l'utilisateur peut **réactiver une tâche** : elle retourne dans la liste active et redevient non cochée.
- L'utilisateur peut **supprimer définitivement** une tâche archivée.

### 3. Badge de notification

- Le badge de l'icône de l'app affiche en permanence le **nombre de tâches actives** (non cochées).
- **Création d'une tâche** → badge incrémenté de 1.
- **Complétion d'une tâche** (cochée) → badge décrémenté de 1.
- **Réactivation d'une tâche** depuis l'archive → badge incrémenté de 1.
- **Suppression d'une tâche active** → badge décrémenté de 1.
- Si le nombre de tâches actives est 0, le badge disparaît.

---

## Contraintes techniques

### Permissions de notification

- Le badge iOS nécessite l'autorisation de notifications de l'utilisateur (`UNUserNotificationCenter.requestAuthorization` avec l'option `.badge`).
- Au premier lancement, l'app doit demander cette permission avec un écran explicatif contextualisant pourquoi le badge est essentiel à l'expérience.
- Si l'utilisateur refuse, l'app reste fonctionnelle mais le badge ne s'affiche pas. Un message discret dans l'app rappelle que la fonctionnalité phare est désactivée, avec un lien vers les réglages iOS.

### Persistance des données

- Les tâches sont stockées localement sur l'appareil (Core Data ou SwiftData).
- Pas de compte utilisateur, pas de synchronisation cloud (v1).

### Mise à jour du badge

- Le badge est mis à jour via `UNUserNotificationCenter.setBadgeCount(_:)` (iOS 16+).
- La mise à jour se fait de manière synchrone à chaque action utilisateur (création, complétion, réactivation, suppression).

---

## Modèle de données

### Tâche (Task)

| Champ        | Type     | Description                              |
|--------------|----------|------------------------------------------|
| `id`         | UUID     | Identifiant unique                       |
| `title`      | String   | Libellé de la tâche                      |
| `isCompleted`| Bool     | État de complétion                       |
| `createdAt`  | Date     | Date de création                         |
| `completedAt`| Date?    | Date de complétion (nil si active)       |

---

## Navigation

```
┌─────────────────────────┐
│       Unbadge           │
├─────────────┬───────────┤
│  Tâches (●) │  Archive  │   ← TabBar ou SegmentedControl
├─────────────┴───────────┤
│                         │
│  ☐ Faire les courses    │
│  ☐ Appeler le dentiste  │
│  ☐ Envoyer le rapport   │
│                         │
│  ┌───────────────────┐  │
│  │ Nouvelle tâche... │  │   ← Champ de saisie
│  └───────────────────┘  │
└─────────────────────────┘
```

---

## Parcours utilisateur

### Créer une tâche

1. L'utilisateur tape le libellé dans le champ de saisie.
2. Validation par le bouton "Ajouter" ou la touche Entrée.
3. La tâche apparaît en haut de la liste active.
4. Le badge est incrémenté de 1.

### Compléter une tâche

1. L'utilisateur coche la case.
2. Animation de complétion (strikethrough + fade out).
3. La tâche est déplacée dans l'archive.
4. Le badge est décrémenté de 1.

### Réactiver une tâche

1. Dans l'archive, l'utilisateur appuie sur un bouton de réactivation (ou swipe).
2. La tâche retourne dans la liste active.
3. Le badge est incrémenté de 1.

---

## Risques identifiés

| Risque | Impact | Mitigation |
|--------|--------|------------|
| Refus de la permission de notification | La fonctionnalité phare est inopérante | Écran d'onboarding expliquant clairement l'intérêt du badge ; rappel discret dans l'app |
| Marché saturé (Todoist, Things 3, etc.) | Difficulté d'acquisition d'utilisateurs | Miser sur le minimalisme radical et la simplicité d'installation |
| Trop minimaliste pour fidéliser | Désinstallation rapide | Envisager des évolutions (limite de tâches, widget, thèmes) |

---

## Évolutions possibles (v2+)

- **Widget iOS** affichant les tâches directement sur l'écran d'accueil.
- **Limite volontaire** de tâches simultanées (3 ou 5) pour encourager le focus.
- **Notifications programmées** : rappels à heures fixes pour les tâches en cours.
- **Synchronisation iCloud** pour multi-appareils.
- **Thèmes visuels** et personnalisation de l'interface.
- **Action rapide 3D Touch / Haptic Touch** : créer une tâche depuis l'écran d'accueil sans ouvrir l'app.

---

## Stack technique recommandée

- **Langage** : Swift
- **UI** : SwiftUI
- **Persistance** : SwiftData (iOS 17+) ou Core Data
- **Cible minimale** : iOS 16
- **Architecture** : MVVM
