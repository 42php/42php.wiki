La DB sera dynamique, et l'utilisateur pourra créer des sources de données, directement depuis l'administration.

Chaque source de données sera une collection à part entière, ex: 

Collection "POI" : 
------------------
* name: string,
* position: latlng,
* enabled: bool,
* description: html,
* openings: subdocument:POI_Openings
* photos: subdocuments:POI_Photos

Collection "POI_Openings" : 
---------------------------
* monday: subdocument:POI_Day
* tuesday: subdocument:POI_Day
* thursday: subdocument:POI_Day
* friday: subdocument:POI_Day
* saturday: subdocument:POI_Day
* sunday: subdocument:POI_Day

Collection "POI_Day" : 
---------------------------
* opened: bool,
* from: time,
* to: time,
* from2: time,
* to2: time

Collection "POI_Photos" : 
---------------------------
* name: string,
* path: string,
* added: datetime, default at now,
* by: string,
* enabled: bool


Liste des types
===============
* string: 
* html: 
* addr:
* password:
* email: 
* int: 
* float: 
* money: 
* date: 
* datetime: 
* time: 
* bool: 
* latlng: 
* image:
* file:
* list:
* subdocument: 
* subdocuments: 

Configuration des types
=======================
Chaque type pourra avoir, à configurer : 
* Une valeur par défaut
* Une liste de choix possibles
* Un intervalle de choix possibles 
* Une taille pour redimensionner les images
* Un dossier différent pour l'upload de fichiers
* Une source de données pour les sous-documents
* Pour les sous-documents, si c'est une relation lien simple (pas de cascade, lien vers le document), une relation parent-enfant (cascade à la suppression / MàJ), etc