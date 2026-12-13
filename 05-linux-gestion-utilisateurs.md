# Labo 5 : Gestion des utilisateurs et des groupes sous Linux

## 📌 Objectif du laboratoire
Gérer le cycle de vie des accès utilisateurs sous Linux (création d'un compte, attribution de groupes principaux et secondaires, transfert de propriété d'un fichier et suppression propre d'un compte) à l'aide des privilèges `sudo` afin de contrôler l'authentification et les accès au système.

## 🛠️ Environnement et outils utilisés
* **Système d'exploitation :** Linux (environnement Bash)
* **Compte géré :** `researcher9`
* **Groupes concernés :** `research_team` (principal), `sales_team` (secondaire)
* **Commandes principales :** `sudo`, `useradd`, `usermod`, `chown`, `userdel`, `groupdel`

---

## 📋 Étapes réalisées

### Tâche 1 : Ajouter un nouvel utilisateur et définir son groupe principal
* Création du compte utilisateur `researcher9` pour un nouvel employé du département Recherche :
  ```bash
  sudo useradd researcher9
  ```
* Attribution du groupe `research_team` en tant que groupe principal (`-g`) :
  ```bash
  sudo usermod -g research_team researcher9
  ```
  *(Note : Il est également possible d'effectuer ces deux opérations en une seule commande avec `sudo useradd researcher9 -g research_team`).*

### Tâche 2 : Attribuer la propriété d'un fichier
* Transfert de la propriété du fichier `project_r.txt` vers le nouvel utilisateur `researcher9` à l'aide de `chown` :
  ```bash
  sudo chown researcher9 /home/researcher2/projects/project_r.txt
  ```

### Tâche 3 : Ajouter l'utilisateur à un groupe secondaire
* Suite à un changement de poste impliquant également le département Ventes, ajout de `researcher9` au groupe secondaire `sales_team` (`-a -G` pour ajouter sans écraser les groupes existants) :
  ```bash
  sudo usermod -a -G sales_team researcher9
  ```

### Tâche 4 : Supprimer un utilisateur et nettoyer son groupe par défaut
* Suppression du compte `researcher9` suite au départ de l'employé :
  ```bash
  sudo userdel researcher9
  ```
* **Constat :** Le système affiche un message indiquant que le groupe `researcher9` (créé automatiquement à la création de l'utilisateur) n'a pas été supprimé car il n'était plus le groupe principal.
* Nettoyage du groupe résiduel devenu inutile :
  ```bash
  sudo groupdel researcher9
  ```

---

## 💡 Compétences acquises
* Utilisation de `sudo` pour exécuter des tâches d'administration système.
* Gestion complète du cycle de vie des utilisateurs (`useradd`, `usermod`, `userdel`, `groupdel`).
* Distinction entre groupe principal (`-g`) et groupes secondaires (`-a -G`).
* Modification de la propriété des fichiers (`chown`) pour aligner les accès avec les responsabilités métier.
