# 🔍 Analyse de logs et filtrage de fichiers sous Linux avec `grep`

**Module :** Outils de la profession : Linux et SQL (Certificat Google Cybersecurity)  
**Compétences :** Administration Linux, ligne de commande Bash, analyse de logs (`grep`), piping (`|`).

---

## 🎯 Objectif du laboratoire
En tant qu'analyste sécurité, l'objectif était d'extraire rapidement des événements critiques (erreurs serveur) et d'identifier des fichiers ou utilisateurs spécifiques dans un système Linux à l'aide de la commande `grep` et du chaînage de commandes (piping).

---

## 🛠️ Tâches réalisées et commandes clés

### 1. Extraction des messages d'erreur dans un journal serveur
Navigation vers le répertoire des logs et filtrage des entrées contenant le mot-clé `error` :
```bash
cd logs
grep error server_logs.txt
```
* **Résultat :** Identification de **6 entrées d'erreur** dans le fichier `server_logs.txt`.

### 2. Recherche de fichiers par chaîne de caractères
Utilisation du caractère pipe (`|`) pour rediriger la sortie de `ls` vers `grep` dans le répertoire `/home/analyst/reports/users` :
```bash
cd /home/analyst/reports/users
ls | grep Q1
ls | grep access
```
* **Résultat :** Identification de **3 fichiers** contenant `Q1` et **4 fichiers** contenant `access` dans leur nom.

### 3. Audit des comptes utilisateurs ajoutés et supprimés
Recherche ciblée à l'intérieur des fichiers de rapports utilisateurs :
```bash
grep jhill Q2_deleted_users.txt
grep "Human Resources" Q4_added_users.txt
```
* **Résultat :** Confirmation de la suppression de l'utilisateur `jhill` au T2 et extraction de la liste des nouveaux arrivants du département *Human Resources* au T4.

---

## 💡 Ce que j'ai retenu
* La syntaxe `grep <motif> <fichier>` permet d'isoler instantanément une anomalie dans des fichiers volumineux.
* L'utilisation des guillemets (`"Human Resources"`) est indispensable lorsqu'on recherche une expression contenant un espace.
* Le piping (`ls | grep ...`) permet de combiner plusieurs outils Linux pour affiner une recherche.
* 
