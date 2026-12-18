# Inventaire et classification des ressources d'un réseau domestique

## Contexte et objectif
Dans le cadre de la gestion des actifs (*Asset Management*) appliquée à une petite entreprise opérant depuis un domicile, l'objectif de cette activité est de recenser les appareils connectés au réseau local, d'évaluer leur surface d'exposition (mode de connexion, données traitées, mesures de sécurité) et d'attribuer à chacun un niveau de sensibilité adapté.

---

## Inventaire des ressources numériques

| Ressource numérique | Accès réseau | Propriétaire | Emplacement | Notes de sécurité | Sensibilité |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Routeur réseau** *(référence)* | Constant | Propriétaire du domicile | Sur site | Utilise une fréquence dédiée aux appareils domestiques intelligents et une autre pour les autres équipements. | Confidentiel |
| **Ordinateur de bureau** *(référence)* | Régulier | Propriétaire du domicile | Sur site | Contient des informations sensibles (photos, fichiers) accessibles uniquement au propriétaire. | Confidentiel |
| **Smartphone invité** *(référence)* | Occasionnel | Invité | Sur site et hors site | Accède au réseau Wi-Fi invité sans accès aux ressources internes sensibles. | Public |
| **Imprimante** | Occasionnel | Propriétaire de l'entreprise | Sur site | Sert à l'impression de documents professionnels (factures, contrats). Connectée au réseau par câble Ethernet. | Interne |
| **Console de jeux** | Régulier | Propriétaire de l'entreprise | Sur site | Utilisée pour le divertissement ; stocke des identifiants sensibles (adresse e-mail, carte bancaire). Connectée en Wi-Fi. | Confidentiel |
| **Serveur** | Constant | Propriétaire de l'entreprise | Sur site | Stockage centralisé des données de l'entreprise ; connecté par câble Ethernet. Sécurisé par des mises à jour régulières et une restriction stricte des accès. | Restreint |

---

## Justification de la classification

* **Imprimante — Interne** : Traite des flux documentaires courants liés à l'activité de l'entreprise sans stockage permanent critique.
* **Console de jeux — Confidentiel** : Contient des données personnelles et financières (e-mail et carte bancaire) nécessitant un contrôle d'accès strict malgré son usage récréatif.
* **Serveur — Restreint** : Héberge les données vitales de l'organisation ; toute compromission de sa confidentialité, de son intégrité ou de sa disponibilité paralyserait l'activité.

---

## Compétences acquises
* Identification des points d'entrée potentiels sur un réseau domestique et professionnel hybride.
* Analyse des risques liés aux types de connexion (filaire Ethernet vs sans fil Wi-Fi) et aux données stockées.
* Application d'une grille de classification de la sensibilité (*Public*, *Interne*, *Confidentiel*, *Restreint*).
