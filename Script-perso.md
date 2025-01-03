**Nom** : Hertmans

**Prénom** : Mathéo

**Classe** : 2TL1

Le script est disponible [ici](https://github.com/Matheo-hrts/Repo_Travaux_VDS/blob/main/Dev/Script_perso/script_csv.py)

Le README.md est disponible [ici](https://github.com/Matheo-hrts/Repo_Travaux_VDS/blob/main/Dev/Script_perso/README.md)

# Fonctionnalité

Ce code consiste en un cours programme qui a pour but de pouvoir lire/écrire/fusionner/trier des fichier CSV pour ce faire une classe ``file_csv()`` a été créer avec plusieurs méthode chacunes faisant une des actions mentionnée plus tôt et une dernière méthode pour pouvoir choisir ce qu'on compte faire. Les différentes méthodes sont les suivantes : 

- write_csv : qui consiste a écrire une ligne dans un fichier csv et le créer si il n'existe pas.
- print_csv : qui consiste a lire un fichier csv avec sont chemin d'accès passer en paramètre.
- merge_csv : qui consiste a récupérer tout les fichier csv du dossier ``CSV/`` (si celui-ci n'existe pas le programme renvera une erreur et de même si il ne contient aucun fichier csv) et les fusionnes en un seul dans le fichier ``merged_csv/merge.csv`` si le dossier ou le fichier n'existe pas ils seront créer par le programme.
- write_option() qui s'occupe de prompt l'utilisateur et gère les choix de celui-ci.
- sort_csv() qui consiste a trier le fichier ``merge.csv`` sur le colonne choisie et a creer ou non un fichier avec le tri effectuer.
- what_to_do() qui consiste a utiliser argparse pour choisir quoi faire au lancement du script (les choix sont : read, write, merge, sort).

# Rapport sur l'utilisation de l'IA

Pour m'épauler dans la construction de ce code j'ai utilisé ChatGPT l'IA LLM de OpenAI qui m'a principalement aider pour l'écriture de la fonction qui fusionne les différent fichier CSV se trouvant dans un même dossier ainsi que pour la fonction qui permet de trier le fichier fusionné sur base d'une colonne et il m'a aussi aider pour écrire les spécifications. 

Même si le code de celui-ci était fonctionnel je l'ai tout de même remodeler à droite à gauche lorsque je l'ai jugé nécéssaire pour l'adapter a ma vision ou a des fonctionnalité non précisé lors des prompts.

Dans l'ensemble l'aide fournie était plutôt bonne que ce soit pour des bouts de codes ou des explications sur des fonctionnalité un peu floue (comme par exemple l'utilisation de la bibliothèque CSV).

# Vidéo

La vidéo de démo est disponible [ici (TP07 Fraction demo)](https://youtu.be/U_tE7JU8GRk)