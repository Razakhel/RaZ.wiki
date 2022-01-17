A render graph organizes render passes. This allows to perform deferred rendering, applying post effects over the scene.

A RenderSystem always has its own RenderGraph, which must be used directly.

```cpp
#include <RaZ/Render/RenderGraph.hpp>

Raz::RenderGraph& renderGraph = renderSystem.getRenderGraph();
```

Textures must be declared within the render graph, with the necessary width, height, binding index, colorspace & data type. Technically any texture can be used, but doing this makes their lifetime dependent on the graph's.
```cpp
// A depth buffer always has a floating-point data type; no need to specify one
const Raz::Texture& depthBuffer = renderGraph.addTextureBuffer(window.getWidth(),
                                                               window.getHeight(),
                                                               Raz::ImageColorspace::DEPTH);

const Raz::Texture& colorBuffer = renderGraph.addTextureBuffer(window.getWidth(),
                                                               window.getHeight(),
                                                               Raz::ImageColorspace::RGBA,
                                                               Raz::ImageDataType::FLOAT);

const Raz::Texture& normalBuffer = renderGraph.addTextureBuffer(window.getWidth(),
                                                                window.getHeight(),
                                                                Raz::ImageColorspace::RGB,
                                                                Raz::ImageDataType::BYTE);
```

Next, we need to get the geometry pass from the render graph, and tell it we will write to the three textures.
```cpp
Raz::RenderPass& geometryPass = renderGraph.getGeometryPass();

geometryPass.addWriteTexture(depthBuffer);
geometryPass.addWriteTexture(colorBuffer);
geometryPass.addWriteTexture(normalBuffer);
```

We then add a following render pass, which will run the given shader. This pass will read from the three previously declared textures; the given strings are the shader's uniforms' names.
```cpp
Raz::RenderPass& nextPass = renderGraph.addNode(Raz::FragmentShader("ssao.frag"));

nextPass.addReadTexture(depthBuffer, "uniSceneBuffers.depth");
nextPass.addReadTexture(colorBuffer, "uniSceneBuffers.color");
nextPass.addReadTexture(normalBuffer, "uniSceneBuffers.normal");
```

We also associate a write buffer to our pass, so that it outputs a buffer we can reuse afterwards.
```cpp
const Raz::Texture& resultBuffer = renderGraph.addTextureBuffer(window.getWidth(),
                                                                window.getHeight(),
                                                                Raz::ImageColorspace::RGBA,
                                                                Raz::ImageDataType::FLOAT);
nextPass.addWriteTexture(resultBuffer);
```

Passes are dependent on each other: the above will be executed right after the geometry one. We then set up the dependency accordingly:
```cpp
geometryPass.addChildren(nextPass);
// Strictly equivalent to:
nextPass.addParents(geometryPass);
```

A final pass is created, which will apply a blur on the scene; it will read from the previously written texture.
```cpp
Raz::RenderPass& blurPass = renderGraph.addNode(Raz::FragmentShader("blur.frag"));
blurPass.addReadTexture(resultBuffer, "uniBuffer");
```

Each pass contains its own ShaderProgram, which can be used to send uniforms. We here set the blur kernel to 2:
```cpp
blurPass.getProgram().sendUniform("uniKernelSize", 2);
```

Finally, the blur pass will follow the previous one:
```cpp
nextPass.addChildren(blurPass);
// Strictly equivalent to:
blurPass.addParents(nextPass);
```

The setup is now complete, this last pass' output will be displayed!

## Important note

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
This will execute in order: A, B, **E** (:warning:), C then D; this is obviously not what we want. Assign only with `addParents/Children()` direct execution dependencies, not buffer dependencies!