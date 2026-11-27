# La data au service du recrutement d'un club de football

**Quels indicateurs devraient guider le recrutement d'un club de football ?**

Projet de fin de formation Data Analyst — DataSuits × Université Paris 1 Panthéon-Sorbonne.
Auteur : Ismael MELLAH PADILLA.

---

## Le projet

Un club de football qui n'utilise pas encore la data veut savoir **quels indicateurs de match sont vraiment liés à la victoire**, et lesquels relèvent de la chance.

L'analyse porte sur **12 846 matchs de clubs** (44 compétitions, saisons 2024-2025 et 2025-2026).

## Les résultats principaux

- **Créer plus d'occasions que l'adversaire fait gagner.** Le pourcentage de victoires passe de **9 %** à **73 %** selon la différence d'xG.
- **La possession ne fait pas gagner.** Le pourcentage de victoires reste entre 35 % et 39 %, quelle que soit la possession.
- **Un xG d'avance compte beaucoup.** À xG égal, une équipe a 34 % de chances de gagner ; avec 1 xG d'avance, 58,5 %.
- **Sur une saison, l'xG explique 73 % des écarts de points.** +0,5 xG de différence par match ≈ +14 points sur 38 matchs.
- **L'xG prédit la saison suivante au moins aussi bien que le classement, et probablement mieux** (R² 0,41 contre 0,34 en validation croisée). Créer et limiter les occasions se répète d'une saison à l'autre ; la finition, beaucoup moins.

> **Ne pas recruter des buts. Recruter des occasions.**

![Pourcentage de victoires selon la différence d'xG et selon la possession](2_Analyse_Python/graphiques/xg_vs_possession.png)

## Le tableau de bord Power BI

![Tableau de bord, page 2](3_Dashboard_Power_BI/Capture2%20Recrutement.png)

La page 2 repère les équipes qui obtiennent moins de points que leur xG ne le prévoit : leurs joueurs sont souvent sous-évalués.

## Contenu du dépôt

| Dossier | Contenu |
|---|---|
| `1_Presentation` | Support de la soutenance (.pptx et .pdf) |
| `2_Analyse_Python` | Notebook, données brutes et nettoyées (CSV), graphiques (PNG) |
| `3_Dashboard_Power_BI` | Tableau de bord (.pbix), données Excel, thème (.json), captures |
| `4_Documents` | Rapport écrit et script de la présentation orale (PDF) |

## Outils

- **JupyterLab** : pandas, numpy, matplotlib, seaborn, scikit-learn, statsmodels (openpyxl pour l'export Excel)
- **Power BI Desktop**

## Reproduire l'analyse

1. Ouvrir `2_Analyse_Python/Data_Recrutement_Football_Analyse.ipynb` dans JupyterLab (le CSV doit rester dans le même dossier).
2. **Kernel → Restart Kernel and Run All Cells**.
3. Ouvrir `3_Dashboard_Power_BI/Data_Recrutement_Football_Dashboard.pbix` avec Power BI Desktop. Si « Actualiser » affiche une erreur : *Transformer les données → Paramètres de la source de données → Changer la source*, puis choisir les fichiers Excel du dossier.

## Données

- Source : [Football Matches Data From Soccerway](https://www.kaggle.com/datasets/omarameen99/football-matches-data-from-soccerway) (Kaggle, omarameen99), publié sous licence **Apache 2.0**. Les données ont été collectées par l'auteur du jeu de données sur le site Soccerway.
- Les fichiers `equipes_matchs_propre.csv`, `powerbi_matchs.xlsx` et `powerbi_saisons.xlsx` sont dérivés de ce jeu de données.
- Les données s'arrêtent au **14 avril 2026** : la saison 2025-2026 est en cours.

## Limites

- Données **par équipe**, pas par joueur : on sait quoi regarder lors du recrutement, pas quels joueurs recruter.
- Un lien statistique, pas une garantie.
- Échantillon modeste pour la comparaison entre deux saisons (216 équipes) : l'avantage de l'xG pour prédire la saison suivante est probable, mais pas démontré (intervalle à 95 % de l'écart de R² : −0,02 à +0,13).
- 2 saisons seulement, dont une en cours ; 17,6 % des matchs sans xG.
