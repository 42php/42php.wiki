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
string: 
int: 
float: 
money: 
date: 
datetime: 
time: 
bool: 
latlng: 
subdocument: 
subdocuments: 