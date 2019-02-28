**Important:** To compile the following code, you must link against RaZ and optionnally several dependencies as a library.

To use the rendering part (RenderSystem, Window, etc...), you must link your program with specific arguments. On Linux, you must specify `-lGL -lX11 -lXrandr -lXcursor -lXinerama -lXxf86vm -lpthread -ldl`. On Windows, only `-lRaZ -lopengl32` are required.

---

```cpp
#include <RaZ/RaZ.hpp>

// Creating an application
Raz::Application app;

// Adding a World to our Application, which reserves by default 10 entities
Raz::World& world = app.addWorld(Raz::World(10));

// To render a scene, you must add a RenderSystem which will handle the graphic processes
// Creating a RenderSystem with a window:
// - dimensions 800x600
// - entitled RaZ (optional parameter, default empty)
auto& renderSystem = world.addSystem<Raz::RenderSystem>(800, 600, "RaZ");

// Setting a shader program allowing the rendering of the models
// Passing the PBR fragment shader, we could indicate to use `blinn-phong.glsl` to use the standard shader
renderSystem.setProgram(Raz::ShaderProgram(Raz::VertexShader::create("../../shaders/vert.glsl"),
                                           Raz::FragmentShader::create("../../shaders/cook-torrance.glsl")));
```

Now that our base has been set up, we simply have to add entities to create our scene.

```cpp
// Adding a new entity with a Transform component, giving it position, rotation & scale. We can't render anything without it
Raz::Entity& mesh = world.addEntityWithComponent<Raz::Transform>();

// Adding a Mesh component, importing an OBJ file
mesh.addComponent<Raz::Mesh>("../../assets/meshes/ball.obj");

// We can eventually add a light source, otherwise our scene would be almost pitch black
// A Light is another entity with a Light component attached to it. Here we add a directional light to our scene
Raz::Entity& light = world.addEntityWithComponent<Raz::Transform>();
light.addComponent<Raz::Light>(Raz::LightType::DIRECTIONAL,   // Type
                               Raz::Vec3f({ 0.f, 0.f, 1.f }), // Direction
                               1.f,                           // Energy
                               Raz::Vec3f(1.f));              // Color (R/G/B)
```

To execute the application, you must simply loop onto its run method and let systems do the rest:

```cpp
while (app.run());
```

Here is our result:

<p align="center">
  <img src="https://i.imgur.com/3c1qAgo.png" alt="RaZ - Minimal demo render" height="550" />
</p>

This basic example is available in RaZ's repository as a [minimal demo](https://github.com/Razakhel/RaZ/blob/master/examples/minDemo.cpp).