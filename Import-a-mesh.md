To import a mesh, a Raz::Mesh component must be added to an entity. Importing a mesh can be done using `Raz::MeshFormat::load()`, available in `RaZ/Data/MeshFormat.hpp`. It automatically chooses the format from the file extension.

```cpp
#include <RaZ/Data/Mesh.hpp>
#include <RaZ/Data/MeshFormat.hpp>
#include <RaZ/Render/MeshRenderer.hpp>

// An Application & a World must have been created
// If not, refer to https://github.com/Razakhel/RaZ/wiki/Setting-up-a-project

Raz::Entity& mesh = world.addEntity();

// To import a mesh from a file, Raz::MeshFormat can be used. This returns
//  two objects which each have their own use
// Note that adding both is not strictly required. Add the Mesh only if you want
//  to manipulate its data, and/or the MeshRenderer only if you want to render it
auto [mesh, meshRenderer] = Raz::MeshFormat::load("cube.obj");
mesh.addComponent<Raz::Mesh>(std::move(mesh));
mesh.addComponent<Raz::MeshRenderer>(std::move(meshRenderer));

// Don't forget to add a Transform component so that the Mesh can be rendered
mesh.addComponent<Raz::Transform>(); // Default position is [0, 0, 0]
```

_NB: As of now, RaZ can only import meshes from OBJ, FBX & OFF files._