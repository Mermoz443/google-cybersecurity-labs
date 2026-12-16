# Fiche mémo SQL — Google Cybersecurity Certificate

Synthèse du guide de référence SQL (*Tools of the Trade: Linux and SQL*, validé le 16 décembre 2026 avec **94,30 %**).

## 1. Interroger une base de données (`Query a database`)

| Mot-clé | Rôle | Obligatoire | Exemple |
| :--- | :--- | :--- | :--- |
| `SELECT` | Indique les colonnes à retourner (`*` pour toutes les colonnes) | Oui | `SELECT employee_id` / `SELECT *` |
| `FROM` | Indique la table à interroger | Oui | `FROM employees` |
| `ORDER BY` | Trie les lignes par ordre croissant (`ASC` par défaut) ou décroissant (`DESC`) | Non | `ORDER BY department` / `ORDER BY city DESC` |

Tri croissant par défaut sur une colonne, puis tri multi-colonnes (d'abord `country`, puis `city` pour un même pays) :

```sql
ORDER BY department ASC
ORDER BY country, city
```

## 2. Filtrer les requêtes (`Apply filters to SQL queries`)

`WHERE` introduit la condition de filtrage :

```sql
WHERE title = 'IT Staff'
```

### Opérateurs de comparaison

| Opérateur | Signification | Exemple |
| :--- | :--- | :--- |
| `=` | Égal à | `WHERE birthdate = '1980-05-15'` |
| `>` | Supérieur à | `WHERE birthdate > '1970-01-01'` |
| `>=` | Supérieur ou égal à | `WHERE birthdate >= '1965-06-30'` |
| `<` | Inférieur à | `WHERE date < '2023-01-31'` |
| `<=` | Inférieur ou égal à | `WHERE date <= '2020-12-31'` |
| `<>` | Différent de | `WHERE date <> '2023-02-28'` |
| `!=` | Différent de | `WHERE date != '2023-05-14'` |

### Opérateurs logiques et intervalles

| Opérateur | Rôle | Exemple |
| :--- | :--- | :--- |
| `AND` | Exige que les deux conditions soient vraies simultanément | `WHERE region = 5 AND country = 'USA'` |
| `OR` | Retient les lignes satisfaisant au moins une des deux conditions | `WHERE country = 'Canada' OR country = 'USA'` |
| `NOT` | Inverse une condition | `WHERE NOT country = 'Mexico'` |
| `BETWEEN` | Filtre des nombres ou des dates dans un intervalle inclusif (`valeur1 AND valeur2`) | `WHERE hiredate BETWEEN '2002-01-01' AND '2003-01-01'` |

### Recherche de motifs (`LIKE` et jokers)

```sql
WHERE title LIKE 'IT%'
WHERE state LIKE 'N_'
```

| Joker | Rôle | Motif | Correspondance |
| :--- | :--- | :--- | :--- |
| `%` | Remplace zéro, un ou plusieurs caractères | `'a%'` | `'a'` suivi de zéro ou plusieurs caractères |
| `%` | Remplace zéro, un ou plusieurs caractères | `'%a'` | Zéro ou plusieurs caractères suivis de `'a'` |
| `%` | Remplace zéro, un ou plusieurs caractères | `'%a%'` | `'a'` entouré de zéro ou plusieurs caractères de chaque côté |
| `_` | Remplace exactement un caractère | `'a_'` | `'a'` suivi d'un caractère |
| `_` | Remplace exactement un caractère | `'a__'` | `'a'` suivi de deux caractères |
| `_` | Remplace exactement un caractère | `'_a'` | Un caractère suivi de `'a'` |
| `_` | Remplace exactement un caractère | `'_a_'` | `'a'` entouré d'un caractère de chaque côté |

## 3. Joindre des tables (`Join tables`)

La colonne de liaison est précisée après le type de jointure avec `ON` et `=` :

| Type de jointure | Lignes retournées |
| :--- | :--- |
| `INNER JOIN` | Uniquement les lignes ayant une correspondance sur la colonne jointe dans les deux tables |
| `LEFT JOIN` | Toutes les lignes de la première table (`employees`, après `FROM`) et uniquement les correspondances de la seconde (`machines`) |
| `RIGHT JOIN` | Toutes les lignes de la seconde table (`machines`, après `RIGHT JOIN`) et uniquement les correspondances de la première (`employees`) |
| `FULL OUTER JOIN` | Toutes les lignes des deux tables |

```sql
SELECT *
FROM employees
INNER JOIN machines ON employees.device_id = machines.device_id;

SELECT *
FROM employees
LEFT JOIN machines ON employees.device_id = machines.device_id;

SELECT *
FROM employees
RIGHT JOIN machines ON employees.device_id = machines.device_id;

SELECT *
FROM employees
FULL OUTER JOIN machines ON employees.device_id = machines.device_id;
```

## 4. Effectuer des calculs (`Perform calculations`)

Fonctions d'agrégation placées après `SELECT` (retournent une valeur unique) :

| Fonction | Rôle | Exemple |
| :--- | :--- | :--- |
| `AVG` | Moyenne des valeurs numériques d'une colonne | `SELECT AVG(height)` |
| `COUNT` | Nombre d'enregistrements ayant une valeur dans la colonne | `SELECT COUNT(firstname)` |
| `SUM` | Somme des valeurs numériques d'une colonne | `SELECT SUM(cost)` |
