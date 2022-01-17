RaZ supports two types of materials: Blinn-Phong ("classic" old-fashioned) and Cook-Torrance (PBR (Physically-Based Rendering), with the metallic/roughness workflow).

## [Blinn-Phong](https://en.wikipedia.org/wiki/Blinn–Phong_reflection_model)

### Textures

- Diffuse, base color texture
- Ambient, minimal color to be displayed (even without any lighting)
- [Specular](https://en.wikipedia.org/wiki/Specularity), representing areas that reflect light
- Emissive, representing areas that emit light
- [Transparency](https://en.wikipedia.org/wiki/Transparency_(graphic)), handling transparent areas
- [Bump map](https://en.wikipedia.org/wiki/Bump_mapping), simulating details by displacing geometry (not effective yet)

## [Cook-Torrance](https://en.wikipedia.org/wiki/Specular_highlight#Cook–Torrance_model)

### Textures

- Albedo, pure color without any simulation
- [Normal map](https://en.wikipedia.org/wiki/Normal_mapping), simulating details by modifying the normals
- Metallic, representing areas that are metallic
- Roughness, representing areas that are relatively rough or smooth
- Emissive, representing areas that emit light
- Ambient occlusion, simulating areas on which light is occluded by geometry

## Specificities

Shader binding indices can be defined per texture, but RaZ's file importers automatically define default ones:

- Blinn-Phong:
  - Diffuse: `0`
  - Emissive: `1`
  - Ambient: `2`
  - Specular: `3`
  - Transparency: `4`
  - Bump map: `5`

- Cook-Torrance:
  - Albedo: `0`
  - Emissive: `1`
  - Normal map: `2`
  - Metallic: `3`
  - Roughness: `4`
  - Ambient occlusion: `5`

The default shaders use these indices for all textures. Keep that in mind!