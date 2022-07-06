### `gps-entity-place`

**Required**: yes  
**Max allowed per scene**: no limit

This component makes every entity GPS-trackable. It assignes a specific world position to the entity, so the user can see it when their phone is pointing to its position in the real world. If user is far from the entity, their will see it smaller. If it is too far, their will not see it at all.

It requires latitude and longitude as a single string parameter (example with `a-image` aframe primitive):

```HTML
<a-image color="yellow" gps-entity-place="latitude: <your-latitude>; longitude: <your-longitude>"/>
```
