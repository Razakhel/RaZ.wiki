To import a Model, you must use the static function `Raz::Model::import(const std::string& filePath)`. This creates a Model (containing the imported Mesh) that can be added later to your Scene.

```cpp
#include "RaZ/Render/Model.hpp"

Raz::ModelPtr model = Raz::Model::import("cube.obj");
```

_NB: As of now, RaZ can only import meshes from OBJ, FBX & OFF files._

The related features will be found relatively to the file. As such, writing `mtllib test.mtl` to reference the MTL file available in the same directory as the OBJ you're importing will work just fine. In the same way, if you want to reference in your MTL file the textures available in your `textures/` directory, writing `map_Kd textures/diffuse.png` is the way to go.

_NB: As of now, RaZ supports only PNG images._