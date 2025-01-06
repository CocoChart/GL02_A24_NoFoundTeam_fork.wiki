# Fonctionnement de l'application
L'application est développée en JavaScript et séparée en 2 fichiers principaux

## parser.js
Ce fichier permet de générer un objet représentant un cours à partir d'un fichier d'extension .cru
Pour cela, il lit le fichier ligne par ligne en repérant las caractères spécifiques de la sémantique de données du fichier cru, définie dans le [cahier des charges](https://drive.google.com/file/d/1L5uby8bw0sJ85M3nuYX020e3dtGXyWy8/view).
Il ajoute ensuite cet objet a une liste de cours qui est retournée une fois l’entièreté du fichier lue.

## main.js
Ce fichier contient toutes les fonctions utilisées par l'application. La fonction `welcome`débute le programme en demandant le chemin d’accès des données, parse les fichiers fournis, puis appelle `MenuPrincipal`qui affiche le menu et appelle les autres fonctions selon le choix de l'utilisateur.
Chaque fonction est commentée avec son utilité et les informations supplémentaires si nécessaire (arguments, utilité des boucles...).

## Jeux de données fournis
Des jeux de données exemples sont présents dans le dossier SujetA_data et le fichier sample.cru. Ces données permettent de tester l'application, et peuvent être modifiées ou supprimées sans souci. 

#Pistes d'amélioration
Pour l'instant, l'application n'affiche pas d'erreur lorsqu'on lui fournit un fichier .cru non conforme, elle l'ignore simplement et continue de lire les données fournies. Il pourrait être intéressant d'au moins indiquer l'erreur à l'utilisateur pour éviter la confusion si un cours n'apparait pas.

