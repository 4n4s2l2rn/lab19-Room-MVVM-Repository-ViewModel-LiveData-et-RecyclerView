# LAB 19 — Room, MVVM, Repository, ViewModel, LiveData et RecyclerView

<img width="488" height="1258" alt="Screen Recording 2026-05-28 111859" src="https://github.com/user-attachments/assets/62701030-7337-45a7-ac2c-1dbfb32d7f7d" />

## Informations générales

| Champ | Détail |
|---|---|
| **Nom du projet** | RoomMVVMDemo |
| **Langage** | Java |
| **Min SDK** | API 24 |
| **Architecture** | MVVM (Model-View-ViewModel) |
| **Base de données** | Room / SQLite |

---

## Objectif du Lab

Créer une application Android complète de gestion de notes qui maîtrise :

- La persistance locale avec **Room**
- L'architecture **MVVM**
- L'observation automatique via **LiveData**
- L'affichage performant avec **RecyclerView**
- La séparation des responsabilités via **Repository**

---

## Structure du projet

```
com.example.roommvvmdemo
│
├── data
│   ├── local
│   │   ├── Note.java           → Entity (table SQLite)
│   │   ├── NoteDao.java        → Data Access Object
│   │   └── NoteDatabase.java   → Singleton Room
│   └── NoteRepository.java     → Source unique des données
│
├── ui
│   ├── MainActivity.java       → Interface utilisateur
│   └── NoteAdapter.java        → Adapter RecyclerView
│
└── viewmodel
    └── NoteViewModel.java      → Logique de présentation

res/layout/
├── activity_main.xml           → Layout principal
└── note_item.xml               → Layout d'une note
```

---

## Architecture MVVM — Flux des données

```
UI (MainActivity)
    │ appelle
    ▼
ViewModel (NoteViewModel)
    │ appelle
    ▼
Repository (NoteRepository)
    │ appelle via ExecutorService (thread background)
    ▼
DAO (NoteDao)
    │ lit / écrit
    ▼
Room / SQLite

Room → LiveData → remonte automatiquement → UI se met à jour
```

---

## Rôle de chaque composant

### Note.java — Entity
- Représente une table SQLite
- Annotations : `@Entity`, `@PrimaryKey(autoGenerate = true)`
- Colonnes : `id`, `title`, `description`

### NoteDao.java — Data Access Object
- Interface d'accès direct à SQLite
- `@Insert` → insertion
- `@Delete` → suppression par objet
- `@Query` → requête SQL personnalisée
- Retourne `LiveData<List<Note>>` pour observation automatique

### NoteDatabase.java — Base Room
- Singleton thread-safe
- `volatile` → visibilité entre threads garantie
- `synchronized` → empêche 2 instances simultanées
- `fallbackToDestructiveMigration()` → acceptable en développement

### NoteRepository.java — Repository
- Isole la logique d'accès aux données
- Utilise `ExecutorService` pour les opérations en arrière-plan
- Le ViewModel ne sait pas si les données viennent de Room ou d'une API

### NoteViewModel.java — ViewModel
- Étend `AndroidViewModel`
- Survit à la rotation d'écran
- Expose `LiveData` à l'Activity
- Ne connaît pas l'interface graphique

### NoteAdapter.java — Adapter RecyclerView
- `onCreateViewHolder()` → crée la vue XML
- `onBindViewHolder()` → lie les données à la vue
- `getItemCount()` → taille de la liste
- Gère clic simple et clic long

---

## Flux complet d'une insertion

```
1. User tape titre + description
2. MainActivity → noteViewModel.insert(note)
3. ViewModel → repository.insert(note)
4. Repository → executorService.execute(...)
5. Thread background → noteDao.insert(note)
6. Room écrit dans SQLite
7. LiveData détecte le changement
8. Observer dans MainActivity reçoit la liste
9. adapter.setNotes(notes) → RecyclerView se met à jour
```

---

## Dépendances — build.gradle.kts

```kotlin
val room_version = "2.6.1"
val lifecycle_version = "2.8.7"

dependencies {
    implementation("androidx.room:room-runtime:$room_version")
    annotationProcessor("androidx.room:room-compiler:$room_version")
    implementation("androidx.lifecycle:lifecycle-viewmodel:$lifecycle_version")
    implementation("androidx.lifecycle:lifecycle-livedata:$lifecycle_version")
    implementation("androidx.recyclerview:recyclerview:1.3.2")
    implementation("androidx.cardview:cardview:1.0.0")
}
```

---

## Fonctionnalités de l'application

| Fonctionnalité | Implémentation |
|---|---|
| Ajouter une note | `btnAdd` → `saveNote()` → `noteViewModel.insert()` |
| Supprimer une note | Clic long → `noteViewModel.delete()` |
| Supprimer toutes les notes | `btnDeleteAll` → `noteViewModel.deleteAllNotes()` |
| Afficher la liste | `RecyclerView` + `NoteAdapter` |
| Mise à jour automatique | `LiveData` observe la base |
| Persistance | `Room / SQLite` |

---

## Points critiques à retenir

| Question | Réponse |
|---|---|
| Pourquoi pas Room sur le thread principal ? | Risque de bloquer l'UI → ANR (App Not Responding) |
| Pourquoi `volatile` dans NoteDatabase ? | Visibilité garantie entre threads |
| Pourquoi `synchronized` ? | Empêche 2 instances simultanées |
| Pourquoi `LiveData` ? | Observation automatique + respect du cycle de vie |
| Que se passe-t-il à la rotation ? | ViewModel survit, Activity recrée, LiveData réémet |
| Limite du ViewModel ? | Ne résiste pas au process death → Saved State |
| Pourquoi Repository ? | Abstraction de la source → facile à remplacer par API |

---

## Tests à réaliser

| Test | Action | Résultat attendu |
|---|---|---|
| **Test 1** | Ajouter 3 notes | Les 3 notes s'affichent immédiatement |
| **Test 2** | Clic long sur une note | La note disparaît de la liste |
| **Test 3** | Fermer et rouvrir l'app | Les notes sont toujours présentes |
| **Test 4** | Rotation d'écran | La liste reste cohérente |
| **Test 5** | Clic sur "SUPPRIMER TOUTES" | La liste devient vide |

---

## Ce qui a été appris

- **Room** fournit une abstraction solide au-dessus de SQLite
- **LiveData** observe les données en respectant le cycle de vie
- **ViewModel** conserve l'état à travers les changements de configuration
- **RecyclerView** affiche les listes en recyclant les vues hors écran
- **Repository** centralise l'accès aux données et isole les couches
- **ExecutorService** déplace les opérations lourdes hors du thread principal

---

## Pourquoi MVVM est important

Sans MVVM :
- Les Activities deviennent trop volumineuses
- Difficile à tester
- Fragile aux changements de configuration

Avec MVVM :
- Chaque classe a une responsabilité claire
- L'UI est plus simple
- Les données sont mieux structurées
- La maintenance est facilitée
- L'application résiste aux changements de configuration
