To import a Model, you must use the utility namespace `Raz::ModelLoader` and its function `importModel(const std::string& fileName)`. This creates a Model (containing the imported Mesh) that can be added later to your Scene.

```cpp
#include "RaZ/Render/Model.hpp"
#include "RaZ/Utils/ModelLoader.hpp"

Raz::ModelPtr model = Raz::ModelLoader::importModel("cube.obj"); // Call std::make_shared to build it
```

_NB: As of now, RaZ can only import meshes from OFF & OBJ files._

Since no filesystem is currently available, you must indicate in your files the relative paths (to your material file and textures) from your executable directory. As such, if you have a structure like the following:

```
bin/
    App.exe
assets/
    meshes/
        cube.obj
    materials/
        cube.mtl
    textures/
        tex.png
```

You **must** indicate the relative path from bin/ to what you're pointing to. For example, in your OBJ file, you have to write `../assets/materials/cube.mtl` as the path to your MTL file. Of course, you'll want to point the texture you want in the same fashion, so writing `../assets/textures/tex.png` in your MTL file will work.

_NB: As of now, RaZ supports only PNG images._