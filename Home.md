`<!DOCTYPE html>
<html lang="fr">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Documentation JoomlaAPI Plugin pour ChatGPT</title>
    <link rel="stylesheet" href="styles.css"> <!-- Si vous avez un fichier CSS pour le style -->
</head>

<body>

    <header>
        <h1>JoomlaAPI Plugin pour ChatGPT</h1>
    </header>

    <section>
        <h2>Prérequis</h2>
        <ul>
            <li>Python 3.7+</li>
            <li>Bibliothèque <code>requests</code> pour Python</li>
            <li>Un site Joomla avec l'API Web activée</li>
            <li>Une clé API de Joomla valide</li>
        </ul>
    </section>

    <section>
        <h2>Installation</h2>
        <ol>
            <li>Clonez ce dépôt sur votre machine locale.
                <pre><code>git clone https://github.com/graphor99/JoomlaAPI-ChatGTP-Plugin.git</code></pre>
            </li>
            <li>Installez les dépendances nécessaires.
                <pre><code>pip install -r requirements.txt</code></pre>
            </li>
        </ol>
    </section>

    <section>
        <h2>Utilisation</h2>
        <p>Initialisez la classe <code>JoomlaAPI</code> avec votre clé API, l'URL de base de votre site Joomla et le chemin de base de l'API.</p>
        <pre><code>from JoomlaAPI import JoomlaAPI

joomla = JoomlaAPI(auth_apikey="VOTRE_CLÉ_API", base_url="http://example.com/joomla")
        </code></pre>
        <p>Utilisez les méthodes disponibles pour interagir avec l'API de Joomla.</p>
    </section>

    <section>
        <h2>Méthodes disponibles</h2>
        <ul>
            <li><code>create_article(title, content, category_id=2, alias=None)</code> : Crée un nouvel article dans Joomla.</li>
            <li><code>get_article(article_id)</code> : Récupère un article existant par son ID.</li>
            <!-- Ajoutez des descriptions pour les autres méthodes que vous avez implémentées. -->
        </ul>
    </section>

    <section>
        <h2>Contribuer</h2>
        <p>Les contributions sont les bienvenues ! N'hésitez pas à ouvrir des issues pour signaler des bugs ou suggérer des améliorations. Vous pouvez également ouvrir des pull requests pour proposer des modifications.</p>
    </section>

    <footer>
        <p>&copy; 2023 JoomlaAPI Plugin pour ChatGPT. Tous droits réservés.</p>
    </footer>

</body>

</html>
`