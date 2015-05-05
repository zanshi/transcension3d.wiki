Welcome to the swag3d wiki!


## General Engine stuff

* [EntityX](https://github.com/alecthomas/entityx)
Entity-Component-System (ECS) library

##  [Patterns](//github.com/zanshi/swag3d/wiki/Patterns)

* [Game Loop](https://github.com/zanshi/swag3d/wiki/Patterns#game-loop)
* [Component](https://github.com/zanshi/swag3d/wiki/Patterns#component)
* [Update](https://github.com/zanshi/swag3d/wiki/Patterns#update)
* [Factory](https://github.com/zanshi/swag3d/wiki/Patterns#factory)


***

## [Engine structure](//github.com/zanshi/swag3d/wiki/Engine-structure)

## Physics

* [Gafferon Games](http://gafferongames.com/game-physics/) Crazy good articles on physics in gaming in general, as well as in 3D

## Rendering/Shading

* [Deferred Shading] (http://ogldev.atspace.co.uk/www/tutorial35/tutorial35.html)
* [Deferred Rendering in Killzone](http://www.slideshare.net/guerrillagames/deferred-rendering-in-killzone-2-9691589)
* [Ambient occlusion (SSAO)] (http://john-chapman-graphics.blogspot.se/2013/01/ssao-tutorial.html)
* [GPU Gems 1-3](https://developer.nvidia.com/gpugems/GPUGems/gpugems_pref01.html)
* [BSP Tree](http://web.cs.wpi.edu/~matt/courses/cs563/talks/bsp/bsp.html)

## Mat4x4 in Assimp/GLM/GLSL

Mat4 is 'row-major' in Assimp, which means that you access an element like so:
```c++
float element = my_matrix[row][column];
```

Mat4 is 'column-major' in GLM and GLSL, which means that you access an element like so:
```c++
float element = my_matrix[column][row];
```


## Windows build stuff
[Mingw32](http://www.drangon.org/mingw/)