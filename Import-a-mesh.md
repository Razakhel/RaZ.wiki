Though the class Mesh is available, you should not use it directly. Because you can only include a shared pointer of a Mesh into a Model, you must use `Raz::MeshPtr` (which is basically a `std::shared_ptr<Raz::Mesh>`).

```cpp
#include "RaZ/Render/Mesh.hpp"

Raz::MeshPtr mesh = std::make_shared<Raz::Mesh>("cube.obj"); // Call std::make_shared to build it
```

_NB: As of now, RaZ can only import meshes from OFF & OBJ files._

Your mesh's data is now imported into your `mesh` and ready to be processed!