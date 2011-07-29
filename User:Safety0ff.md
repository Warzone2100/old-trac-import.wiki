[[TOC]]
### TODO
* [OpenGL and renderer refactoring/cleanup](https://github.com/Safety0ff/warzone2100/commits/graphicsfix):
  * Finish integrating new camera class:
   * Change terrain culling.
   * Pass around const references of the class instance to different rendering functions for camera relative rendering.
  * Add automatic far depth value adjustement so that zooming looks right (might require changing camera interface).
  * Use pointtree instead of looping over all units.
* Fix audio system.
* Finish CMake build system:
 * Add stack option checking.
 * Build data archives.
 * Tweak translation build dependency ordering.
### WMIT TODO
* Recode using assimp
* Implement vertex re-ordering.
* Apply transformations before saving models.
* Command line interface
* Implement tons of unfinished stuff.
