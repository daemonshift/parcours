# 💀 Projet 03 — Le Pendu

> **"Sauve le bonhomme ! Lettre par lettre, avant qu'il soit trop tard..."**

---

## 📊 Fiche projet

| Attribut         | Valeur                           |
|------------------|----------------------------------|
| **Niveau**       | 🌱 Apprenti                      |
| **Durée**        | 2h à 3h                          |
| **XP**           | 150 XP (+ jusqu'à 90 XP bonus)   |
| **Prérequis**    | Projets 01 et 02 terminés        |
| **Fichier**      | `pendu.py`                       |

---

## 🎯 Ce que tu vas apprendre

Ce projet marque un saut important : tu vas manipuler des **structures de données** et organiser ton code en **fonctions**.

- **Listes** (`list`) : stocker plusieurs valeurs, ajouter/vérifier des éléments
- **Chaînes de caractères** (`str`) : itérer sur des lettres, méthodes `.lower()`, `.upper()`
- **Fonctions** (`def`) : découper le code en blocs réutilisables
- **Boucle `for`** : parcourir chaque élément d'une liste ou d'un mot
- **Opérateur `in`** : vérifier si un élément est dans une liste/chaîne
- **`random.choice()`** : choisir un élément aléatoire dans une liste

---

## 🗺️ Ce que fait le programme

Le programme choisit un mot au hasard dans une liste.
Le joueur doit deviner ce mot lettre par lettre.
Il a un nombre limité d'erreurs (6 par défaut) avant de perdre.
À chaque tour, le programme affiche les lettres trouvées et les `_` pour les lettres manquantes.

**Exemple d'exécution attendu :**
```
=== LE PENDU ===
Mot : _ _ _ _ _ _ _ (7 lettres)
Lettres essayées : []
Erreurs restantes : 6

Entre une lettre : e
✅ Bonne lettre !
Mot : _ e _ _ _ _ e
Lettres essayées : ['e']
Erreurs restantes : 6

Entre une lettre : a
❌ Mauvaise lettre !
Mot : _ e _ _ _ _ e
Lettres essayées : ['e', 'a']
Erreurs restantes : 5

...

🎉 Bravo ! Tu as trouvé le mot : SERPENT
```

---

## 📋 Consignes (étape par étape)

### Étape 1 — La liste de mots
Crée une liste de mots en majuscules que le programme pourra choisir.

```python
import random

MOTS = ["SERPENT", "CHAPEAU", "GUITARE", "PYTHON", "FENETRE", "VOYAGE", "LAMPE"]
```

> 💡 Les constantes (valeurs fixes) s'écrivent traditionnellement en MAJUSCULES en Python.

### Étape 2 — Choisir un mot aléatoire
Utilise `random.choice()` pour choisir un mot dans la liste.

```python
mot_secret = random.choice(MOTS)
```

### Étape 3 — Préparer les variables de jeu
Avant la boucle, prépare tout ce dont tu as besoin :

```python
lettres_trouvees = []   # lettres correctement devinées
lettres_essayees = []   # toutes les lettres tentées
erreurs_max = 6
erreurs = 0
```

### Étape 4 — La fonction d'affichage du mot
Crée une fonction qui affiche le mot avec `_` pour les lettres non trouvées.

```python
def afficher_mot(mot, lettres_trouvees):
    affichage = ""
    for lettre in mot:
        if lettre in lettres_trouvees:
            affichage += lettre + " "
        else:
            affichage += "_ "
    return affichage.strip()
```

> 💡 **Concept clé — Fonctions :**
> Une fonction se déclare avec `def nom_fonction(paramètres):` et peut retourner une valeur avec `return`.
> Elle permet d'éviter de répéter du code.

### Étape 5 — La condition de victoire
Comment savoir si le joueur a gagné ? Toutes les lettres du mot sont dans `lettres_trouvees`.

```python
def a_gagne(mot, lettres_trouvees):
    for lettre in mot:
        if lettre not in lettres_trouvees:
            return False  # Il manque encore une lettre
    return True  # Toutes les lettres sont trouvées
```

### Étape 6 — La boucle de jeu principale
Assemble tout dans une boucle `while` qui s'arrête quand le joueur gagne ou perd.

```python
while erreurs < erreurs_max and not a_gagne(mot_secret, lettres_trouvees):
    print(f"\nMot : {afficher_mot(mot_secret, lettres_trouvees)}")
    print(f"Lettres essayées : {lettres_essayees}")
    print(f"Erreurs restantes : {erreurs_max - erreurs}")
    
    lettre = input("Entre une lettre : ").upper()
    
    # Vérifications à compléter :
    # - La lettre a-t-elle déjà été essayée ?
    # - Est-elle dans le mot ?
    # - Mettre à jour les listes et le compteur d'erreurs
```

### Étape 7 — Message de fin de partie
Après la boucle, affiche si le joueur a gagné ou perdu (et révèle le mot).

---

## 🚀 Bonus et variantes (optionnels)

| Bonus | Description | XP |
|-------|-------------|-----|
| ⭐ Bonus 1 | Afficher un **dessin ASCII du pendu** qui évolue avec les erreurs | +30 XP |
| ⭐ Bonus 2 | Lire les mots depuis un **fichier texte** `mots.txt` au lieu d'une liste dans le code | +20 XP |
| ⭐⭐ Bonus 3 | Ajouter des **catégories de mots** (animaux, pays, sports) et laisser le joueur choisir | +30 XP |
| ⭐ Bonus 4 | Valider que l'entrée est bien **une seule lettre** (pas un chiffre, pas plusieurs lettres) | +10 XP |

### Bonus 1 — Dessin ASCII du pendu (aide)
Voici les 7 états du pendu à afficher selon le nombre d'erreurs :

```python
PENDU_DESSINS = [
    """
       -----
       |   |
           |
           |
           |
           |
    =========""",
    """
       -----
       |   |
       O   |
           |
           |
           |
    =========""",
    # ... (à compléter pour les 5 autres états)
]

# Pour afficher : print(PENDU_DESSINS[erreurs])
```

---

## 🛠️ Étapes d'initialisation sur VS Code

### 1. Créer le fichier
Dans `projet-03-pendu/`, crée `pendu.py`.

### 2. Travailler par étapes
Développe et teste **une fonction à la fois** :
1. D'abord, vérifie que `random.choice(MOTS)` fonctionne
2. Ensuite, teste `afficher_mot()` avec des lettres fixes
3. Puis `a_gagne()` avec des cas simples
4. Enfin, assemble tout dans la boucle principale

### 3. Astuce de débogage
Pendant le développement, affiche le mot secret pour pouvoir tester :
```python
print(f"[DEBUG] Mot secret : {mot_secret}")  # À retirer avant la version finale !
```

---

## 📁 Structure de fichiers attendue

```
projet-03-pendu/
├── README.md       ← Consignes
├── pendu.py        ← Ton code Python
└── mots.txt        ← (optionnel, pour le Bonus 2)
```

---

## 🔄 Commandes Git pour ce projet

```bash
# Commit de base quand le jeu fonctionne
git add projet-03-pendu/pendu.py
git commit -m "feat: projet 03 - jeu du pendu de base"

# Commit supplémentaire si tu fais le bonus ASCII
git add projet-03-pendu/pendu.py
git commit -m "feat: projet 03 - ajout dessin ASCII du pendu"

git push
```

---

## 🧠 Conseils pédagogiques

### La grande nouveauté : les fonctions

À ce stade, tu pourrais écrire tout le code dans la boucle principale. Ça marcherait.
Mais le code deviendrait vite illisible. Les fonctions servent à **nommer des blocs de logique**.

Règle d'or : **si tu dois écrire la même chose deux fois, fais une fonction.**

### Erreurs fréquentes

| Erreur | Pourquoi | Solution |
|--------|----------|----------|
| Le `_` ne se remplace jamais par la bonne lettre | Tu n'ajoutes pas la lettre à `lettres_trouvees` | Vérifie `lettres_trouvees.append(lettre)` dans le bon bloc |
| On peut rejouer la même lettre indéfiniment | Tu ne vérifies pas si la lettre a déjà été essayée | Ajoute `if lettre in lettres_essayees:` avant de traiter |
| Le mot s'affiche `P Y T H O N` au lieu de `P Y T _ O N` | Tu parcours `lettres_trouvees` au lieu de `mot_secret` | Dans `afficher_mot`, la boucle `for` doit itérer sur `mot` |

### Schéma mental de la boucle

```
TANT QUE (erreurs < max ET mot pas trouvé) :
    1. Afficher l'état du jeu
    2. Demander une lettre
    3. Valider l'entrée
    4. Vérifier si la lettre est dans le mot
       OUI → ajouter à lettres_trouvees
       NON → incrémenter erreurs, ajouter à lettres_essayees
```

---

## ✅ Critères de validation

- [ ] Un mot est choisi aléatoirement à chaque partie
- [ ] Le mot s'affiche avec `_` pour les lettres non trouvées
- [ ] Une lettre correcte remplace le `_` correspondant
- [ ] Une erreur est comptée pour chaque mauvaise lettre
- [ ] La partie s'arrête à 6 erreurs (défaite) ou quand le mot est trouvé (victoire)
- [ ] Un message de fin de partie est affiché
- [ ] Le code utilise au moins une fonction

**Quand tout est coché → Projet 03 validé ! 💀➡️🌱**
