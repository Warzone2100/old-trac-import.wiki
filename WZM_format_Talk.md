Things that still need to be sorted out for WZM:
 * Defining the meaning of connectors. Some are weapon connectors, others connect to propulsion, and so on.

Ideas:
 * Define different frame sections for different events. For example "FRAMES 3 NORMAL" and "FRAMES 3 WALKING" for implementing cyborg walk.
 * Define textures for showing damage. This is not easily combined with the above, nor with team colours, though.

 * As an alternative to the above "different frame sections" idea, define an ANIMATIONS section and organise it like so:
```
ANIMATIONS 4
ANIMATION <insert event name string here>
FRAMES 20
 <frames here>
ANIMATION walking
```
