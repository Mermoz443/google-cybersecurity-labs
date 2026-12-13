# 📁 Gestion des répertoires et édition de fichiers sous Linux

**Module :** Outils de la profession : Linux et SQL (Certificat Google Cybersecurity)  
**Compétences :** Création et suppression de répertoires (`mkdir`, `rmdir`), manipulation de fichiers (`mv`, `rm`, `touch`), édition en ligne de commande (`nano`).

---

## 🎯 Objectif du laboratoire
En tant qu'analyste de sécurité, l'objectif était de réorganiser la structure du répertoire `/home/analyst` en créant et supprimant des dossiers, en déplaçant des rapports trimestriels vers leur emplacement approprié et en documentant les opérations effectuées à l'aide de l'éditeur `nano`.

---

## 🛠️ Tâches réalisées et commandes clés

### 1. Création et suppression de répertoires
Création d'un nouveau répertoire `logs` et suppression du dossier obsolète `temp` :
```bash
mkdir logs
rmdir temp
ls
```
* **Résultat :** Structure nettoyée contenant uniquement les trois répertoires actifs (`logs`, `notes`, `reports`).

### 2. Déplacement et suppression de fichiers
Déplacement du rapport `Q3patches.txt` de `notes` vers `reports` et suppression du fichier temporaire `tempnotes.txt` :
```bash
cd /home/analyst/notes
mv Q3patches.txt /home/analyst/reports/
rm tempnotes.txt
```
* **Résultat :** Le répertoire `reports` regroupe désormais l'ensemble des rapports trimestriels (`Q1patches.txt`, `Q2patches.txt`, `Q3patches.txt`).

### 3. Création et édition d'un fichier de suivi avec `nano`
Création d'un fichier vide `tasks.txt` dans `notes`, ajout d'une note de suivi via l'éditeur `nano`, puis vérification du contenu :
```bash
touch tasks.txt
nano tasks.txt
# Ajout du texte :
# Completed tasks
# 1. Managed file structure in /home/analyst
cat tasks.txt
```
* **Résultat :** Fichier `tasks.txt` créé, sauvegardé (`Ctrl + X`, `Y`, `Entrée`) et vérifié avec `cat`.

---

## 💡 Ce que j'ai retenu
* `rmdir` ne supprime qu'un répertoire vide, ce qui évite de supprimer accidentellement des données.
* La commande `mv` permet à la fois de déplacer un fichier vers un autre dossier et de le renommer.
* L'éditeur `nano` est indispensable pour modifier rapidement des fichiers de configuration ou de suivi directement depuis un terminal sans interface graphique.
* 
