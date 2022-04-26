RaZ supports two types of materials:
- Cook-Torrance (PBR (Physically-Based Rendering)), with the metallic/roughness workflow;
- Blinn-Phong ("classic" old-fashioned).

## [Cook-Torrance](https://en.wikipedia.org/wiki/Specular_highlight#Cook–Torrance_model)

### Textures

- Albedo, pure color without any simulation
- Emissive, representing areas that emit light
- [Normal map](https://en.wikipedia.org/wiki/Normal_mapping), simulating details by modifying the normals
- Metallic, representing areas that are metallic
- Roughness, representing areas that are relatively rough or smooth
- Ambient occlusion, simulating areas on which light is occluded by geometry

## [Blinn-Phong](https://en.wikipedia.org/wiki/Blinn–Phong_reflection_model)

### Textures

- Diffuse, base color texture
- Emissive, representing areas that emit light
- Ambient, minimal color to be displayed (even without any lighting)
- [Specular](https://en.wikipedia.org/wiki/Specularity), representing areas that reflect light
- [Transparency](https://en.wikipedia.org/wiki/Transparency_(graphic)), handling transparent areas (not effective yet)
- [Bump map](https://en.wikipedia.org/wiki/Bump_mapping), simulating details by displacing geometry (not effective yet)