\# 🚦 Analyse des Comptages Routiers Permanents de Paris



!\[Python](https://img.shields.io/badge/Python-3.x-blue) !\[Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green) !\[Folium](https://img.shields.io/badge/Folium-Mapping-red) !\[Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)



\## 📌 Description

Analyse exploratoire des données de comptages routiers permanents de la Ville de Paris.

L'objectif est d'identifier les \*\*patterns de congestion\*\*, d'analyser les \*\*variations temporelles\*\* du trafic et de produire des \*\*visualisations interactives\*\*.



\## 🎯 Objectifs

\- Charger et nettoyer un dataset de 8,5 Go (par chunks mémoire)

\- Analyser les patterns temporels du trafic (heure, jour, semaine)

\- Identifier les points noirs de congestion

\- Produire une carte géographique interactive des zones congestionnées



\## 📂 Structure du projet

analyse-comptages-routiers-paris/

│

├── Analyse\_des\_comptages\_routiers.ipynb    # Notebook principal d'analyse

├── carte\_congestion\_paris\_interactive.html # Carte interactive Folium

├── .gitignore

└── README.md



\## 📊 Dataset

\- \*\*Source\*\* : https://opendata.paris.fr/explore/dataset/comptages-routiers-permanents/

\- \*\*Taille\*\* : \~8,5 Go (non inclus dans le repo)

\- \*\*Format\*\* : CSV, séparateur ;, encodage UTF-8

\- \*\*Colonnes clés\*\* : Identifiant arc, Libelle, Date et heure de comptage, Débit horaire, Taux d'occupation, État trafic, geo\_shape



\## 🛠️ Stack technique

| Librairie | Usage |

|-----------|-------|

| pandas | Chargement par chunks, nettoyage, analyse |

| numpy | Calculs statistiques |

| matplotlib / seaborn | Visualisations statiques |

| scikit-learn | Imputation des valeurs manquantes |

| folium | Carte interactive |



\## 🚀 Lancer le projet

1\. Cloner le repo

&#x20;  git clone https://github.com/Josue20232/analyse-comptages-routiers-paris.git



2\. Installer les dépendances

&#x20;  pip install pandas numpy matplotlib seaborn scikit-learn folium



3\. Télécharger le dataset depuis Open Data Paris

&#x20;  https://opendata.paris.fr/explore/dataset/comptages-routiers-permanents/



4\. Lancer le notebook

&#x20;  jupyter notebook Analyse\_des\_comptages\_routiers.ipynb

## 📈 Résultats clés

\- Dataset de 8,5 Go traité par chunks — 0 crash mémoire

\- Heures de pointe identifiées : 7h–9h et 17h–19h

\- Différence trafic semaine/weekend : \~25–35%

\- Carte interactive des tronçons permanents de Paris générée avec Folium



\## 👤 Auteur

\*\*LUABA Josué\*\* — Étudiant MSc Data Management, Aivancity Paris-Cachan

GitHub : https://github.com/Josue20232

LinkedIn : https://linkedin.com/in/josue-luaba

