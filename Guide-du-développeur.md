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

### 1. Gestion des fichiers `.cru`

- Ajouter une validation explicite pour confirmer que toutes les données attendues (salles, créneaux horaires) ont bien été chargées.  
- Générer des logs d’erreur détaillés en cas de fichiers non conformes, avec des messages spécifiques tels que :  
  - "Salle manquante"  
  - "Format de créneau invalide"  
- Proposer de continuer avec les fichiers exploitables même si certains sont invalides.  
- Fournir un rapport des statistiques d'importation, incluant :  
  - Le nombre de salles et créneaux chargés.  
  - Les erreurs rencontrées et les lignes problématiques.

### 2. Recherche de salles et créneaux

- **Chercher les salles libres pour un créneau horaire :**  
  - Ne pas exiger l'indication d'une capacité pour la recherche.  

- **Lister la capacité des salles libres :**  
  - Ajouter un tri par capacité (croissant ou décroissant).  
  - Fournir un récapitulatif des capacités, notamment la moyenne et la capacité totale.  

- **Rechercher les salles associées à un cours :**  
  - Ajouter une option pour visualiser rapidement les créneaux libres pour ce cours.  

- **Accéder aux créneaux d'une salle donnée :**  
  - Regrouper les créneaux horaires contigus (exemple : afficher "08:00-10:00" au lieu de deux lignes séparées).  
  - Ajouter un filtre pour trier par jour de la semaine.  

### 3. Exportation des données

- **Export iCalendar :**  
  - Indiquer explicitement le chemin du fichier exporté.  
  - Vérifier les permissions d’écriture dans le répertoire cible avant de commencer.  

### 4. Visualisation et analyse des données

- **Taux d’occupation des salles :**  
  - Intégrer des graphiques interactifs via une bibliothèque comme Vega-Lite pour une meilleure lisibilité.  
  - Générer un rapport détaillé en `.txt` ou `.csv` pour une analyse externe.  

- **Classement des salles :**  
  - Permettre de choisir l’ordre de tri (ascendant ou descendant).  
  - Ajouter un récapitulatif du nombre total de salles.  

- **Détection des conflits :**  
  - Afficher un résumé des conflits directement dans la console.  
  - Proposer une option pour afficher les conflits en détail avec des informations supplémentaires.  
