 [AR.js Documentation](https://ar-js-org.github.io/AR.js-Docs/location-based/#gps-camera)

# gps-camera

Ce composant active l'emplacement AR. Il doit être ajouté à l'`camera`. Il permet de gérer à la fois la position et la rotation de la caméra et il est utilisé pour déterminer où l'utilisateur pointe son appareil.

Par example:

```HTML
<a-camera gps-camera rotation-reader></a-camera>
```

De plus, comme vous pouvez le voir sur l'exemple ci-dessus, nous devons également ajouter `rotation-reader` pour gérer les événements de rotation. Voir [ici](https://aframe.io/docs/0.9.0/components/camera.html#reading-position-or-rotation-of-the-camera) pour plus de détails.

### Propriétés

| Property   | Description | Value par défaut |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| alert | Indique s'il faut afficher un message lorsque le signal GPS est sous le `positionMinAccuracy` | false |                                                                                                                                              
| positionMinAccuracy | Précision minimale autorisée pour le signal de position | 100 |
| minDistance | S'il est défini, les lieux dont la distance par rapport à l'utilisateur est inférieure à cette valeur ne sont pas affichés. Seule une valeur positive est autorisée. La valeur est en mètres. | 0 (désactivé) |
| maxDistance | S'il est défini, les lieux dont la distance par rapport à l'utilisateur est supérieure à cette valeur ne sont pas affichés. Seule une valeur positive est autorisée. La valeur est en mètres. | 0 (désactivé) |
| simulateLatitude | Ce réglage vous permet de simuler la latitude de la caméra, pour faciliter les tests. | 0 (désactivé)
| simulateLongitude | Ce réglage vous permet de simuler la longitude de la caméra, pour faciliter les tests. | 0 (désactivé)
| simulateAltitude | Ce réglage vous permet de simuler l'altitude de la caméra en mètres au-dessus du niveau de la mer, pour faciliter les tests. | 0 (désactivé)
| gpsMinDistance | Ce paramètre vous permet de contrôler la distance à laquelle la caméra doit se déplacer, en mètres, pour générer un événement de mise à jour GPS. Utile pour empêcher le « saut » du contenu augmenté en raison de petits changements de position fréquents. | 5 |
| gpsTimeInterval | Ce réglage vous permet de contrôler la fréquence d'obtention d'une nouvelle position GPS. Si une position GPS précédente est mise en cache, la position mise en cache sera utilisée plutôt qu'une nouvelle position si son "âge" est inférieur à cette valeur, en millisecondes. Ce paramètre est passé directement à la méthode de l'API Geolocation watchPosition(). | 0 (toujours utiliser la nouvelle position, non mise en cache)
 

# gps-entity-place

Ce composant rend chaque entité traçable par GPS. Cela attribue une position mondiale spécifique à une entité, afin que l'utilisateur puisse la voir lorsque son appareil pointe vers sa position dans le monde réel. Si l'utilisateur est loin de l'entité, celle-ci semblera plus petite. Si c'est trop loin, on ne le verra pas du tout.

Il nécessite la latitude et la longitude en tant que paramètre de chaîne unique (exemple avec a-image une primitive frame):

```HTML
<a-image gps-entity-place="latitude: <your-latitude>; longitude: <your-longitude>"/>
```

# ring

Ce composant permet de définir la forme de cursor.
### Propriétés

| Attribut | Cartographie des composants | Value par défaut |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| radiusInner | Rayon du trou intérieur de l'anneau. | 1 | 
| radiusOuter | Rayon du bord extérieur de l'anneau. | 1 | 
| segmentsTheta | Nombre de segments. Un nombre plus élevé signifie que l'anneau sera plus rond. | 32 | 
| segmentsPhi | Nombre de triangles dans chaque face définis par segmentsTheta. | 8 | 
| thetaStart | Angle de départ en degrés. | 0 | 
| thetaLength | Angle central en degrés. | 360 | 


# a-image

La primitive image montre une image sur un plan plat.
### Propriétés

| Attribut | Cartographie des composants | Value par défaut |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| color | material.color | #FFF | 
| height | geometry.height | 1 | 
| width | geometry.width | 1 | 
| metalness | material.metalness | 0 | 
| opacity | material.opacity | 1 | 
| repeat | material.repeat | None | 
| roughness | material.roughness | 0.5 | 
| segments-height | geometry.segmentsHeight | 1 | 
| segments-width | geometry.segmentsWidth | 1 | 
| shader | material.shader | flat | 
| side | material.side | front | 
| src | material.src | None | 
| transparent | material.transparent | true | 



