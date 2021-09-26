OBJ meshes can be imported using `Raz::ObjFormat::load()`, which returns both a Mesh and a MeshRenderer, and exported with `Raz::ObjFormat::save()`, both from `RaZ/Data/ObjFormat.hpp`.

```cpp
#include <RaZ/Data/ObjFormat.hpp>

auto [mesh, meshRenderer] = Raz::ObjFormat::load("path/to/mesh.obj");

// Adding the Mesh component is purely optional, unless you want to manipulate its data
// If you want to render the mesh, the MeshRenderer is however needed
entity.addComponent<Raz::Mesh>(std::move(mesh));
entity.addComponent<Raz::MeshRenderer>(std::move(meshRenderer));
```

---

RaZ handles some unofficial PBR tags for MTL files, as stated on [Wikipedia](https://en.wikipedia.org/wiki/Wavefront_.obj_file#Physically-based_Rendering) and [this blog post](http://exocortex.com/blog/extending_wavefront_mtl_to_support_pbr):

```
Pm/map_Pm     # metallic factor/metallic texture
Pr/map_Pr     # roughness factor/roughness texture
Ke/map_Ke     # emissive factor/emissive texture
norm          # normal map, same format as bump map
```

A material will be considered PBR (and thus should use the Cook-Torrance shader) if it contains one of the tags `Pm`, `map_Pm`, `Pr`, `map_Pr`. If none of those is stated, submeshes associated with the material will be rendered with the Blinn-Phong shader.