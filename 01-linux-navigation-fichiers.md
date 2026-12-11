# 📂 Navigation et lecture de fichiers sous Linux

**Module :** Outils de la profession : Linux et SQL (Certificat Google Cybersecurity)  
**Compétences :** Système de fichiers Linux, chemins absolus et relatifs (`pwd`, `cd`, `ls`), lecture de fichiers (`cat`, `head`).

---

## 🎯 Objectif du laboratoire
En tant qu'analyste de sécurité, l'objectif était d'explorer l'arborescence d'un système Linux sans interface graphique, de localiser des répertoires sensibles (rapports utilisateurs et journaux système) et d'inspecter le contenu de fichiers pour en extraire des informations précises.

---

## 🛠️ Tâches réalisées et commandes clés

### 1. Identification du répertoire courant et de son contenu
Vérification du chemin actuel et affichage des dossiers présents à la racine du profil utilisateur (`/home/analyst`) :
```bash
pwd
ls
```
* **Résultat :** Répertoire de travail confirmé (`/home/analyst`) contenant 4 sous-répertoires (`logs`, `projects`, `reports`, `temp`).

### 2. Navigation entre répertoires (chemins relatifs et absolus)
Déplacement vers le dossier `reports` et listage de sa structure :
```bash
cd reports
# Ou avec un chemin absolu : cd /home/analyst/reports
ls
```
* **Résultat :** Découverte du sous-répertoire `users`.

### 3. Lecture complète d'un rapport d'accès utilisateur
Accès au dossier `users` et affichage intégral du fichier `Q1_added_users.txt` :
```bash
cd /home/analyst/reports/users
cat Q1_added_users.txt
```
* **Résultat :** Identification du département de l'utilisateur `aezra` (**Ressources humaines**) et de l'identifiant employé de `mreed` au service informatique (**1104**).

### 4. Inspection des premières lignes d'un journal serveur
Navigation vers le répertoire `logs` et lecture des 10 premières lignes du fichier `server_logs.txt` :
```bash
cd /home/analyst/logs
ls
head server_logs.txt
```
* **Résultat :** Détection de **3 messages d'avertissement** dans l'en-tête du journal serveur.

---

## 💡 Ce que j'ai retenu
* La différence entre un **chemin absolu** (qui part de la racine `/`) et un **chemin relatif** (qui part du dossier où l'on se trouve).
* L'utilité de `head` pour inspecter rapidement le début d'un fichier de log volumineux sans saturer le terminal.
* 
