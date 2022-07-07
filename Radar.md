# Caractéristiques

1. Le radar représente une section séparée sur l'écran indiquant où se trouvent les POI autour de l’utilisateur. 

2. Chaque POI peut avoir une représentation dans l'élément radar, généralement indiquée par un petit point. 

3. Détecter des directions ainsi que l'orientation. Utiliser les coordonnées GPS de l’utilisateur pour les mettre en relation avec les coordonnées GPS des POI.


![unnamed](https://user-images.githubusercontent.com/108279518/177775141-780a8675-442d-470d-9369-1d193adea87c.gif)


# Points affichés
1. L’utilisateur correspond au point rouge, les établissements correspond aux points bleus.

2. Définis le rayon du cercle est 0.8km.

3. Calcule la distance entre le client et chaque université, si cette distance est inférieure au rayon, on garde sa position et on affiche un point bleu dans le cercle, sinon on affiche le point d’intérêt sur le bord du radar.

# Fonctionnalités
| Nom | Description | Default Value |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| transformPosition(data, curLatitude, curLongitude, dataTransform)     | Il permet de transformer tous les points d’intérêt à l'extérieur du radar pour afficher le point d’intérêt sur le bord du radar| 1 |                                                                                                                                                                        | 2          |
| clacDistance(lat1, lng1, lat2, lng2) | Il permet de calculer la distance entre l'utilisateur et l'Université | 100 |
| minDistance        | If set, places with a distance from the user lower than this value, are not showed. Only a positive value is allowed. Value is in meters.    | 3 |


