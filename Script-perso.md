**Nom** : Hertmans

**Prénom** : Mathéo

**Classe** : 2TL1

Le script est disponible [ici](https://github.com/Matheo-hrts/Repo_Travaux_VDS/blob/main/Dev/Script_perso/script_csv.py)

Le README.md est disponible [ici](https://github.com/Matheo-hrts/Repo_Travaux_VDS/blob/main/Dev/Script_perso/README.md)

# Fonctionnalité

**Ce texte a été écrit avec l'aide de ChatGPT.**

Ce script Python est conçu pour gérer des fichiers CSV via une classe dédiée, `file_csv`. Il intègre des fonctions permettant d'écrire, de lire, de fusionner, de trier, et d’interagir avec des fichiers CSV. Chaque fonctionnalité est pensée pour être robuste, interactive, et extensible.

---

## **1. Structure générale et modularité**
Le script est encapsulé dans une **classe unique** (`file_csv`) qui regroupe toutes les fonctionnalités liées aux fichiers CSV. Cela permet une **modularité**, une **réutilisation facile**, et une meilleure lisibilité.

### **Caractéristiques générales :**
- **Gestion des erreurs :** Chaque action vérifie les préconditions (fichiers ou dossiers existants, formats valides, etc.) et gère les exceptions courantes (ex. `FileNotFoundError`, `IOError`).
- **Création automatique de dossiers :** Si un dossier nécessaire (ex. `CSV`, `merged_csv`, `sorted_csv`) n'existe pas, il est créé automatiquement.
- **Documentation :** Chaque action est documentée avec des préconditions (`PRE`), postconditions (`POST`), et exceptions possibles (`RAISE`).
- **Format :** Les fichiers CSV voulant être lu doivent être au format ``name,quantity,price,category``.
- **Interaction :** Les interactions avec l'utilisateur se feront via des ``input`` en console.

---

## **2. Fonctionnalités principales**

### **2.1. Écriture dans un fichier CSV**
**Action concernée : `write_csv`**

Cette action permet d’ajouter une ligne de données (`name`, `quantity`, `price`, `category`) dans un fichier CSV.

#### **Détails de l'implémentation :**
1. **Vérification et création du dossier :**
   - Vérifie si le dossier `CSV` existe.
   - Si non, il est créé avec `os.mkdir(directory)`.

2. **Ajout des données :**
   - Ouvre ou crée le fichier spécifié en mode **append** (`'a'`) avec encodage UTF-8.
   - Écrit les données dans une nouvelle ligne du fichier CSV sous le format :  
     `{name},{quantity},{price},{category}`.

3. **Gestion des erreurs :**
   - Si une erreur d'écriture survient, elle est capturée via une exception `IOError`.

#### **Cas d’usage :**
- Ajouter des produits à un fichier CSV existant.
- Créer dynamiquement un fichier CSV pour stocker des données.

---

### **2.2. Lecture d’un fichier CSV**
**Action concernée : `print_csv`**

Cette action affiche le contenu d’un fichier CSV ligne par ligne dans un format lisible.

#### **Détails de l'implémentation :**
1. **Ouverture et lecture du fichier :**
   - Utilise le module `csv.reader` pour parcourir chaque ligne du fichier.

2. **Affichage formaté :**
   - Pour chaque ligne, affiche un format structuré :  
     `line {i} : name = {name}, quantity = {quantity}, price = {price}, category = {category}`.

3. **Gestion des erreurs :**
   - Si le fichier n'existe pas, une exception `FileNotFoundError` est levée.

#### **Cas d’usage :**
- Vérifier rapidement le contenu d’un fichier CSV.
- Parcourir et lire des fichiers de données tabulaires.

---

### **2.3. Fusion de fichiers CSV**
**Action concernée : `merge_csv`**

Cette action fusionne tous les fichiers CSV d’un répertoire en un seul fichier.

#### **Détails de l'implémentation :**
1. **Validation des préconditions :**
   - Vérifie si le répertoire source (`directory`) existe.
   - Si aucun fichier CSV n'est trouvé, une exception `FileNotFoundError` est levée.

2. **Fusion des fichiers :**
   - Ouvre un fichier de sortie (`file_output`) en mode écriture (`'w'`).
   - Ajoute une ligne d’en-tête standard :  
     `name,quantity,price,category`.
   - Parcourt chaque fichier CSV du répertoire source et copie son contenu dans le fichier de sortie.

3. **Création automatique du répertoire de sortie :**
   - Si le répertoire `directory_output` n’existe pas, il est créé.

4. **Gestion des erreurs :**
   - Capture les erreurs liées aux fichiers manquants ou aux problèmes d’écriture.

#### **Cas d’usage :**
- Centraliser des données dispersées dans plusieurs fichiers CSV.
- Préparer des fichiers pour des analyses ou traitements ultérieurs.

---

### **2.4. Ajout interactif de données**
**Action concernée : `write_option`**

Cette action permet à l’utilisateur d’ajouter des données dans un fichier CSV via une entrée interactive.

#### **Détails de l'implémentation :**
1. **Demande de saisie utilisateur :**
   - L’utilisateur fournit une chaîne de caractères au format :  
     `file,name,quantity,price,category`.

2. **Validation de l'entrée :**
   - Vérifie que l’entrée contient au moins 5 arguments séparés par des virgules.
   - Si le format est incorrect, redemande une saisie valide.

3. **Écriture des données :**
   - Appelle la action `write_csv` pour ajouter les données au fichier.

#### **Cas d’usage :**
- Permettre une saisie rapide et dynamique sans modifier le script.

---

### **2.5. Tri d’un fichier CSV**
**Action concernée : `sort_csv`**

Cette action trie un fichier CSV selon une colonne spécifiée par l'utilisateur.

#### **Détails de l'implémentation :**
1. **Demande de saisie utilisateur :**
   - L’utilisateur spécifie la colonne pour le tri :  
     `name`, `quantity`, `price`, ou `category`.

2. **Validation et tri des données :**
   - Lit toutes les lignes du fichier CSV en tant que dictionnaires avec `csv.DictReader`.
   - Trie les lignes en fonction de la colonne choisie :
     - Si la colonne est numérique (`price` ou `quantity`), le tri se fait par conversion en `float`.
     - Sinon, le tri est lexicographique.

3. **Affichage et sauvegarde :**
   - Affiche les données triées dans le terminal.
   - Propose à l’utilisateur de sauvegarder les données triées dans un nouveau fichier CSV.

4. **Gestion des erreurs :**
   - Vérifie que le fichier d'entrée existe.
   - Capture les erreurs liées à une colonne invalide.

#### **Cas d’usage :**
- Trier des produits par prix ou quantité.
- Organiser les données par ordre alphabétique ou numérique.

---

### **2.6. Gestion des actions via ligne de commande**
**Action concernée : `what_to_do`**

Cette action est le point d'entrée du script. Elle permet de choisir une action parmi :
- `write` : Ajouter des données.
- `read` : Lire un fichier CSV.
- `merge` : Fusionner des fichiers CSV.
- `sort` : Trier un fichier CSV.

#### **Détails de l'implémentation :**
1. **Gestion des arguments :**
   - Utilise le module `argparse` pour accepter un argument (`action`) définissant l’opération à exécuter.

2. **Exécution des actions :**
   - Appelle l'action correspondante.

3. **Gestion des erreurs :**
   - Si une action invalide est fournie, affiche un message d'aide.

#### **Cas d’usage :**
- Simplifier l’utilisation du script via une interface en ligne de commande.
- Offrir un flux de travail interactif.

---

## **3. Points clés**
1. **Encapsulation dans une classe :** Toutes les fonctionnalités doivent être regroupées dans une classe pour favoriser la réutilisabilité.
2. **Gestion des dossiers :** Les dossiers (`CSV`, `merged_csv`, `sorted_csv`) doivent être créés automatiquement si nécessaires.
3. **Robustesse :** Prévoir des vérifications systématiques et gérer les erreurs via des exceptions.
4. **Interactivité :** Ajouter des entrées utilisateur et utiliser `argparse` pour une navigation simplifiée.
5. **Documentation :** Ajouter des docstrings claires décrivant chaque action.


# Rapport sur l'utilisation de l'IA

Pour m'épauler dans la construction de ce code j'ai utilisé ChatGPT l'IA LLM de OpenAI qui m'a principalement aider pour l'écriture de la fonction qui fusionne les différent fichier CSV se trouvant dans un même dossier ainsi que pour la fonction qui permet de trier le fichier fusionné sur base d'une colonne et il m'a aussi aider pour écrire les spécifications. 

Même si le code de celui-ci était fonctionnel je l'ai tout de même remodeler à droite à gauche lorsque je l'ai jugé nécéssaire pour l'adapter a ma vision ou a des fonctionnalité non précisé lors des prompts.

Dans l'ensemble l'aide fournie était plutôt bonne que ce soit pour des bouts de codes ou des explications sur des fonctionnalité un peu floue (comme par exemple l'utilisation de la bibliothèque CSV).

# Vidéo

La vidéo de démo est disponible [ici (Script Perso demo)](https://youtu.be/B1v26K8Sz3Y)