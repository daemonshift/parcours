# 🎲 Projet 02 — Devine le Nombre

> **"L'ordinateur a un secret. Sauras-tu le deviner ?"**

---

## 📊 Fiche projet

| Attribut         | Valeur                        |
|------------------|-------------------------------|
| **Niveau**       | 🥚 Débutant (fin de niveau)   |
| **Durée**        | 1h à 1h30                     |
| **XP**           | 100 XP (+ jusqu'à 80 XP bonus)|
| **Prérequis**    | Projet 01 terminé             |
| **Fichier**      | `devine.py`                   |

---

## 🎯 Ce que tu vas apprendre

Tu vas consolider les bases du Projet 01 et découvrir deux concepts fondamentaux :

- **Nombres aléatoires** : générer un nombre au hasard avec le module `random`
- **Boucles `while`** : répéter une action tant qu'une condition est vraie
- **Conditions imbriquées** : `if / elif / else` pour guider l'utilisateur
- **Compteur** : une variable qui s'incrémente à chaque tour
- **Import de module** : utiliser du code Python préexistant avec `import`

---

## 🗺️ Ce que fait le programme

L'ordinateur choisit un nombre secret entre 1 et 100.
Le joueur doit le deviner. Après chaque tentative, le programme lui dit :
- "Trop grand !" si le nombre proposé est trop élevé
- "Trop petit !" si le nombre proposé est trop bas
- "Bravo !" avec le nombre de tentatives si c'est le bon

**Exemple d'exécution attendu :**
```
=== DEVINE LE NOMBRE ===
J'ai choisi un nombre entre 1 et 100. À toi de jouer !

Tentative 1 — Entre ton nombre : 50
Trop grand !

Tentative 2 — Entre ton nombre : 25
Trop petit !

Tentative 3 — Entre ton nombre : 37
Trop petit !

Tentative 4 — Entre ton nombre : 43
🎉 Bravo ! Tu as trouvé 43 en 4 tentatives !
```

---

## 📋 Consignes (étape par étape)

### Étape 1 — Importer le module `random`
Tout en haut de ton fichier, importe le module `random`.

```python
import random
```

### Étape 2 — Générer le nombre secret
Utilise `random.randint(min, max)` pour tirer un nombre au hasard.

```python
# Indice :
# nombre_secret = random.randint(1, 100)
```

### Étape 3 — Mettre en place la boucle de jeu
La boucle doit continuer TANT QUE le joueur n'a pas trouvé.

```python
# Structure à compléter :
tentatives = 0
nombre_trouve = False

while not nombre_trouve:
    tentatives = tentatives + 1
    # Demander un nombre au joueur...
    # Comparer avec le nombre secret...
    # Afficher "trop grand", "trop petit" ou "bravo !"...
```

> 💡 **Rappel :** `not nombre_trouve` signifie "tant que nombre_trouve vaut False"

### Étape 4 — Gérer les comparaisons
À l'intérieur de la boucle, compare le nombre entré avec le nombre secret.

```python
if proposition > nombre_secret:
    print("...")   # à compléter
elif proposition < nombre_secret:
    print("...")   # à compléter
else:
    # C'est le bon ! Mettre fin à la boucle
    nombre_trouve = True
    print(f"...")  # Message de victoire avec le nb de tentatives
```

### Étape 5 — Tester ton programme
Lance-le et joue quelques parties pour vérifier que tout fonctionne.

---

## 🚀 Bonus et variantes (optionnels)

| Bonus | Description | XP |
|-------|-------------|-----|
| ⭐ Bonus 1 | Limiter le nombre de tentatives à **10** (perdu si dépassé) | +20 XP |
| ⭐ Bonus 2 | Ajouter une **indication de proximité** : "Très chaud !", "Chaud", "Froid", "Glacial" selon l'écart | +20 XP |
| ⭐⭐ Bonus 3 | Afficher un **tableau des meilleurs scores** (top 3 des parties en cours de session) | +30 XP |
| ⭐⭐ Bonus 4 | Proposer **3 niveaux de difficulté** : Facile (1–50), Normal (1–100), Difficile (1–500) | +10 XP |

---

## 🛠️ Étapes d'initialisation sur VS Code

### 1. Créer le fichier
Dans le dossier `projet-02-devine-nombre/`, crée un fichier `devine.py`.

### 2. Tester `random` en isolation
Avant de commencer, ouvre le terminal et tape :
```bash
python3 -c "import random; print(random.randint(1, 100))"
```
Lance cette commande 5 fois. Tu verras un nombre différent à chaque fois. C'est `random` en action !

### 3. Lancer le programme
```bash
python devine.py
```

---

## 📁 Structure de fichiers attendue

```
projet-02-devine-nombre/
├── README.md     ← Consignes
└── devine.py     ← Ton code Python
```

---

## 🔄 Commandes Git pour ce projet

```bash
# Depuis la racine du dépôt
git add projet-02-devine-nombre/devine.py
git commit -m "feat: projet 02 - jeu devine le nombre"
git push
```

> 💡 À partir de ce projet, tu peux committer en plusieurs fois :
> - Un commit quand la boucle de base fonctionne
> - Un autre commit quand tu ajoutes un bonus

---

## 🧠 Conseils pédagogiques

### Erreurs fréquentes

| Erreur | Pourquoi | Solution |
|--------|----------|----------|
| Boucle infinie (le programme ne s'arrête jamais) | La condition de sortie n'est jamais atteinte | Vérifie que tu mets `nombre_trouve = True` dans le bloc `else` |
| `ValueError: invalid literal for int()` | L'utilisateur a tapé du texte alors que tu attends un `int()` | Ajoute une vérification ou explique dans l'affichage que seuls les chiffres sont acceptés |
| Le programme sort de la boucle trop tôt | `break` mal placé ou condition `while` mal écrite | Lis ta condition `while` à voix haute : est-ce vraiment ce que tu veux ? |

### Le concept clé : la boucle `while`

Une boucle `while` se lit comme une phrase :
```
TANT QUE (condition est vraie) :
    FAIS (ces actions)
```

Avant d'écrire du code, écris en français ce que ta boucle doit faire :
> "Tant que le joueur n'a pas trouvé le nombre, je lui demande une proposition et je lui dis si c'est trop grand ou trop petit."

### Astuce : incrémentation

`tentatives = tentatives + 1` peut s'écrire plus court : `tentatives += 1`

Ces deux lignes font exactement la même chose. La deuxième est la convention utilisée par les développeurs.

---

## ✅ Critères de validation

- [ ] Le programme génère bien un nombre aléatoire différent à chaque partie
- [ ] La boucle continue tant que le joueur n'a pas trouvé
- [ ] Le programme indique "trop grand" ou "trop petit" à chaque tentative
- [ ] Le nombre de tentatives est affiché à la victoire
- [ ] Un commit Git a été créé et poussé sur GitHub

**Quand tout est coché → tu débloques le niveau 🌱 Apprenti et peux passer au Projet 03 ! 🎉**

---

## 🔗 Transition vers le Projet 03

Le Projet 03 (Le Pendu) va réutiliser exactement les mêmes outils :
- Une boucle `while` pour le tour de jeu
- Des conditions `if/elif/else` pour vérifier les lettres
- `random` pour choisir un mot au hasard

Tu es prêt(e) !
