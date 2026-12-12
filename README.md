# projet-campus-sans-tabac-rd
Analyse statistique d'une enquête universitaire

# Campus Sans Tabac – Analyse statistique d'une enquête universitaire

**Projet de Master 2 – Statistiques Appliquées et Analyse Décisionnelle | Université de Caen Normandie | 2025-2026**
R • Statistiques descriptives • Tests du khi-deux et de Fisher • LaTeX

---

## Contexte

Projet réalisé en groupe de trois étudiantes, pour une commanditaire réelle (chargée de mission Sport & Santé), dans le cadre de la démarche « Campus sans tabac ».
L'objectif : analyser les pratiques tabagiques des usagers de trois établissements d'enseignement supérieur à Alençon (UNICAEN, IFRES, ISPA) et leur opinion sur la mise en place d'un campus sans tabac, afin d'aider à la décision.

- **Population concernée :** 1 764 étudiants et personnels
- **Répondants :** 452 (taux de participation de 25,6 %)

---

## Démarche

- **Préparation des données** : vérification des doublons et des valeurs aberrantes, recodage des variables, création de nouvelles variables (âge, classes d'âge).
- **Analyse descriptive** : tris à plat et tris croisés selon le campus, le sexe, le statut (étudiant / personnel) et le statut tabagique.
- **Tests statistiques** : tests du khi-deux d'indépendance et test exact de Fisher (pour les petits effectifs).
- **Analyse textuelle** : nuage de mots à partir des réponses libres.
- **Restitution** : rapport rédigé en LaTeX, avec tableaux et graphiques.

---

## Principaux résultats

- **83,8 %** des répondants déclarent ne pas fumer.
- **Plus de 3 répondants sur 4** déclarent être exposés au tabagisme passif sur le campus, au moins rarement.
- Seuls **41,2 %** connaissent le dispositif « Campus sans tabac », avec de fortes différences entre les campus.
- **80,3 %** sont favorables à un campus sans tabac. L'opinion varie significativement selon le campus et le statut tabagique (khi-deux, p = 0,007).
- Les **entrées des bâtiments** sont le lieu le plus cité où les personnes fument (92 %).

**Recommandations :** renforcer l'information sur le dispositif, proposer un accompagnement au sevrage (consultations gratuites, Mois sans tabac) et adapter les actions à chaque campus.

---

## Quelques visualisations

### Opinion sur la mise en place d'un campus sans tabac
![Opinion sur le campus sans tabac](images/opinion.png)

### Exposition au tabagisme passif, globale et par campus
![Exposition au tabagisme passif](images/tabagisme_passif.png)

### Connaissance du dispositif selon le campus
![Connaissance du dispositif](images/connaissance.png)

### Endroits du campus où les personnes fument
![Lieux de consommation](images/lieux.png)

### Analyse textuelle des réponses libres
![Nuage de mots](images/nuage_mots.png)

---

## Outils

| Outil | Utilisation |
|---|---|
| **R** | Nettoyage, analyses statistiques et graphiques |
| **LaTeX** | Rédaction du rapport |

---

## Confidentialité

Les données brutes de l'enquête ne sont pas publiées. Ce dépôt présente uniquement une synthèse de la démarche, des résultats et quelques visualisations.

---

## À propos

**Celia Issaoun** – Data Analyst Junior
Master 2 Statistiques Appliquées et Analyse Décisionnelle – Université de Caen Normandie

- GitHub : https://github.com/celia-issaoun
- Portfolio : https://celia-issaoun.github.io/
