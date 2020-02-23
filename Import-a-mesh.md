To import a mesh, a Raz::Mesh component must be added to an entity.

```cpp
#include <RaZ/Render/Mesh.hpp>

// An Application & a World must have been created
// If not, refer to https://github.com/Razakhel/RaZ/wiki/Setting-up-a-project

Raz::Entity& mesh = world.addEntity();
mesh.addComponent<Raz::Mesh>("cube.obj");

// Don't forget to add a Transform component so that the Mesh can be rendered
mesh.addComponent<Raz::Transform>(); // Default position is [0, 0, 0]
```

_NB: As of now, RaZ can only import meshes from OBJ, FBX & OFF files._

---

Concerning the OBJ/MTL import, the related features will be found relatively to the file. As such, writing `mtllib test.mtl` to reference the MTL file available in the same directory as the OBJ you're importing will work just fine. In the same way, if you want to reference in your MTL file the textures available in your `textures/` directory, writing `map_Kd textures/diffuse.png` is the way to go.

_NB: As of now, RaZ supports only PNG & TGA images._