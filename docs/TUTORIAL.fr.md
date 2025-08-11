# Tutoriel : Créer votre premier programme avec SoraMame Block

Ce tutoriel vous guidera à travers les étapes pour créer une page web contenant un éditeur de blocs SoraMame et un programme très simple : afficher une boîte de dialogue "Hello, World!".

## Objectif

L'objectif est de créer un fichier HTML (`example_simple.html`) qui ressemble à ceci :

*   Une barre de navigation avec un bouton "Run".
*   Une palette de blocs simple sur la gauche.
*   Une zone d'édition au centre avec un seul bloc `alert("Hello, World!");`.

## Prérequis

Aucun outil de développement complexe n'est nécessaire. Vous avez seulement besoin d'un éditeur de texte et d'un navigateur web.

## Étape 1 : La structure HTML de base

Commençons par une structure HTML vide. Créez un fichier nommé `example_simple.html` et ajoutez le code suivant :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="utf-8">
    <title>Exemple Simple - SoraMame Block</title>
</head>
<body>
    <!-- Notre contenu ira ici -->
</body>
</html>
```

## Étape 2 : Inclure les fichiers CSS et JavaScript

Pour que l'éditeur SoraMame fonctionne, nous devons inclure ses feuilles de style (CSS) et ses scripts (JavaScript). La plupart de ces fichiers se trouvent dans le dossier `lib/`.

Ajoutez les liens suivants dans la section `<head>` de votre fichier :

```html
<!-- CSS de base et pour le style -->
<link href="lib/css/bootstrap.min.css" rel="stylesheet">
<link href="lib/css/flat-ui.min.css" rel="stylesheet">
<link href="lib/css/soramame.block.css" rel="stylesheet">
```

Et ajoutez les scripts suivants juste avant la fin de la balise `</body>` :

```html
<!-- Scripts JavaScript (jQuery et l'éditeur de blocs) -->
<script src="lib/js/vendor/jquery.min.js"></script>
<script src="lib/js/bootstrap.min.js"></script>
<script type="text/javascript" src="lib/js/jquery-sortable.js"></script>
<script type="text/javascript" src="lib/js/soramame.block.js"></script>
```
*Note : Nous utilisons des chemins relatifs (`lib/...`) car notre fichier d'exemple `example_simple.html` se trouve à la racine du projet, et le dossier `lib` est un sous-dossier de la racine.*

## Étape 3 : Créer l'interface de l'éditeur

L'interface de l'éditeur est composée de trois parties principales :
1.  La barre de navigation (pour le bouton "Run").
2.  La palette de blocs (d'où vous glissez les blocs).
3.  La zone d'édition (où vous déposez les blocs).

Ajoutez ce code à l'intérieur de votre balise `<body>` :

```html
<!-- 1. Barre de navigation -->
<nav class="navbar navbar-inverse navbar-fixed-top">
    <div class="container-fluid">
        <div class="navbar-header">
            <a class="navbar-brand" href="#">Exemple Simple</a>
        </div>
        <ul class="nav navbar-nav">
            <!-- Le bouton "Run" qui exécute le code -->
            <li>
                <a href="#" onclick="SORAMAME_BLOCK.execCodeBlock(); return false;">
                    <span class="glyphicon glyphicon-play"></span> Run
                </a>
            </li>
        </ul>
    </div>
</nav>

<!-- Conteneur principal -->
<div class="container-fluid" style="padding-top: 60px;">
    <div class="row">
        <!-- 2. Palette de blocs -->
        <div class="col-xs-4">
            <h4>Palette</h4>
            <ol class="pallet-code block connect-area">
                <!-- Un bloc "alert" simple -->
                <li class="basic-block">
                    <div class="block-body">
                        alert(<span class="exp-body item1">"Message"</span>);
                    </div>
                    <div class="code-body">
                        alert(<span class="exp-body item1">"Message"</span>);
                    </div>
                </li>
            </ol>
        </div>

        <!-- 3. Zone d'édition -->
        <div class="col-xs-8">
            <h4>Zone d'édition</h4>
            <ol class="block connect-area serialize">
                <!-- Notre programme "Hello, World!" -->
                <li class="basic-block">
                    <div class="block-body">
                        alert(<span class="exp-body item1">"Hello, World!"</span>);
                    </div>
                    <div class="code-body">
                        alert(<span class="exp-body item1">"Hello, World!"</span>);
                    </div>
                </li>
            </ol>
        </div>
    </div>
</div>
```

## Étape 4 : Lancer et tester

C'est tout ! Enregistrez votre fichier `example_simple.html`.

Pour l'exécuter :
1.  Ouvrez le fichier `example_simple.html` directement dans votre navigateur web (Firefox, Chrome, etc.).
2.  Cliquez sur le bouton "Run" dans la barre de navigation.

Une boîte de dialogue devrait apparaître avec le message "Hello, World!".

Vous pouvez également glisser le bloc "alert" depuis la palette vers la zone d'édition pour voir comment l'éditeur fonctionne.

---

Ce tutoriel vous a montré comment mettre en place les composants essentiels de SoraMame Block pour créer un exemple fonctionnel minimal. Vous pouvez vous baser sur cette structure pour créer des programmes plus complexes.
