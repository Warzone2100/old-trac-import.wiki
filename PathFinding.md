# Existing path-finding

The current path-finding uses an A* algorithm with chunks of the map divided into "zones" with several "gateways" that connect them to each other. For travel over longer distances, the code first finds a path to the nearest relevant gateway, then uses existing paths between the gateways to send the droid to the right zone, then calculates a path from that gateway and to the final destination.

# New path-finding

## Requirements
### Threading
For cleaner design and to make effective use of multiple CPUs, the design should be multithreaded, and scale with more threads for multiple cores.

Thus the path-finding code needs to:
 * live in a separate thread, decoupled from the rendering and game logic thread(s);
 * be built in such a way that it can easily be spread across multiple threads.

### No zones or gateways
While a neat hack, it turned out to be very hard to make zones and gateways correctly on maps. Even Pumpkin could not do it right.

Thus the path-finding code needs to:
 * perform path-finding on a per-tile basis rather than a per-zone basis.

 -> Zones also improve performance. Autodetecting zones might be an idea. --[DevUrandom ](https://github.com/Warzone2100/old-trac-import/wiki/User:DevUrandom#)

### Clean implementation
Code should be easy to maintain and understand.

Thus the path-finding code needs to:
 * be well-documented, i.e. have plenty of *descriptive* comments'.

### Speed
Needs to be fast. Should handle a hundred path calculations per second. Probably needs aggressive cacheing.

### Group moves
Since group movement is very frequently used, these should be optimized, and not run as many path-finding calls.

Thus the path-finding code needs to:
 * perform path-computations only once for a group of droids, rather than once for every droid in a group.
 * The route should be computed only for a single droid (i.e. the "master")
 * All other member droids of the group should then follow the "master"-droid

### Different terrain
Different terrain types and slope angles give different movement speed for different propulsion methods, and the code should take that into account.

## Design suggestion
We can cache path-finding calculations, so that units that need to go to the same destination from roughly the same source only have to "hook up" to the existing path using dijkstra's. This makes it easy to do group moves and multiple single moves. Also can use roughly the same destination, by doing dijkstra's from destination point. Just need to validate the path - assume that it is fastest for some time (5 of seconds or so) after having first been created, perhaps throw in obstacle avoidance using dijkstra's locally if obstructed. We need to take into account different movement/propulsion properties, eg wheel vs tracks vs hover. With group movement, movement speed/properties are specifically generalized, so this avoids this problem.

In order to avoid collisions with own (allied) units, path steps immediately in front of the unit should be reserved. Reserved tiles have a countdown, which adds to movement cost calculation of units trying to path-find their way through, and in any case they will not enter such tiles and will dijkstra their way out of them if standing on them. Should take into account the future path of the reservee, so that a units in its way are not pushed along the fast lane.

Since path-finding is really computationally intensive, and can easily be parallelized, it should use threads to utilize multiple cpu cores. The main thread should push jobs to work threads (1 + one per additional core over 2) when they are done to avoid having to use write locks anywhere. This means the path-finding code cannot process more than ( threads x game frames per second ) paths per second by design, but that is probably fine.

Procedure:
 * Start a dijkstra search from both source and destination points, alternating between them each step.
 * For each tile, check all cached paths with correct propulsion method, and see if one of their endpoints is equal to the just checked tile and the other endpoint is also checked on our other end. If so, first optimize the path found by moving from the endpoints down the path from each endpoint as long as this reduces its Manhattan distance and we do not move outside the checked area. Second, check if the new endpoints are closer in Manhattan distance to each other than our source and destination points. If so, use this path. If not, mark this path as checked and unusable for us this time.
 * If we did not find a cached path, eventually the two dijkstra searches will meet at some tile. Where it does, generate paths to from both endpoints and splice them to form an optimal, new path.

This design assumes that if an existing, valid and optimal path for a given propulsion has a closer Manhattan distance than our endpoints, it is also more optimal. This should be the case unless I have overlooked something.
