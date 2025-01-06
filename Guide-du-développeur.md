# Fonctionnement de l'application

L'application est développée en JavaScript et séparée en deux fichiers principaux.



## `parser.js`

Ce fichier permet de générer un objet représentant un cours à partir d'un fichier d'extension `.cru`.  
Pour cela, il lit le fichier ligne par ligne en repérant les caractères spécifiques de la sémantique de données du fichier `.cru`, définie dans le [cahier des charges](https://drive.google.com/file/d/1L5uby8bw0sJ85M3nuYX020e3dtGXyWy8/view).  
Ensuite, il ajoute cet objet à une liste de cours qui est retournée une fois l’entièreté du fichier lue.



## `main.js`

Ce fichier contient toutes les fonctions utilisées par l'application.  
La fonction principale `welcome` débute le programme en :  
1. Demandant le chemin d’accès des données.  
2. Parse les fichiers fournis via le module `parser.js`.  
3. Appelle la fonction `MenuPrincipal` qui affiche un menu interactif permettant à l'utilisateur de naviguer entre les différentes fonctionnalités de l'application.  

Chaque fonction du fichier est documentée avec :  
- Son utilité.  
- Les arguments nécessaires (le cas échéant).  
- Une description des boucles ou traitements importants.  



## Jeux de données fournis

Des jeux de données exemples sont présents dans :  
- Le dossier **`SujetA_data`**  
- Le fichier **`sample.cru`**  

Ces fichiers permettent de tester l'application et peuvent être modifiés ou supprimés sans impact.  



## Pistes d'amélioration

Voici des pistes d'amélioration identifiées pour l'application :

1. **Gestion des erreurs pour fichiers `.cru` non conformes**  
   - Actuellement, l'application ignore silencieusement les erreurs lorsqu'un fichier `.cru` non conforme est fourni. Cela peut conduire à des cours manquants sans avertissement pour l'utilisateur.  
   - **Amélioration suggérée :** Ajouter une validation explicite des fichiers `.cru` lors de leur traitement et générer un rapport ou afficher un message d'erreur clair pour indiquer les lignes problématiques ou les raisons de l'échec.

2. **Tests pour les cas limites des données**  
   - Les tests actuels se limitent aux données valides. Il serait pertinent d'ajouter des jeux de données spécifiques pour tester les cas suivants :  
     - Fichiers `.cru` vides.  
     - Cours avec des champs manquants ou mal formatés.  
     - Données incohérentes (ex. : salle non définie ou double réservation).

3. **Rapports d'état après importation des données**  
   - Fournir un résumé à l’utilisateur après l'importation des données, comprenant :  
     - Le nombre de cours importés avec succès.  
     - Les lignes ignorées ou erronées avec une description concise de l'erreur.  
     - Une alerte si des champs critiques (ex. : salle ou horaires) sont absents.
