# Labo 7 : Effectuer des requêtes SQL de base

## 📌 Objectif du laboratoire
Interroger la base de données `organization` sous MariaDB à l'aide des clauses `SELECT`, `FROM` et `ORDER BY` afin d'identifier les postes nécessitant une mise à jour et de repérer d'éventuelles anomalies dans les tentatives de connexion.

## 🛠️ Environnement et outils utilisés
* **SGBD :** MariaDB (connexion : `sudo mysql organization`)
* **Base de données :** `organization`
* **Tables analysées :** `machines` (`device_id`, `operating_system`, `email_client`, `OS_patch_date`, `employee_id`) et `log_in_attempts` (`event_id`, `username`, `login_date`, `login_time`, `country`, `ip_address`, `success`)
* **Mots-clés SQL :** `SELECT`, `FROM`, `*`, `ORDER BY`

---

## 📋 Étapes réalisées

### Tâche 1 : Récupérer les données des appareils
Extraction de l'ensemble des colonnes de la table `machines` (200 lignes renvoyées) :

```sql
SELECT *
FROM machines;
```

Sélection uniquement de l'identifiant du poste et du client de messagerie (3e ligne : `Email Client 2`) :

```sql
SELECT device_id, email_client
FROM machines;
```

Sélection du poste, du système d'exploitation et de la date du dernier correctif pour repérer les machines obsolètes (1re entrée : `2021-09-01`) :

```sql
SELECT device_id, operating_system, OS_patch_date
FROM machines;
```

### Tâche 2 : Enquêter sur l'activité de connexion
Vérification de la provenance géographique des connexions (aucune tentative depuis l'Australie) :

```sql
SELECT event_id, country
FROM log_in_attempts;
```

Extraction de l'utilisateur, de la date et de l'heure pour repérer les connexions nocturnes ou hors horaires (5e ligne : `jrafael`) :

```sql
SELECT username, login_date, login_time
FROM log_in_attempts;
```

Affichage complet de la table `log_in_attempts` :

```sql
SELECT *
FROM log_in_attempts;
```

### Tâche 3 : Trier les tentatives de connexion
Classement chronologique par date de connexion (1er enregistrement : `ivelasco`, le `2022-05-08`) :

```sql
SELECT *
FROM log_in_attempts
ORDER BY login_date;
```

Tri multi-colonnes par date puis par heure de connexion (1er enregistrement : `bsand`, à `00:19:11`) :

```sql
SELECT *
FROM log_in_attempts
ORDER BY login_date, login_time;
```

---

## 💡 Compétences acquises
* Extraction ciblée de colonnes ou d'une table complète avec `SELECT` et `FROM`.
* Tri chronologique simple et multi-colonnes avec `ORDER BY`.
* Recherche d'indicateurs de risque en sécurité : correctifs système anciens, pays inhabituels et horaires de connexion suspects.
