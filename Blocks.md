Les blocs sont des plugins fonctionnels représentant une fonctionnalité précise : texte, bannière, galerie, footer, liste, boutique, etc ...

Ces blocs héritent d'une configuration globale (surtout pour le thème) et peuvent être ajustés.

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
                    "backgroundColor": "#fff"
               }
          }
     }
}
```