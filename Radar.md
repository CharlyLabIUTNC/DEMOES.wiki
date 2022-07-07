Caractéristiques de Radar:

Le radar représente une section séparée sur l'écran indiquant où se trouvent les POI autour de l’utilisateur. Chaque POI peut avoir une représentation dans l'élément radar, généralement indiquée par un petit point. Détecter des directions ainsi que l'orientation. Utiliser les coordonnées GPS de l’utilisateur pour les mettre en relation avec les coordonnées GPS des POI.


![unnamed](https://user-images.githubusercontent.com/108279518/177775141-780a8675-442d-470d-9369-1d193adea87c.gif)



| Property   | Description | Default Value |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| alert     | Whether to show a message when GPS signal is under the `positionMinAccuracy`                  | false |                                                                                                                                                                        | true          |
| positionMinAccuracy        | Minimum accuracy allowed for position signal    | 100 |
| minDistance        | If set, places with a distance from the user lower than this value, are not showed. Only a positive value is allowed. Value is in meters.    | 0 (disabled) |

Fonctionnalité transformPosition(data, curLatitude, curLongitude, dataTransform)
![carbon](https://user-images.githubusercontent.com/108279518/177798771-5a4fe6f3-2796-4a3f-b6f3-3d0d171b7ecf.png)

