Présentation du projet :                                     
L’objectif de ce projet est d’exploiter un fichier CSV brut (animes.csv) pour en extraire des informations pertinentes. Le travail couvre l’ensemble du pipeline data : nettoyage des données, analyse exploratoire, visualisations et mise en place d’un modèle de classification permettant de prédire le succès d’un animé.

Technologies utilisées                                       
•	Python                                                      
•	Pandas : manipulation et nettoyage des données                                  
•	Matplotlib & Seaborn : visualisations graphiques                                                         
•	Scikit-learn : modélisation et classification (Random Forest)                                                        
•	WordCloud : génération de nuages de mots à partir des genres

Fonctionnalités du projet
1. Nettoyage des données (Data Cleaning)
Le jeu de données initial contient plusieurs incohérences. Le code permet de :
•	Convertir les notes et les dates dans des formats exploitables par Python
•	Extraire l’année de sortie et le genre principal à partir des tags
•	Supprimer les valeurs manquantes afin d’assurer la fiabilité des analyses

2. Analyse exploratoire et visualisations
Plusieurs graphiques ont été réalisés afin de mieux comprendre les données :
•	Top 10 des animés les mieux notés
•	Histogramme des notes pour observer leur répartition globale
•	Nuage de points analysant la relation entre le nombre d’épisodes et la note

3. Modélisation et classification
Une règle de classification a été définie :
Un animé est considéré comme excellent lorsqu’il obtient une note supérieure ou égale à 8.5.
Le modèle de classification repose sur :
•	Le studio de production
•	Le nombre d’épisodes
Un algorithme de Random Forest a été utilisé pour prédire si un animé peut être classé comme excellent ou non.

Lancer le projet
1.	Placer le fichier animes.csv dans le même dossier que le notebook.
2.	Installer les dépendances nécessaires :
3.	Ouvrir et exécuter le notebook Animes.ipynb.


Ce projet m’a permis de mieux comprendre la manipulation de données réelles et les étapes clés d’un projet de data science.

