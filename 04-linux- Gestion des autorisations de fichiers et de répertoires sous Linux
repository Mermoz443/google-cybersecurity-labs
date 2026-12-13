# Labo 4 : Gestion des autorisations de fichiers et de répertoires sous Linux

## 📌 Objectif du laboratoire
Examiner et modifier les autorisations (lecture, écriture, exécution) des fichiers, des fichiers cachés et des répertoires sous Linux à l'aide de la ligne de commande Bash afin de restreindre les accès non autorisés et renforcer la sécurité du système.

## 🛠️ Environnement et outils utilisés
* **Système d'exploitation :** Linux (environnement Bash)
* **Utilisateur :** `researcher2` (membre du groupe `research_team`)
* **Commandes principales :** `cd`, `ls -l`, `ls -la`, `chmod`

---

## 📋 Étapes réalisées

### Tâche 1 : Vérifier les détails des fichiers et des répertoires
* Navigation vers le répertoire cible `/home/researcher2/projects` :
  ```bash
  cd projects
  ```
* Affichage des permissions détaillées des fichiers et répertoires visibles :
  ```bash
  ls -l
  ```
* Affichage de l'ensemble des fichiers, y compris les fichiers cachés (commençant par `.`) :
  ```bash
  ls -la
  ```
* **Constats :** Le groupe propriétaire des fichiers est `research_team`. Un fichier caché nommé `.project_x.txt` a été identifié dans le répertoire.

### Tâche 2 : Modifier les autorisations des fichiers
* **Correction des droits d'écriture pour les autres utilisateurs (`other`) :** Identification du fichier `project_k.txt` qui accordait un accès en écriture aux autres utilisateurs, puis retrait de cette permission :
  ```bash
  chmod o-w project_k.txt
  ```
* **Restriction d'accès sur un fichier confidentiel :** Vérification et suppression de l'accès en lecture pour le groupe sur le fichier `project_m.txt` afin que seul le propriétaire (`researcher2`) y ait accès :
  ```bash
  chmod g-r project_m.txt
  ```

### Tâche 3 : Modifier les autorisations sur un fichier caché
* Inspection des droits du fichier caché archivé `.project_x.txt` via `ls -la`.
* Retrait des droits d'écriture pour l'utilisateur et le groupe tout en conservant les droits de lecture pour le groupe :
  ```bash
  chmod u-w,g-w,g+r .project_x.txt
  ```

### Tâche 4 : Modifier les permissions des répertoires
* Vérification des autorisations du sous-répertoire `drafts` (le groupe `research_team` disposait du droit d'exécution `x`, lui permettant d'accéder au répertoire et à son contenu).
* Suppression de l'autorisation d'exécution pour le groupe afin de réserver l'accès exclusivement à `researcher2` :
  ```bash
  chmod g-x drafts
  ```

---

## 💡 Compétences acquises
* Lecture et interprétation de la chaîne de 10 caractères des permissions Linux (type de fichier, droits `u`, `g`, `o`).
* Application du principe du moindre privilège en modifiant les droits d'accès (`r`, `w`, `x`) avec la commande `chmod`.
* Sécurisation des fichiers cachés et restriction de la traversée des répertoires.
