A render graph organizes render passes. This allows to perform deferred rendering, applying post effects over the scene.

A RenderSystem always has its own RenderGraph, which must be used directly.

```cpp
#include <RaZ/Render/RenderGraph.hpp>

Raz::RenderGraph& renderGraph = renderSystem.getRenderGraph();
```

Textures must be declared within the render graph, with the necessary width, height, binding index, colorspace & data type. Technically any texture can be used, but doing this makes their lifetime dependent on the graph's.
```cpp
// A depth buffer always has a floating-point data type; no need to specify one
const Raz::Texture& depthBuffer = renderGraph.addTextureBuffer(window.getWidth(), window.getHeight(),
                                                               Raz::ImageColorspace::DEPTH);
const Raz::Texture& colorBuffer = renderGraph.addTextureBuffer(window.getWidth(), window.getHeight(),
                                                               Raz::ImageColorspace::RGBA, Raz::ImageDataType::FLOAT);
const Raz::Texture& normalBuffer = renderGraph.addTextureBuffer(window.getWidth(), window.getHeight(),
                                                                Raz::ImageColorspace::RGB, Raz::ImageDataType::BYTE);

// The geometry pass will write to the three textures
geometryPass.addWriteTexture(depthBuffer);
geometryPass.addWriteTexture(colorBuffer);
geometryPass.addWriteTexture(normalBuffer);

// Adding a following SSAO pass, which will run the given shader
Raz::RenderPass& ssaoPass = renderGraph.addNode(Raz::FragmentShader("ssao.frag"));

// This pass will read from the three previously declared textures. The given strings are the shader's uniforms' names
ssaoPass.addReadTexture(depthBuffer, "uniSceneBuffers.depth");
ssaoPass.addReadTexture(colorBuffer, "uniSceneBuffers.color");
ssaoPass.addReadTexture(normalBuffer, "uniSceneBuffers.normal");

// Passes are depending on each other: the SSAO pass will be executed right after the geometry one
geometryPass.addChildren(ssaoPass);

// A final texture is created & added as the SSAO's write texture
const Raz::Texture& ssaoBuffer = renderGraph.addTextureBuffer(window.getWidth(), window.getHeight(), Raz::ImageColorspace::RGBA);
ssaoPass.addWriteTexture(ssaoBuffer);

// A final pass is created, which will apply a blur on the scene; it will read from the previously written texture
Raz::RenderPass& blurPass = renderGraph.addNode(Raz::FragmentShader("blur.frag"));
blurPass.addReadTexture(ssaoBuffer, "uniBuffer");

// Each pass contains its own ShaderProgram, which can be used to send uniforms
blurPass.getProgram().sendUniform("uniKernelSize", 2);

// Finally, the blur pass will follow the SSAO one
ssaoPass.addChildren(blurPass);

```

The setup is now complete, this last pass' output will be displayed!

## Important note

**TL;DR**: Assign only with `addParents/Children()` direct execution dependencies, not buffer dependencies!

Please do keep in mind that a pass executes its children right after it is done. That means you should **only indicate direct dependencies**:
```
     / C \
A - B     E
     \ D /
```
This will execute in order: A, B, C, D then E. E may use output buffers from A, but you should _only_ indicate this through read buffers, **not** dependency. If you do, your graph will be as follows:
```
 /-------\
A   / C - E
 \ B     /
    \ D /
```
This will execute in order: A, B, **E** (:warning:), C then D. This is obviously not what we want.