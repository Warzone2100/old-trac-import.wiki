## Units

All mobile units in Warzone 2100 except projectiles use Collision Radius (aka Circular Collision) to test whether two objects are bumped into each other or not which is often used in RTS games.

## Projectiles

All projectiles in Warzone 2100 are 'real' projectiles with bounding boxes though the collision detection is different between branch and trunk:

 * 1.x.x and 2.0 branch: All projectiles except homing ones have a hit DICE(0 to 100),basically your unit will get hit even if the projectile misses your unit both visually and physically when DICE value is smaller than the weapon's accuracy. Homing ones will home forever unless the target dies/it hits the target(using bounding box).

 * trunk and 2.1 branch: All projectiles use bounding boxes to test collision and the hit DICE only affects the missed vector x,y length and whether to use target-prediction when firing projectile. Also the lifespan of projectiles has been extended slightly, so the projectiles can travel a bit further if they miss their target.

[Category:Coding ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Coding#)
[Category:Development ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)
[Category:Code documentation ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Code_documentation#)
