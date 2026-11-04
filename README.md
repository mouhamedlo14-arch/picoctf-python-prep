# picoCTF Python Prep 🐍🔐

Mes révisions Python pour préparer les challenges [picoCTF](https://picoctf.org/), avec des exemples tirés de la cybersécurité (IP, ports, logs SSH, services).

## Contenu

| Fichier | Notions abordées |
|---|---|
| [`01_bases_python.py`](01_bases_python.py) | Types de base, conversions, chaînes de caractères, f-strings, slicing, listes, dictionnaires |

## Lancer un script

```bash
python3 01_bases_python.py
```

## Notions clés

- **Types** : `str`, `int`, `float`, `bool`, `None`
- **Chaînes** : `lower()`, `split()`, `replace()`, `strip()`, opérateur `in`
- **Slicing** : `mdp[0:8]`, `mdp[-3:]`
- **Listes** : `append()`, `sort()`, `remove()`
- **Dictionnaires** : `get()`, `keys()`, `values()`, `items()`, ici pour associer un port à son service (22 → ssh, 443 → https…)

## Auteur

Mouhamed Lo, étudiant en cybersécurité.
