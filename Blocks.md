Les blocs sont des plugins fonctionnels représentant une fonctionnalité précise : texte, bannière, galerie, footer, liste, boutique, etc ...

Ces blocs héritent d'une configuration globale (surtout pour le thème) et peuvent être ajustés.

Exemple avec un bloc représentant un bloc de texte avec une image, à gauche ou à droite, un "image-text-block"

Structure de la configuration
=============================
```
{
     "config": {
          "content": {
               "type": "html",
               "editable": true,
               "params": {
                    
               },
               "default": "Lorem ipsum"
          },
          "logo": {
               "type": "image",
               "editable": true,
               "params": {
                    "resize": "200x200",
                    "crop": true,
                    "backgroundColor": "#fff",
                    "folder": "/images/logo",
                    "prefix": "test_"
               }
          },
          "logoSide": {
               "type": "select",
               "editable": false,
               "params": {
                    "choices": {
                         "left": "Gauche",
                         "right": "Droite"
                    }
               },
               "default": "left"
          }
     },
     "theme": {
          "background": "background",
          "font": "font"
     }
}
```

Types de configurations:
------------------------
| Type       | Description                                                         |
|------------|---------------------------------------------------------------------|
| text       | Un champ texte simple, sans formattage                              |
| html       | Un bloc HTML, formattable intégralement                             |
| image      | Une image, redimensionnable (ou pas)                                |
| file       | Un fichier à télécharger                                            |
| background | Configuration d'un fond : couleur, image, répétition, position, etc |
| font       | Configuration d'une police : police, taille, graisse, etc           |
| color      | Configuration d'une couleur simple                                  |
| bool       | Simple checkbox                                                     |
| select     | Liste déroulante                                                    |
| list       | Liste déroulante à choix multiple                                   |
| latlng     | Configuration d'une position gps                                    |
| date       | Configuration d'une date                                            |
| datetime   | Configuration d'une date avec heure                                 |
| time       | Configuration d'une heure                                           |
| money      | Configuration d'un montant                                          |
| int        | Configuration d'un nombre                                           |
| float      | Configuration d'un nombre à virgule flottante                       |
| collection | Configuration d'une collection à utiliser comme source de données   |
| field      | Configuration d'un champ à utiliser (possible de lier à la configuration de la collection) |
| email      | Configuration d'une adresse email (avec validation)                 |
| url        | Configuration d'une adresse web (avec validation)                   |

Structure de données de chaque bloc instancié
=============================================
```
{
     "id": "unique generated id",
     "type": "image-text-block",
     "config": {
         "content": "<p>Mon contenu</p>",
         "logo": "/images/logo/test_logo.png",
         "logoSide": "left"
     },
     "theme": {
         "background": {
              "overwrite": true,
              "color": "#000",
              "image": "/upload/bg.png",
              "repeat": "no-repeat",
              "position": "center center",
              "size": "cover"
         },
         "font": {
              "overwrite": true,
              "color": "#fff",
              "font": "'Open Sans', sans-serif",
              "weight": "300",
              "spacing": "1px",
              "size": "18px"
         }
     }
}
```