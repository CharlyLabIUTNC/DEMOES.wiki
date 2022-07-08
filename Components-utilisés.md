 [AR.js Documentation](https://ar-js-org.github.io/AR.js-Docs/location-based/#gps-camera)

# gps-camera

Ce composant active l'emplacement AR. Il doit être ajouté à l'`camera`. Il permet de gérer à la fois la position et la rotation de la caméra et il est utilisé pour déterminer où l'utilisateur pointe son appareil.

Par example:

```HTML
<a-camera gps-camera rotation-reader></a-camera>
```

De plus, comme vous pouvez le voir sur l'exemple ci-dessus, nous devons également ajouter `rotation-reader` pour gérer les événements de rotation. Voir [ici](https://aframe.io/docs/0.9.0/components/camera.html#reading-position-or-rotation-of-the-camera) pour plus de détails.

### Propriétés

| Property   | Description | Default Value |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| alert     | Indique s'il faut afficher un message lorsque le signal GPS est sous le `positionMinAccuracy` | false |                                                                                                                                                                        | true          |
| positionMinAccuracy        | Minimum accuracy allowed for position signal    | 100 |
| minDistance        | If set, places with a distance from the user lower than this value, are not showed. Only a positive value is allowed. Value is in meters.    | 0 (disabled) |

# gps-entity-place

Ce composant rend chaque entité traçable par GPS. Cela attribue une position mondiale spécifique à une entité, afin que l'utilisateur puisse la voir lorsque son appareil pointe vers sa position dans le monde réel. Si l'utilisateur est loin de l'entité, celle-ci semblera plus petite. Si c'est trop loin, on ne le verra pas du tout.

Il nécessite la latitude et la longitude en tant que paramètre de chaîne unique (exemple avec a-image une primitive frame):

```HTML
<a-image color="yellow" gps-entity-place="latitude: <your-latitude>; longitude: <your-longitude>"/>
```