# ❓ Projet 05 — Quiz Challenge

> **"Prouve tes connaissances ! Crée ton propre jeu de quiz avec scores et minuterie."**

---

## 📊 Fiche projet

| Attribut         | Valeur                              |
|------------------|-------------------------------------|
| **Niveau**       | ⚙️ Codeur                          |
| **Durée**        | 2h30 à 3h                           |
| **XP**           | 200 XP (+ jusqu'à 90 XP bonus)      |
| **Prérequis**    | Projets 01 à 04 terminés            |
| **Fichiers**     | `quiz.py` + `questions.json`        |

---

## 🎯 Ce que tu vas apprendre

Ce projet de synthèse réunit tout ce que tu as appris et t'introduit de nouvelles pratiques :

- **Structures imbriquées** : listes de dictionnaires, dictionnaires avec listes
- **`random.shuffle()`** : mélanger aléatoirement une liste
- **Module `time`** : mesurer le temps écoulé avec `time.time()`
- **Séparation des données et du code** : questions dans un fichier JSON externe
- **Calcul de score pondéré** : points selon la difficulté et la rapidité
- **Formatage avancé** : affichage soigné avec séparateurs, couleurs (optionnel)
- **Architecture de programme** : découper une appli en fonctions claires

---

## 🗺️ Ce que fait le programme

Un jeu de quiz en ligne de commande :
- Charge des questions depuis un fichier JSON
- Mélange les questions et les propose une par une
- Affiche 4 choix (A, B, C, D) dont un seul est correct
- Mesure le temps de réponse (bonus si réponse rapide)
- Affiche le score final avec un classement de performance

**Exemple d'exécution attendu :**
```
============================
     🎯 QUIZ CHALLENGE
============================
Thème : Culture générale
Nombre de questions : 5
Temps limité : NON

Appuie sur Entrée pour commencer...

--- Question 1/5 --- [Facile] ---
Quelle est la capitale de la France ?

  A) Lyon
  B) Marseille
  C) Paris
  D) Bordeaux

Ta réponse (A/B/C/D) : C
✅ Correct ! (+10 points) — Répondu en 4.2s

--- Question 2/5 --- [Moyen] ---
...

============================
       RÉSULTATS FINAUX
============================
Score : 75 / 100
Temps total : 58 secondes
Précision : 4/5 bonnes réponses (80%)

🥇 Excellent ! Tu es un vrai Quiz Master !
```

---

## 📋 Consignes (étape par étape)

### Étape 1 — Créer le fichier de questions `questions.json`

Commence par créer le fichier de données **séparé** du code.
Chaque question est un dictionnaire avec : question, choix, bonne réponse, difficulté.

```json
[
  {
    "question": "Quelle est la capitale de la France ?",
    "choix": ["Lyon", "Marseille", "Paris", "Bordeaux"],
    "reponse": "C",
    "difficulte": "facile",
    "points": 10
  },
  {
    "question": "Combien de côtés a un hexagone ?",
    "choix": ["5", "6", "7", "8"],
    "reponse": "B",
    "difficulte": "facile",
    "points": 10
  },
  {
    "question": "Quel langage de programmation a été créé par Guido van Rossum ?",
    "choix": ["Java", "Ruby", "Python", "C++"],
    "reponse": "C",
    "difficulte": "moyen",
    "points": 20
  },
  {
    "question": "Quelle est la formule chimique de l'eau ?",
    "choix": ["CO2", "H2O", "O2", "NaCl"],
    "reponse": "B",
    "difficulte": "facile",
    "points": 10
  },
  {
    "question": "En quelle année a eu lieu la Révolution française ?",
    "choix": ["1776", "1789", "1804", "1815"],
    "reponse": "B",
    "difficulte": "moyen",
    "points": 20
  }
]
```

> ⚠️ **La réponse est une lettre** (A, B, C, D) qui correspond à l'index dans `choix`.
> A = index 0, B = index 1, C = index 2, D = index 3.

### Étape 2 — Charger les questions

```python
import json
import random
import time

def charger_questions(fichier="questions.json"):
    with open(fichier, "r", encoding="utf-8") as f:
        return json.load(f)
```

### Étape 3 — Afficher une question

```python
def afficher_question(question, numero, total):
    print(f"\n--- Question {numero}/{total} --- [{question['difficulte'].capitalize()}] ---")
    print(f"\n{question['question']}\n")
    
    lettres = ["A", "B", "C", "D"]
    for i, choix in enumerate(question["choix"]):
        print(f"  {lettres[i]}) {choix}")
```

### Étape 4 — Obtenir et valider la réponse

```python
def obtenir_reponse():
    while True:
        reponse = input("\nTa réponse (A/B/C/D) : ").strip().upper()
        if reponse in ["A", "B", "C", "D"]:
            return reponse
        print("Réponse invalide. Entre A, B, C ou D.")
```

### Étape 5 — Calculer le score avec bonus de rapidité

```python
def calculer_points(question, temps_reponse):
    points_base = question["points"]
    # Bonus si réponse en moins de 5 secondes
    if temps_reponse < 5:
        return int(points_base * 1.5)
    return points_base
```

### Étape 6 — La boucle de quiz principale

```python
def lancer_quiz(questions):
    random.shuffle(questions)  # Mélange les questions
    
    score = 0
    bonnes_reponses = 0
    temps_debut = time.time()
    
    for i, question in enumerate(questions, start=1):
        afficher_question(question, i, len(questions))
        
        debut_question = time.time()
        reponse_joueur = obtenir_reponse()
        temps_reponse = time.time() - debut_question
        
        if reponse_joueur == question["reponse"]:
            points = calculer_points(question, temps_reponse)
            score += points
            bonnes_reponses += 1
            print(f"✅ Correct ! (+{points} points) — Répondu en {temps_reponse:.1f}s")
        else:
            bonne = question["choix"][ord(question["reponse"]) - ord("A")]
            print(f"❌ Faux ! La bonne réponse était : {question['reponse']}) {bonne}")
    
    temps_total = time.time() - temps_debut
    return score, bonnes_reponses, len(questions), temps_total
```

> 💡 **`enumerate(questions, start=1)`** : parcourt la liste en donnant l'index ET la valeur.
> C'est plus propre que de gérer un compteur à la main.

### Étape 7 — Afficher les résultats finaux

Crée `afficher_resultats(score, bonnes, total, temps)` qui :
- Calcule le score maximum possible
- Calcule le pourcentage de bonnes réponses
- Affiche un message selon la performance (Excellent / Bien / À améliorer)

```python
def message_performance(pourcentage):
    if pourcentage >= 80:
        return "🥇 Excellent ! Tu es un vrai Quiz Master !"
    elif pourcentage >= 60:
        return "🥈 Bien joué ! Continue comme ça."
    elif pourcentage >= 40:
        return "🥉 Pas mal, mais tu peux faire mieux !"
    else:
        return "📚 Continue à apprendre, tu vas y arriver !"
```

### Étape 8 — Le programme principal

```python
if __name__ == "__main__":
    print("=" * 30)
    print("     🎯 QUIZ CHALLENGE")
    print("=" * 30)
    
    questions = charger_questions()
    input("\nAppuie sur Entrée pour commencer...")
    
    score, bonnes, total, temps = lancer_quiz(questions)
    afficher_resultats(score, bonnes, total, temps)
```

---

## 🚀 Bonus et variantes (optionnels)

| Bonus | Description | XP |
|-------|-------------|-----|
| ⭐ Bonus 1 | Ajouter un **mode chrono** : l'utilisateur doit répondre avant N secondes | +20 XP |
| ⭐ Bonus 2 | Sauvegarder les **10 meilleurs scores** dans un fichier `scores.json` | +30 XP |
| ⭐⭐ Bonus 3 | Permettre au joueur de **créer ses propres questions** (écriture dans `questions.json`) | +30 XP |
| ⭐ Bonus 4 | Ajouter des **couleurs** dans le terminal avec la bibliothèque `colorama` | +10 XP |

### Bonus 4 — Couleurs avec colorama (aide)

```bash
# Installation
pip install colorama
```

```python
from colorama import Fore, Style, init
init()  # Nécessaire sur Windows

print(Fore.GREEN + "✅ Correct !" + Style.RESET_ALL)
print(Fore.RED + "❌ Faux !" + Style.RESET_ALL)
```

---

## 🛠️ Étapes d'initialisation sur VS Code

### 1. Créer les deux fichiers
Dans `projet-05-quiz/`, crée `questions.json` et `quiz.py`.

### 2. Toujours commencer par les données
Remplis `questions.json` avec au moins 5 questions **avant** d'écrire `quiz.py`.
Le code doit servir les données, pas l'inverse.

### 3. Tester `time.time()`
```python
import time
debut = time.time()
input("Appuie sur Entrée...")
print(f"Temps : {time.time() - debut:.1f} secondes")
```

---

## 📁 Structure de fichiers attendue

```
projet-05-quiz/
├── README.md           ← Consignes
├── quiz.py             ← Logique du jeu
├── questions.json      ← Base de données des questions
└── scores.json         ← (optionnel, pour le Bonus 2)
```

---

## 🔄 Commandes Git pour ce projet

```bash
# Commit initial avec les questions et le code de base
git add projet-05-quiz/questions.json projet-05-quiz/quiz.py
git commit -m "feat: projet 05 - quiz challenge avec scoring et chrono"

# Si tu ajoutes colorama
git add projet-05-quiz/requirements.txt  # pip freeze > requirements.txt
git commit -m "feat: projet 05 - ajout couleurs avec colorama"

git push
```

> 💡 Si tu installes des bibliothèques externes, crée un fichier `requirements.txt` :
> ```bash
> pip freeze > requirements.txt
> ```
> Cela permet à n'importe qui de réinstaller les dépendances avec `pip install -r requirements.txt`.

---

## 🧠 Conseils pédagogiques

### La séparation données / logique

Ce projet t'introduit à un principe fondamental :
**les données ne doivent pas être codées en dur dans la logique.**

Au lieu de :
```python
# Mauvais — données mélangées avec le code
if numero == 1:
    print("Quelle est la capitale de la France ?")
    # ...
```

On fait :
```python
# Bien — données dans un fichier, code générique
questions = charger_questions("questions.json")
for q in questions:
    afficher_question(q)
```

Résultat : ajouter 100 questions ne change pas une seule ligne de `quiz.py`.

### `enumerate` vs compteur manuel

```python
# Façon débutant (à éviter)
i = 0
for question in questions:
    i += 1
    print(f"Question {i}")

# Façon Pythonique
for i, question in enumerate(questions, start=1):
    print(f"Question {i}")
```

### Erreurs fréquentes

| Erreur | Pourquoi | Solution |
|--------|----------|----------|
| `IndexError: list index out of range` | Tu accèdes à `choix[4]` mais la liste n'a que 4 éléments (0–3) | Vérifie que `ord(reponse) - ord("A")` donne bien 0, 1, 2 ou 3 |
| Le score est toujours 0 | `score += points` est en dehors du bloc `if` | Vérifie l'indentation |
| `FileNotFoundError: questions.json` | Le fichier n'est pas dans le même dossier que `quiz.py` | Lance `python quiz.py` depuis le bon dossier |

---

## 🏆 Bilan du parcours après le Projet 05

Félicitations ! En complétant les 5 premiers projets, tu maîtrises maintenant :

| Compétence | Vue dans |
|------------|----------|
| Variables, types, `input`/`print` | Projet 01 |
| Boucles `while`, aléatoire | Projet 02 |
| Listes, fonctions, `for` | Projet 03 |
| Dictionnaires, fichiers, JSON, CRUD | Projet 04 |
| Structures imbriquées, `time`, architecture | Projet 05 |

**Tu es prêt(e) pour le niveau ⚙️ Codeur et les projets suivants !**

---

## ✅ Critères de validation

- [ ] Les questions sont dans un fichier `questions.json` séparé
- [ ] Les questions sont mélangées à chaque partie
- [ ] Les 4 choix s'affichent avec les lettres A/B/C/D
- [ ] La réponse de l'utilisateur est validée (doit être A, B, C ou D)
- [ ] Le score s'accumule correctement
- [ ] Le temps de réponse est mesuré
- [ ] Les résultats finaux s'affichent avec pourcentage et message de performance

**Quand tout est coché → tu débloques le badge ⚙️ Codeur ! 500 XP atteints !**
