In RaZ, a Model is basically a class containing a Mesh and allowing transformations (translation, rotation, scale).

A Model is made almost the same way as a Mesh, except it is this time a unique pointer called with `Raz::ModelPtr` (equivalent to `std::unique_ptr<Raz::Model>`).

```cpp
#include "RaZ/Render/Model.hpp"

// Raz::MeshPtr mesh = [...];
Raz::ModelPtr model = std::make_unique<Raz::Model>(mesh); // Call std::make_unique to build it
```

Your `model` is now created and can be transformed the way you want it!