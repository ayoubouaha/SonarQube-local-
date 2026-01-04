TP SonarQube – Analyse de Qualité de Code Java

## Objectif du TP

L’objectif de ce TP est de mettre en place SonarQube en local à l’aide de Docker, puis de l’utiliser pour analyser la qualité d’un projet Java Maven.
À la fin de ce TP, nous serons capables de :


##  Technologies utilisées

Docker / Docker Compose

SonarQube (Community Edition)

Java

Maven

JUnit & JaCoCo

Sonar Scanner

##  Résultats de l’analyse SonarQube

##  Image 1 – Exécution de l’analyse SonarQube

Cette capture montre l’exécution réussie de l’analyse SonarQube via Maven.
Le message ANALYSIS SUCCESSFUL confirme que le projet a été analysé correctement et que le rapport a été envoyé au serveur SonarQube local (http://localhost:9000).

<img width="1920" height="1022" alt="1" src="https://github.com/user-attachments/assets/1d09c7a5-f24c-4283-a950-78641bf548be" />


## Image 2 – Vue d’ensemble & Quality Gate

Cette vue correspond au dashboard principal du projet dans SonarQube.
On peut observer que le Quality Gate est Passed, ce qui signifie que toutes les conditions de qualité sont respectées :

<img width="1916" height="1007" alt="2" src="https://github.com/user-attachments/assets/00e37aca-1f9d-4f66-8c20-c58419820130" />


##  Image 3 – Détails des issues (Code Smells)

Cette capture affiche la liste des issues détectées dans le code source.
SonarQube signale ici des code smells, par exemple :

<img width="1920" height="950" alt="3" src="https://github.com/user-attachments/assets/c170a0cc-12db-41fe-b23a-d567680da2e4" />

