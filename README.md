# 🔍 Scanner de réseau en Python

Un outil simple en ligne de commande qui vérifie la disponibilité des adresses IP d'un réseau à l'aide de la commande `ping`.

## Sommaire

1. [Présentation](#1-présentation)
2. [Objectifs](#2-objectifs)
3. [Technologies utilisées](#3-technologies-utilisées)
4. [Fonctionnalités](#4-fonctionnalités)
5. [Structure du projet](#5-structure-du-projet)
6. [Prérequis](#6-prérequis)
7. [Installation et exécution](#7-installation-et-exécution)
8. [Fonctionnement technique](#8-fonctionnement-technique)
9. [Limites actuelles](#9-limites-actuelles)
10. [Évolutions envisagées](#10-évolutions-envisagées)
11. [Avertissement](#11-avertissement)
12. [Auteur](#12-auteur)

---

## 1. Présentation

Ce projet est un outil de scan réseau écrit en Python. L'utilisateur saisit une adresse réseau au format CIDR ; le programme vérifie sa validité, parcourt les adresses IP utilisables, puis effectue un test de connectivité (`ping`) sur chacune d'elles.

## 2. Objectifs

- Comprendre le fonctionnement d'un scan réseau.
- Manipuler les adresses IP et les réseaux en Python.
- Automatiser l'exécution de commandes système.
- Vérifier la connectivité entre des machines.
- Se familiariser avec les modules Python dédiés aux réseaux.

## 3. Technologies utilisées

| Élément | Rôle |
|---|---|
| **Python 3** | Langage de programmation |
| `ipaddress` | Validation et manipulation des adresses IP |
| `subprocess` | Exécution des commandes système |
| `platform` | Identification du système d'exploitation |

## 4. Fonctionnalités

- Saisie d'une adresse réseau.
- Validation de l'adresse au format CIDR.
- Identification des adresses IP utilisables.
- Exécution automatique de la commande `ping`.
- Compatibilité Windows et Linux.

## 5. Structure du projet

```text
scanner-reseau/
├── main.py
├── README.md
└── .gitignore
```

## 6. Prérequis

- Python 3 installé.
- Une connexion réseau.
- La commande `ping` disponible sur le système.

Aucune bibliothèque externe n'est nécessaire.

## 7. Installation et exécution

**1. Récupérer le projet** : télécharger ou cloner le dépôt GitHub.

**2. Accéder au dossier :**

```bash
cd scanner-reseau
```

**3. Lancer le programme :**

```bash
# Linux / macOS
python3 main.py

# Windows
python main.py
```

**4. Saisir le réseau à scanner :**

```text
Veuillez entrer le réseau à scanner : 192.168.1.0/24
```

Le programme parcourt alors les adresses IP utilisables et teste chacune d'elles avec `ping`.

## 8. Fonctionnement technique

| Fonction | Rôle |
|---|---|
| `ipaddress.ip_network()` | Vérifie et représente le réseau saisi |
| `reseau.hosts()` | Récupère les adresses IP utilisables |
| `subprocess.run()` | Exécute la commande `ping` |
| `platform.system()` | Adapte l'option de `ping` au système (`-n` sous Windows, `-c` sous Linux) |

## 9. Limites actuelles

- L'affichage ne distingue pas encore explicitement les machines accessibles des machines inaccessibles.
- Le délai d'attente (timeout) des commandes `ping` n'est pas configuré.
- Les adresses sont testées une par une : le scan de grands réseaux peut être long.

## 10. Évolutions envisagées

- [ ] Identifier clairement les machines accessibles et inaccessibles.
- [ ] Afficher un résumé du scan.
- [ ] Gérer les délais d'attente.
- [ ] Améliorer l'affichage des résultats.
- [ ] Exporter les résultats dans un fichier.

## 11. Avertissement

N'utilisez cet outil que sur des réseaux dont vous êtes propriétaire ou pour lesquels vous disposez d'une autorisation explicite.

## 12. Auteur

**NOUKOUKOU Sényényo Gianni Loïc**
Étudiant en Systèmes et Réseaux Informatiques.

---

*Projet personnel réalisé dans le cadre de l'apprentissage de Python et de l'automatisation des tâches réseau.*
