# Labo 6 : Obtenir de l'aide dans la ligne de commande Linux

## 📌 Objectif du laboratoire
Apprendre à utiliser les outils d'aide intégrés à l'interpréteur de commandes Bash sous Linux (`whatis`, `man`, `apropos`) pour consulter la documentation des commandes, identifier leurs options et rechercher des commandes à partir de mots-clés.

## 🛠️ Environnement et outils utilisés
* **Système d'exploitation :** Linux (environnement Bash)
* **Commandes d'aide utilisées :** `whatis`, `man`, `apropos`
* **Commandes explorées :** `cat`, `head`, `useradd`, `rm`, `rmdir`, `groupadd`

---

## 📋 Étapes réalisées

### Tâche 1 : En savoir plus sur les commandes (`whatis`, `man`, `apropos`)
* **Obtenir une brève description :** Affichage d'un résumé rapide de la commande `cat` (qui renvoie *"concatenate files"*) :
  ```bash
  whatis cat
  ```
* **Consulter le manuel complet :** Ouverture de la page de manuel de `cat` pour identifier l'option permettant de numéroter les lignes de sortie (`-n` ou `--number`), puis fermeture avec la touche `q` :
  ```bash
  man cat
  ```
* **Rechercher par mots-clés :** Utilisation de `apropos` avec l'option `-a` (pour croiser tous les mots-clés) afin d'identifier la commande affichant le début d'un fichier (`head`) :
  ```bash
  apropos -a first part file
  ```

### Tâche 2 : Explorer les options de la commande `useradd`
* Consultation du manuel de `useradd` pour trouver l'option permettant de fixer une date d'expiration à un compte utilisateur temporaire (`-e`) :
  ```bash
  man useradd
  ```

### Tâche 3 : Différencier les commandes `rm` et `rmdir`
* Comparaison rapide des descriptions de `rm` et `rmdir` pour vérifier laquelle supprime uniquement les répertoires vides (`rmdir`) :
  ```bash
  whatis rm
  whatis rmdir
  ```

### Tâche 4 : Déterminer la commande à utiliser par mots-clés
* Recherche de la commande permettant de créer un nouveau groupe (`groupadd`) à l'aide de mots-clés ciblés :
  ```bash
  apropos -a create new group
  ```

---

## 💡 Compétences acquises
* Autonomie en environnement Bash grâce à la consultation des manuels (`man`) et des résumés (`whatis`).
* Recherche efficace de commandes inconnues par mots-clés avec `apropos -a`.
* Identification d'options spécifiques pour des tâches d'administration système (numérotation de lignes, expiration de compte).
* 
