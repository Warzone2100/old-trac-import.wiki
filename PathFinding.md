## Existing path-finding

The current path-finding uses an A* algorithm with chunks of the map divided into "zones" with several "gateways" that connect them to each other. For travel over longer distances, the code first finds a path to the nearest relevant gateway, then uses existing paths between the gateways to send the droid to the right zone, then calculates a path from that gateway and to the final destination.

## New path-finding

Design criteria:
 * Threading: For cleaner design and make effective use of multiple CPUs, the design should be multithreaded, and scale with more threads for multiple cores.
 * No zones or gateways: While a neat hack, it turned out to be very hard to make zones and gateways correctly on maps. Even Pumpkin could not do it right.
 * Clean implementation: Code should be easy to maintain and understand.
 * Speed: Needs to be fast. Should handle a hundred path calculations per second. Probably needs aggressive cacheing.
 * Group moves: Since group movement if very frequently used, these should be optimized, and not run as many path-finding calls.
 * Different terrain: Different terrain types and slope angles give different movement speed for different propulsion methods, and the code should take that into account.
