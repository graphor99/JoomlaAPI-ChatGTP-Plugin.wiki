JoomlaAPI Plugin pour ChatGPT
Ce plugin permet d'intégrer l'API de Joomla avec ChatGPT, facilitant ainsi la création, la mise à jour et la récupération d'articles directement à partir de l'interface ChatGPT.

Prérequis
Python 3.7+
Bibliothèque requests pour Python
Un site Joomla avec l'API Web activée
Une clé API de Joomla valide
Installation
Clonez ce dépôt sur votre machine locale.

bash
Copy code
git clone https://github.com/graphor99/JoomlaAPI-ChatGTP-Plugin.git
Installez les dépendances nécessaires.

Copy code
pip install -r requirements.txt
Utilisation
Initialisez la classe JoomlaAPI avec votre clé API, l'URL de base de votre site Joomla et le chemin de base de l'API (si différent de la valeur par défaut).

python
Copy code
from JoomlaAPI import JoomlaAPI

joomla = JoomlaAPI(auth_apikey="VOTRE_CLÉ_API", base_url="http://example.com/joomla")
Utilisez les méthodes disponibles pour interagir avec l'API de Joomla. Par exemple, pour créer un article :

python
Copy code
response_article = joomla.create_article(
    title="Titre de l'article",
    content="Contenu de l'article",
    category_id=5
)
Méthodes disponibles
create_article(title, content, category_id=2, alias=None): Crée un nouvel article dans Joomla.
get_article(article_id): Récupère un article existant par son ID.
(Ajoutez des descriptions pour les autres méthodes que vous avez implémentées.)
Contribuer
Les contributions sont les bienvenues ! N'hésitez pas à ouvrir des issues pour signaler des bugs ou suggérer des améliorations. Vous pouvez également ouvrir des pull requests pour proposer des modifications.