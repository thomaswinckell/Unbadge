# Unbadge

Application iOS minimaliste de gestion de tâches centrée sur le badge de l'icône.

## Contexte

L'utilisateur voit en permanence le nombre de tâches restantes sur l'icône de l'app, sans l'ouvrir. L'objectif est de ramener ce compteur à zéro.

## Spécifications

Les spécifications fonctionnelles complètes sont dans `specs-todo-badge.md`.

## Stack technique

- Swift / SwiftUI
- SwiftData pour la persistance locale
- Architecture MVVM
- Cible minimale : iOS 16
- Badge via `UNUserNotificationCenter.setBadgeCount(_:)`

## Structure du projet

```
Unbadge/
├── App/
│   └── UnbadgeApp.swift          # Point d'entrée, permission badge
├── Models/
│   └── TaskItem.swift            # Modèle SwiftData
├── ViewModels/
│   └── TaskViewModel.swift       # Logique métier, gestion du badge
├── Views/
│   ├── ActiveTasksView.swift     # Liste des tâches actives
│   ├── ArchiveView.swift         # Liste des tâches complétées
│   ├── TaskRowView.swift         # Ligne de tâche avec case à cocher
│   └── ContentView.swift         # TabView principal
└── Info.plist
```

## Règles de développement

- Toute action modifiant le nombre de tâches actives (création, complétion, réactivation, suppression) doit mettre à jour le badge immédiatement.
- Le badge doit disparaître quand il n'y a plus de tâches actives.
- Les tâches complétées ne sont jamais supprimées automatiquement : elles vont en archive.
- Pas de compte utilisateur, pas de synchronisation cloud en v1.
- L'app doit rester fonctionnelle même si l'utilisateur refuse la permission de notification (le badge ne s'affiche simplement pas).
