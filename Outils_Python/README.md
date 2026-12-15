A revoir

1. Présentation des outils.
2. Liste des notebooks.
3. Ordre d'utilisation.
4. Environnement Python et bibliothèques.
5. Consignes d'utilisation.

Outils Python – Lecture et traitement des données
1. Présentation
Il a pour objectif de faciliter la lecture, l'exploration, le diagnostic et le traitement des fichiers de données utilisés dans le projet.

2. Organisation des outils
Notebook	                    |  Description
______________________________|_________________________________________________________________________
00_disponibilite_RAM.ipynb	  |  Diagnostic des fichiers : existence, format, taille, nombre de lignes et de colonnes, temps de lecture et mémoire RAM disponible.
01_lecture_fichier.ipynb	    |  Lecture et exploration des fichiers de données, notamment CSV et ZIP.
02_traitement_donnees.ipynb	  |  Nettoyage, transformation et préparation des données pour les analyses.

3. Ordre d'utilisation
Les notebooks suivent une progression logique :

Étape 1 – Diagnostic des fichiers
Vérifier les caractéristiques des fichiers et les ressources informatiques disponibles avant leur manipulation.

Étape 2 – Lecture des fichiers
Importer les données, identifier leur structure et examiner les variables disponibles.

Étape 3 – Traitement des données
Nettoyer, transformer et préparer les données en vue de leur exploitation.

4. Environnement et bibliothèques
Les outils reposent sur Python et Jupyter Notebook.

Bibliothèques utilisées :

pandas : lecture et manipulation des données.
os : gestion des fichiers et des répertoires.
time : mesure des temps d'exécution.
psutil : suivi de la mémoire RAM.
zipfile : lecture des archives ZIP.
Installation des bibliothèques :


bash
pip install pandas psutil jupyter
5. Consignes d'utilisation
Vérifier le chemin d'accès aux fichiers avant de lancer un notebook.
Adapter le nom des fichiers aux données utilisées.
Vérifier les formats de fichiers pris en charge.
Exécuter les cellules dans l'ordre.
Conserver les notebooks d'origine et éviter d'écraser les versions communes.
Documenter les éventuelles modifications apportées aux outils.
