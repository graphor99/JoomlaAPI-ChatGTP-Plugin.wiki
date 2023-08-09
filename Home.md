
# JoomlaAPI-ChatGTP Plugin Documentation

Bienvenue dans la documentation du plugin JoomlaAPI-ChatGTP.

## Sommaire

- [Introduction](#introduction)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Fonctions disponibles](#fonctions-disponibles)
- [Support et contribution](#support-et-contribution)

## Introduction

Ce plugin permet d'interagir avec le CMS Joomla! via l'API Joomla. Il a été conçu pour être utilisé avec le modèle de langage ChatGTP d'OpenAI.

## Installation

1. Clonez le dépôt GitHub : `git clone https://github.com/graphor99/JoomlaAPI-ChatGTP-Plugin.git`
2. Naviguez vers le répertoire du projet : `cd JoomlaAPI-ChatGTP-Plugin`
3. Installez les dépendances nécessaires : `pip install -r requirements.txt`

## Utilisation

Pour utiliser ce plugin, importez la classe `JoomlaAPI` et initialisez-la avec votre clé API, l'URL de base et le chemin de base (facultatif) :

```python
from JoomlaAPI import JoomlaAPI

joomla = JoomlaAPI(auth_apikey="YOUR_API_KEY", base_url="YOUR_BASE_URL")
```

## Fonctions disponibles

- `create_article(title, content, category_id, alias)`: Crée un nouvel article.
- `create_category(title, alias, parent_id)`: Crée une nouvelle catégorie.
- `get_category(category_id)`: Récupère les détails d'une catégorie spécifique.
- ... [Listez toutes les autres fonctions disponibles]

## Support et contribution

Si vous rencontrez des problèmes ou si vous souhaitez contribuer au projet, veuillez ouvrir un problème ou une pull request sur GitHub.
