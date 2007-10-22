## Physics Engine

Warzone's physics engine is relative old compare to modern games,though it's still competitive and maybe superior to most of the RTS games up to date.
Acceleration and common properties:

Due to the limitations of hardware in late 20th,the acceleration and most physics properties are defined constants for different propulsions.

**Gravity:**

This is no 'real' gravity in Warzone,nothing is affected by/takes gravity into consideration when doing collision/move speed calculations,though projectile system uses a fixed constant gravity factor to emulate the trajectory of indirect fire projectile.

**'Weight':**

All components in Warzone has 'weight',the weight is a factor to determine how fast a unit can run on certain terrain types or how fast a turret can turn,again it's not real physics.

## Collision Detection:

**Units:**

All mobile units except projectile in Warzone uses Collision Radius(also aka Circular Collision) to test whether 2 objects are bumped into each other or not,like most other RTS games do.

**Projectiles:**

All projectiles in Warzone are 'real' projectiles with bounding box,though the collision detection is different between branch and trunk:

 * 1.x.x and 2.0 branch: All projectiles except Homing ones have a hit DICE(0 to 100),basically your unit will get hit even if the projectile misses your unit both visually and physically when DICE value is smaller than the weapon's accurancy.Homing ones will home forever unless the target dies/it hits the target(using bounding box).

 * trunk: All projectiles use bounding box to test collision and the hit DICE only affects the missed vector x,y length and whether to use target-prediction when firing projectile.Also extended the lifespan of projectiles a bit,so the projectiles can travel a bit further if it misses its target.
