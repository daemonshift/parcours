# 🔢 Projet 01 — Calculatrice Magique

> **"Ton premier programme qui parle et calcule !"**

---

## 📊 Fiche projet

| Attribut         | Valeur                        |
|------------------|-------------------------------|
| **Niveau**       | 🥚 Débutant total              |
| **Durée**        | 1h à 1h30                     |
| **XP**           | 100 XP (+ jusqu'à 80 XP bonus)|
| **Prérequis**    | Aucun                         |
| **Fichier**      | `calculatrice.py`             |

---

## 🎯 Ce que tu vas apprendre

Dans ce premier projet, tu vas découvrir les **fondations absolues** de tout programme :

- **Variables** : stocker une information dans une "boîte" nommée
- **Types de données** : nombres entiers (`int`), nombres décimaux (`float`), texte (`str`)
- **Entrées utilisateur** : demander une valeur avec `input()`
- **Affichage** : afficher un résultat avec `print()`
- **Opérateurs arithmétiques** : `+`, `-`, `*`, `/`, `//`, `%`, `**`
- **Conversion de types** : transformer un texte en nombre avec `int()` ou `float()`

---

## 🗺️ Ce que fait le programme

Tu vas créer une **calculatrice interactive en ligne de commande**.
L'utilisateur entre deux nombres et choisit une opération. Le programme affiche le résultat.

**Exemple d'exécution attendu :**
```
=== CALCULATRICE MAGIQUE ===
Entrez le premier nombre : 12
Entrez le deuxième nombre : 5
Choisissez une opération (+, -, *, /) : *
Résultat : 12 * 5 = 60
```

---

## 📋 Consignes (étape par étape)

### Étape 1 — Afficher un titre
Commence par afficher un titre de bienvenue avec `print()`.
```python
# Indice : utilise print("=== MON TITRE ===")
```

### Étape 2 — Demander deux nombres
Utilise `input()` pour demander deux nombres à l'utilisateur.
Stocke-les dans deux variables : `nombre1` et `nombre2`.

> ⚠️ **Attention :** `input()` renvoie toujours du texte (`str`).
> Tu dois convertir en nombre avec `float()` pour pouvoir calculer.

```python
# Indice :
# nombre1 = float(input("Entrez le premier nombre : "))
```

### Étape 3 — Demander l'opération
Demande à l'utilisateur quelle opération il veut effectuer (`+`, `-`, `*`, `/`).
Stocke le choix dans une variable `operation`.

### Étape 4 — Calculer le résultat
Utilise des conditions `if / elif / else` pour calculer selon l'opération choisie.

```python
# Structure à compléter :
if operation == "+":
    resultat = ...  # à toi de jouer !
elif operation == "-":
    ...
elif operation == "*":
    ...
elif operation == "/":
    ...
else:
    print("Opération inconnue !")
```

### Étape 5 — Afficher le résultat
Affiche le résultat de manière lisible.

```python
# Indice :
# print(f"Résultat : {nombre1} {operation} {nombre2} = {resultat}")
```

---

## 🚀 Bonus et variantes (optionnels)

| Bonus | Description | XP |
|-------|-------------|-----|
| ⭐ Bonus 1 | Gérer la **division par zéro** (afficher un message d'erreur au lieu de planter) | +20 XP |
| ⭐ Bonus 2 | Ajouter la **puissance** (`**`) et le **modulo** (`%`) comme opérations | +20 XP |
| ⭐⭐ Bonus 3 | Ajouter une **boucle** pour que le programme continue jusqu'à ce que l'utilisateur tape "quitter" | +30 XP |
| ⭐⭐ Bonus 4 | Afficher un **historique** des 3 derniers calculs effectués | +10 XP |

---

## 🛠️ Étapes d'initialisation sur VS Code

### 1. Ouvrir le dossier du projet
```bash
# Dans le terminal intégré de VS Code (Ctrl+`)
cd parcours/projet-01-calculatrice
```

### 2. Créer le fichier Python
- Dans VS Code : clic droit dans l'explorateur → **Nouveau fichier**
- Nommer le fichier : `calculatrice.py`

### 3. Vérifier que Python est bien sélectionné
- En bas à droite de VS Code, tu dois voir `Python 3.x.x`
- Si ce n'est pas le cas, appuie sur `Ctrl+Shift+P` → tape "Python: Select Interpreter"

### 4. Lancer le programme
- Méthode 1 : bouton ▶️ en haut à droite
- Méthode 2 : dans le terminal, tape `python calculatrice.py`

---

## 📁 Structure de fichiers attendue

```
projet-01-calculatrice/
├── README.md          ← Ce fichier (consignes)
└── calculatrice.py    ← Ton code Python
```

---

## 🔄 Commandes Git pour ce projet

Une fois ton fichier `calculatrice.py` créé et fonctionnel :

```bash
# 1. Vérifier l'état de tes fichiers
git status

# 2. Ajouter ton fichier au commit
git add projet-01-calculatrice/calculatrice.py

# 3. Créer le commit avec un message descriptif
git commit -m "feat: projet 01 - calculatrice de base"

# 4. Pousser sur GitHub
git push -u origin main
```

> 💡 **Conseil de message de commit :** Utilise le format `type: description courte`
> - `feat:` pour une nouvelle fonctionnalité
> - `fix:` pour une correction de bug
> - `chore:` pour de la maintenance

---

## 🧠 Conseils pédagogiques

### Erreurs fréquentes des débutants

| Erreur | Pourquoi | Solution |
|--------|----------|----------|
| `TypeError: unsupported operand type(s) for +: 'str' and 'str'` | Tu n'as pas converti `input()` en nombre | Utilise `float(input(...))` |
| `ZeroDivisionError: division by zero` | Tu divises par 0 | Vérifie que `nombre2 != 0` avant de diviser |
| Le résultat s'affiche `12.0` au lieu de `12` | `float` affiche toujours la décimale | Utilise `int()` si le résultat est un entier |
| Rien ne s'affiche | Tu as oublié `print()` | Tout affichage nécessite `print()` |

### Astuces

- **F-strings** : la syntaxe `f"Résultat : {variable}"` est la façon moderne d'insérer des variables dans du texte.
- **Indentation** : Python utilise l'indentation (4 espaces) pour délimiter les blocs. C'est obligatoire !
- **Teste après chaque étape** : n'attends pas d'avoir tout écrit pour lancer le programme.

---

## ✅ Critères de validation

- [ ] Le programme affiche un titre au lancement
- [ ] Il demande deux nombres à l'utilisateur
- [ ] Il demande l'opération souhaitée
- [ ] Il affiche le résultat correct pour `+`, `-`, `*`, `/`
- [ ] Le code est dans `calculatrice.py`
- [ ] Un commit Git a été créé et poussé sur GitHub

**Quand tout est coché → tu peux passer au Projet 02 ! 🎉**
