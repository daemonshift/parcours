# 📒 Projet 04 — Gestionnaire de Notes

> **"Ton premier outil vraiment utile : une appli pour ne plus jamais oublier tes idées."**

---

## 📊 Fiche projet

| Attribut         | Valeur                           |
|------------------|----------------------------------|
| **Niveau**       | 🌱 Apprenti (fin de niveau)      |
| **Durée**        | 2h à 3h                          |
| **XP**           | 150 XP (+ jusqu'à 90 XP bonus)   |
| **Prérequis**    | Projets 01, 02, 03 terminés      |
| **Fichiers**     | `notes.py` + `notes.json`        |

---

## 🎯 Ce que tu vas apprendre

Ce projet est crucial : tu vas créer ton premier **outil persistant** — les données survivent à la fermeture du programme !

- **Dictionnaires** (`dict`) : structure clé → valeur, la colonne vertébrale de Python
- **Fichiers JSON** : lire et écrire des données dans un fichier avec `json.load()` / `json.dump()`
- **CRUD** : Create, Read, Update, Delete — les 4 opérations de base de toute appli de données
- **Gestion d'exceptions** (`try / except`) : gérer les erreurs proprement
- **`datetime`** : horodater une note avec la date et l'heure actuelles
- **Menu interactif** : structurer une appli avec un menu en boucle

---

## 🗺️ Ce que fait le programme

Une application en ligne de commande pour gérer des notes texte.
Chaque note a : un identifiant unique, un titre, un contenu, et une date de création.
Les notes sont sauvegardées dans `notes.json` et persistent entre les exécutions.

**Exemple d'exécution attendu :**
```
=== GESTIONNAIRE DE NOTES ===

1. Voir toutes les notes
2. Ajouter une note
3. Lire une note
4. Supprimer une note
5. Quitter

Votre choix : 2

--- Nouvelle note ---
Titre : Idée de projet
Contenu : Faire une appli de recettes de cuisine avec Python.
✅ Note ajoutée ! (ID: 3)

Votre choix : 1

--- Vos notes ---
[1] Courses du soir       (28/04/2026 14:32)
[2] Objectifs de la semaine (28/04/2026 15:00)
[3] Idée de projet        (28/04/2026 15:47)

Votre choix : 5
À bientôt !
```

---

## 📋 Consignes (étape par étape)

### Étape 1 — Importer les modules nécessaires

```python
import json
import os
from datetime import datetime
```

### Étape 2 — Constante : chemin du fichier de données

```python
FICHIER_NOTES = "notes.json"
```

### Étape 3 — Charger et sauvegarder les notes

Ces deux fonctions sont le cœur de la persistance :

```python
def charger_notes():
    """Charge les notes depuis le fichier JSON."""
    if not os.path.exists(FICHIER_NOTES):
        return []  # Aucun fichier = liste vide
    try:
        with open(FICHIER_NOTES, "r", encoding="utf-8") as f:
            return json.load(f)
    except json.JSONDecodeError:
        return []  # Fichier corrompu = liste vide

def sauvegarder_notes(notes):
    """Sauvegarde la liste de notes dans le fichier JSON."""
    with open(FICHIER_NOTES, "w", encoding="utf-8") as f:
        json.dump(notes, f, ensure_ascii=False, indent=2)
```

> 💡 **Concept clé — `with open(...) as f:`**
> Cette syntaxe ouvre un fichier et le ferme automatiquement quand on sort du bloc.
> C'est la façon correcte et sécurisée d'accéder à des fichiers en Python.

### Étape 4 — La structure d'une note (dictionnaire)

Chaque note sera un dictionnaire Python :
```python
{
    "id": 1,
    "titre": "Mon titre",
    "contenu": "Mon texte de note...",
    "date": "28/04/2026 15:47"
}
```

### Étape 5 — Ajouter une note (Create)

```python
def ajouter_note(notes):
    titre = input("Titre : ").strip()
    if not titre:
        print("Le titre ne peut pas être vide.")
        return
    contenu = input("Contenu : ").strip()
    
    # Générer un ID unique (le plus grand ID existant + 1)
    nouvel_id = max((n["id"] for n in notes), default=0) + 1
    
    nouvelle_note = {
        "id": nouvel_id,
        "titre": titre,
        "contenu": contenu,
        "date": datetime.now().strftime("%d/%m/%Y %H:%M")
    }
    notes.append(nouvelle_note)
    sauvegarder_notes(notes)
    print(f"✅ Note ajoutée ! (ID: {nouvel_id})")
```

### Étape 6 — Afficher toutes les notes (Read)

Crée la fonction `afficher_notes(notes)` qui :
- Affiche un message si la liste est vide
- Sinon, affiche chaque note avec son ID, titre et date

### Étape 7 — Lire une note complète (Read détaillé)

Crée `lire_note(notes)` qui :
- Demande un ID à l'utilisateur
- Trouve la note correspondante (parcourir la liste avec `for`)
- Affiche le titre, la date et le contenu complet

```python
def trouver_note_par_id(notes, id_cherche):
    for note in notes:
        if note["id"] == id_cherche:
            return note
    return None  # Pas trouvée
```

### Étape 8 — Supprimer une note (Delete)

Crée `supprimer_note(notes)` qui :
- Demande un ID
- Trouve et supprime la note avec `notes.remove(note)`
- Sauvegarde les modifications

### Étape 9 — Le menu principal

```python
def menu():
    notes = charger_notes()
    
    while True:
        print("\n=== GESTIONNAIRE DE NOTES ===")
        print("1. Voir toutes les notes")
        print("2. Ajouter une note")
        print("3. Lire une note")
        print("4. Supprimer une note")
        print("5. Quitter")
        
        choix = input("\nVotre choix : ").strip()
        
        if choix == "1":
            afficher_notes(notes)
        elif choix == "2":
            ajouter_note(notes)
        elif choix == "3":
            lire_note(notes)
        elif choix == "4":
            supprimer_note(notes)
        elif choix == "5":
            print("À bientôt !")
            break
        else:
            print("Choix invalide, réessaie.")

if __name__ == "__main__":
    menu()
```

> 💡 **`if __name__ == "__main__":`**
> Cette ligne permet d'exécuter `menu()` quand tu lances le fichier directement,
> mais pas si le fichier est importé dans un autre script. Bonne pratique à adopter dès maintenant.

---

## 🚀 Bonus et variantes (optionnels)

| Bonus | Description | XP |
|-------|-------------|-----|
| ⭐ Bonus 1 | Ajouter une fonction **Modifier une note** (Update) pour compléter le CRUD | +20 XP |
| ⭐ Bonus 2 | Ajouter une fonction **Recherche** : trouver les notes contenant un mot-clé | +20 XP |
| ⭐⭐ Bonus 3 | Ajouter des **catégories** (ex : "travail", "perso", "idées") et filtrer par catégorie | +30 XP |
| ⭐⭐ Bonus 4 | Afficher les notes **triées par date** (la plus récente en premier) | +20 XP |

---

## 🛠️ Étapes d'initialisation sur VS Code

### 1. Créer le fichier
Dans `projet-04-notes/`, crée `notes.py`.

### 2. Tester les fonctions de fichier en isolation
Avant de coder l'appli complète, teste juste la lecture/écriture JSON :

```python
# Test rapide dans le terminal Python interactif (tapez "python" puis Entrée)
import json
data = [{"id": 1, "titre": "Test", "contenu": "Bonjour"}]
with open("test.json", "w") as f:
    json.dump(data, f, indent=2)
# Ouvre test.json dans VS Code pour voir le résultat !
```

### 3. Ouvrir notes.json dans VS Code
VS Code affiche les fichiers JSON avec coloration syntaxique. C'est très utile pour déboguer.

---

## 📁 Structure de fichiers attendue

```
projet-04-notes/
├── README.md       ← Consignes
├── notes.py        ← Ton code Python
└── notes.json      ← Créé automatiquement au premier lancement
```

> ⚠️ Ajoute `notes.json` à ton `.gitignore` si tu ne veux pas versionner tes données personnelles.
> Sinon, tu peux le versionner comme démonstration — à toi de décider.

---

## 🔄 Commandes Git pour ce projet

```bash
# Créer un .gitignore si tu ne veux pas versionner notes.json
echo "notes.json" >> .gitignore
git add .gitignore

# Commit principal
git add projet-04-notes/notes.py
git commit -m "feat: projet 04 - gestionnaire de notes avec persistance JSON"
git push
```

---

## 🧠 Conseils pédagogiques

### Pourquoi JSON ?

JSON (JavaScript Object Notation) est le format d'échange de données le plus utilisé sur le web.
Les dictionnaires Python se convertissent naturellement en JSON :

```
Python dict          JSON
-----------          ----
{"clé": "valeur"} ↔  {"clé": "valeur"}
[1, 2, 3]         ↔  [1, 2, 3]
True / False      ↔  true / false
None              ↔  null
```

### Erreurs fréquentes

| Erreur | Pourquoi | Solution |
|--------|----------|----------|
| `FileNotFoundError` | Le fichier JSON n'existe pas encore | Vérifie `os.path.exists()` avant d'ouvrir |
| `JSONDecodeError` | Le fichier JSON est mal formé | Utilise `try/except` pour capturer l'erreur |
| Les modifications disparaissent au redémarrage | Tu oublies d'appeler `sauvegarder_notes()` | Appelle-la après chaque modification (ajout, suppression) |
| `KeyError: 'id'` | La note n'a pas la clé "id" | Vérifie la structure du dictionnaire à la création |

### Concept CRUD

CRUD est un acronyme fondamental en développement :

| Lettre | Opération | En Python         | En SQL   |
|--------|-----------|-------------------|----------|
| **C**  | Create    | `list.append()`   | INSERT   |
| **R**  | Read      | `for n in notes:` | SELECT   |
| **U**  | Update    | `note["clé"] = …` | UPDATE   |
| **D**  | Delete    | `list.remove()`   | DELETE   |

Tu vas retrouver ce pattern dans TOUTES les applications de données de ta carrière.

---

## ✅ Critères de validation

- [ ] Les notes sont sauvegardées dans `notes.json`
- [ ] Les notes persistent après fermeture et réouverture du programme
- [ ] On peut ajouter une note (titre + contenu + date automatique)
- [ ] On peut lister toutes les notes
- [ ] On peut lire le contenu complet d'une note par son ID
- [ ] On peut supprimer une note par son ID
- [ ] Le menu principal boucle jusqu'à choisir "Quitter"

**Quand tout est coché → tu passes au dernier défi du palier Apprenti : le Projet 05 ! ⚙️**
