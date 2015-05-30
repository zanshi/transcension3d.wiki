Welcome to **Transcension3D**, the open source 3D game engine available on OS X, Linux and PC. It is written in C++ using OpenGL3.3 for rendering.

## About the engine

The core architecture is built around the Entity-Component-System pattern as implemented by the excellent open source library [EntityX](https://github.com/alecthomas/entityx/). It allows for 

## [Engine structure](//github.com/zanshi/swag3d/wiki/Engine-structure)

## Physics

* [Gafferon Games](http://gafferongames.com/game-physics/) Crazy good articles on physics in gaming in general, as well as in 3D

## Rendering/Shading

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
[Mingw32](http://www.drangon.org/mingw/), doesn't work at the moment though.