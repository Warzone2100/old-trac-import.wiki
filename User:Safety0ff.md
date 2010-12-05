[[TOC]]
## Grumblings
* The script system needs to be redone from scratch, it has quite a few oddities. Redoing it from scratch doesn't look like it would be too difficult to do.
* Code that uses stats repeats pointer math all over the place instead of using the accessor functions.
* The resource system and all the other Bison & flex stuff are pains to work with.
* The mod system is more or less passive and delegates the majority of the functionality to PHYSFS.
* HCI should probably be split into logically units rather than being a 7k LOC colossus.
* The widget code could really benefit of being converted to OO/C++ (along with most of the other code...)
* I'd like to see more memory pools.
## Musings
* It would be nice to use graphics code from a open-source 3D engine rather than re-inventing the wheel.
* I had started making a CMake build system which I should get back to working on (one of these days...)
