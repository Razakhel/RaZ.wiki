RaZ handles some unofficial PBR tags for MTL files, as stated on [Wikipedia](https://en.wikipedia.org/wiki/Wavefront_.obj_file#Physically-based_Rendering) and [this blog post](http://exocortex.com/blog/extending_wavefront_mtl_to_support_pbr):

```
Pm/map_Pm     # metallic factor/metallic texture
Pr/map_Pr     # roughness factor/roughness texture
Ke/map_Ke     # emissive factor/emissive texture
norm          # normal map, same format as bump map
```

A material will be considered PBR (and thus should use the Cook-Torrance shader) if it contains one of the tags `Pm`, `map_Pm`, `Pr`, `map_Pr`. If none of those is stated, submeshes associated with the material will be rendered with the Blinn-Phong shader.