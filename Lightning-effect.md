⚠️ This page is a work in progress; the code presented here may not work as expected, or at all.

---

As the time of writing (2022-11-13, commit [af8f89a](https://github.com/Razakhel/RaZ/commit/af8f89a84eb25c007b75e66db50e547b9efa4f64)), the following files give the result shown in this video:

[![RaZ Playground - Lightning effect](https://img.youtube.com/vi/ToC0_7dRDOE/0.jpg)](https://www.youtube.com/watch?v=ToC0_7dRDOE)

### main.cpp

```cpp
#include <RaZ/Application.hpp>
#include <RaZ/Data/Color.hpp>
#include <RaZ/Data/Mesh.hpp>
#include <RaZ/Data/ObjFormat.hpp>
#include <RaZ/Math/Transform.hpp>
#include <RaZ/Render/BloomRenderProcess.hpp>
#include <RaZ/Render/Camera.hpp>
#include <RaZ/Render/Light.hpp>
#include <RaZ/Render/MeshRenderer.hpp>
#include <RaZ/Render/RenderSystem.hpp>

#include <random>

using namespace Raz::Literals;

constexpr unsigned int textureSize = 512;

int main() {
  Raz::Application app;
  Raz::World& world = app.addWorld(7);

  auto& render = world.addSystem<Raz::RenderSystem>(1280, 720, "RaZ");

  if (!Raz::Renderer::checkVersion(4, 0)) {
    throw std::runtime_error("Error: Tessellation is only available with an OpenGL 4.0 context or above; "
                             "please update your graphics drivers or try on another computer");
  }

  if (!Raz::Renderer::checkVersion(4, 3) && !Raz::Renderer::isExtensionSupported("GL_ARB_compute_shader")) {
    throw std::runtime_error("Error: Compute is only available with an OpenGL 4.3 context or above, or with the 'GL_ARB_compute_shader' extension; "
                             "please update your graphics drivers or try on another computer");
  }

  Raz::Window& window = render.getWindow();

  window.addKeyCallback(Raz::Keyboard::ESCAPE, [&app] (float) noexcept { app.quit(); });
  window.setCloseCallback([&app] () noexcept { app.quit(); });

  Raz::Entity& camera = world.addEntityWithComponent<Raz::Transform>(Raz::Vec3f(0.f, 0.f, 5.f));
  camera.addComponent<Raz::Camera>(window.getWidth(), window.getHeight());

  Raz::Texture1DPtr noiseTexture = Raz::Texture1D::create(textureSize, Raz::TextureColorspace::GRAY, Raz::TextureDataType::FLOAT);
  Raz::Renderer::bindImageTexture(0, noiseTexture->getIndex(), 0, false, 0, Raz::ImageAccess::WRITE, Raz::ImageInternalFormat::R16F);

  Raz::ComputeShaderProgram noise(Raz::ComputeShader(RAZ_ROOT "shaders/perlin_noise_1d.comp"));
  noise.use();
  noise.sendUniform("uniNoiseFactor", 0.015f);
  noise.sendUniform("uniOctaveCount", 8);
  noise.execute(textureSize);

  Raz::Entity& mesh = world.addEntityWithComponent<Raz::Transform>(Raz::Vec3f(0.2f, -1.f, 4.7f), Raz::Quaternionf(90_deg, Raz::Axis::Y), Raz::Vec3f(0.0053f));
  mesh.addComponent<Raz::MeshRenderer>(Raz::ObjFormat::load(RAZ_ROOT "assets/meshes/crytek_sponza.obj").second);

  Raz::Entity& lightning = world.addEntityWithComponent<Raz::Transform>();

  Raz::Mesh lightningPoints;
  lightningPoints.addSubmesh().getVertices() = {
    Raz::Vertex{ Raz::Vec3f(-1.f, 0.f, 0.f) },
    Raz::Vertex{ Raz::Vec3f(1.f, 0.f, 0.f) },
    Raz::Vertex{ Raz::Vec3f(-1.f, 0.f, 10.1f) },
    Raz::Vertex{ Raz::Vec3f(1.f, 0.f, 10.1f) }
  };

  ////////////////////////
  // Lightning material //
  ////////////////////////

  auto& lightningMat = lightning.addComponent<Raz::MeshRenderer>(lightningPoints, Raz::RenderMode::PATCH).getMaterials().front();
  lightningMat.setAttribute(Raz::ColorPreset::Blue, Raz::MaterialAttribute::BaseColor);
  // We're giving a very high blue value, since the bloom's thresholding pass reduces it so much
  lightningMat.setAttribute(Raz::Vec3f(0.1f, 0.1f, 50.f), Raz::MaterialAttribute::Emissive);
  Raz::Renderer::setPatchVertexCount(2); // To render points 2 by 2, creating lines

  lightningMat.getProgram().setTessellationControlShader(Raz::TessellationControlShader::loadFromSource(R"(
    layout(vertices = 2) out;

    struct MeshInfo {
      vec3 vertPosition;
      vec2 vertTexcoords;
      mat3 vertTBNMatrix;
    };

    in MeshInfo vertMeshInfo[];

    uniform float uniLineCount  = 1.0;
    uniform float uniPointCount = 64.0;

    out MeshInfo tessMeshInfo[];

    void main() {
      gl_out[gl_InvocationID].gl_Position         = gl_in[gl_InvocationID].gl_Position;
      tessMeshInfo[gl_InvocationID].vertPosition  = vertMeshInfo[gl_InvocationID].vertPosition;
      tessMeshInfo[gl_InvocationID].vertTexcoords = vertMeshInfo[gl_InvocationID].vertTexcoords;
      tessMeshInfo[gl_InvocationID].vertTBNMatrix = vertMeshInfo[gl_InvocationID].vertTBNMatrix;

      if (gl_InvocationID == 0) {
        gl_TessLevelOuter[0] = uniLineCount; // How many lines to create
        gl_TessLevelOuter[1] = uniPointCount; // How many points to create for each line
      }
    }
  )"));
  lightningMat.getProgram().setTessellationEvaluationShader(Raz::TessellationEvaluationShader::loadFromSource(R"(
    layout(isolines, fractional_odd_spacing, ccw) in;

    struct MeshInfo {
      vec3 vertPosition;
      vec2 vertTexcoords;
      mat3 vertTBNMatrix;
    };

    in MeshInfo tessMeshInfo[];

    uniform sampler1D uniNoiseMap;
    uniform float uniLineCount = 1.0;
    uniform float uniSmoothness = 1.0;
    uniform float uniHeight = 1.0;
    uniform float uniSpeed = 1.0;
    uniform float uniTime;

    layout(std140) uniform uboCameraMatrices {
      mat4 viewMat;
      mat4 invViewMat;
      mat4 projectionMat;
      mat4 invProjectionMat;
      mat4 viewProjectionMat;
      vec3 cameraPos;
    };

    out MeshInfo vertMeshInfo;

    float hash(float val) {
      // "Hash without Sine", from https://www.shadertoy.com/view/4djSRW
      val  = fract(val * 0.1031);
      val *= val + 33.33;
      val *= val + val;
      return fract(val);
    }

    void main() {
      vec3 beginPos = tessMeshInfo[0].vertPosition;
      vec3 endPos   = tessMeshInfo[1].vertPosition;
      vec3 vertPos  = mix(beginPos, endPos, gl_TessCoord.x);

      // Leaving the lines' extremities in place
      if (gl_TessCoord.x != 0.0 && gl_TessCoord.x != 1.0) {
        vertPos.y -= gl_TessCoord.y;

        float time = uniTime * uniSpeed * uniSpeed;

        float texcoord = mod(mix(gl_TessCoord.x, hash(time * (gl_TessCoord.y + 1.0)), 1.0 - uniSmoothness) * 10.0 + time * 0.1, 1.0);
        float noise    = texture(uniNoiseMap, texcoord).r * 2.0 - 1.0;

        vertPos.y += noise * uniHeight;
      }

      vertMeshInfo.vertPosition = vertPos;

      // Small hack to "fix" SSR by setting the normal pointing to the camera. This sort of prevents finding a reflection
      //  since nothing can exist between the point and the camera, thus displaying the line as-is
      vertMeshInfo.vertTBNMatrix[2] = normalize(cameraPos - vertPos);

      gl_Position = viewProjectionMat * vec4(vertPos, 1.0);
    }
  )"));
  lightningMat.getProgram().link();

  lightningMat.setTexture(noiseTexture, "uniNoiseMap");

  ////////////////////
  // Post processes //
  ////////////////////

  // As of now, the SSR is not available yet on the main branch. The following code will be updated later to use it

  const auto depthBuffer = Raz::Texture2D::create(window.getWidth(), window.getHeight(), Raz::TextureColorspace::DEPTH);
  const auto colorBuffer = Raz::Texture2D::create(window.getWidth(), window.getHeight(), Raz::TextureColorspace::RGB, Raz::TextureDataType::FLOAT);

  Raz::RenderPass& geometryPass = render.getGeometryPass();

  geometryPass.setWriteDepthTexture(depthBuffer);
  geometryPass.addWriteColorTexture(colorBuffer, 0);

  auto& bloom = render.getRenderGraph().addRenderProcess<Raz::BloomRenderProcess>(window.getWidth(), window.getHeight());
  bloom.addParent(geometryPass);
  bloom.setInputColorBuffer(colorBuffer);

  ////////////
  // Lights //
  ////////////

  auto& leftLight = world.addEntityWithComponent<Raz::Transform>(Raz::Vec3f(-0.95f, 0.f, 0.f)).addComponent<Raz::Light>(Raz::LightType::POINT,
                                                                                                                        0.1f,
                                                                                                                        Raz::ColorPreset::MediumBlue);
  auto& rightLight = world.addEntityWithComponent<Raz::Transform>(Raz::Vec3f(0.95f, 0.f, 0.f)).addComponent<Raz::Light>(Raz::LightType::POINT,
                                                                                                                        0.1f,
                                                                                                                        Raz::ColorPreset::MediumBlue);
  auto& backLeftLight = world.addEntityWithComponent<Raz::Transform>(Raz::Vec3f(-0.95f, 0.f, 10.1f)).addComponent<Raz::Light>(Raz::LightType::POINT,
                                                                                                                              0.1f,
                                                                                                                              Raz::ColorPreset::MediumBlue);
  auto& backRightLight = world.addEntityWithComponent<Raz::Transform>(Raz::Vec3f(0.95f, 0.f, 10.1f)).addComponent<Raz::Light>(Raz::LightType::POINT,
                                                                                                                              0.1f,
                                                                                                                              Raz::ColorPreset::MediumBlue);

  // Sending initial values
  lightningMat.getProgram().use();
  lightningMat.getProgram().sendUniform("uniHeight", 0.15f);
  lightningMat.getProgram().sendUniform("uniSmoothness", 0.035f);

  int lineCount = 1;

  window.addKeyCallback(Raz::Keyboard::PAGEUP, [&lineCount, &lightningMat] (float) {
    lineCount = std::min(64, lineCount + 1);
    lightningMat.getProgram().use();
    lightningMat.getProgram().sendUniform("uniLineCount", static_cast<float>(lineCount));
  }, Raz::Input::ONCE);

  window.addKeyCallback(Raz::Keyboard::PAGEDOWN, [&lineCount, &lightningMat] (float) {
    lineCount = std::max(1, lineCount - 1);
    lightningMat.getProgram().use();
    lightningMat.getProgram().sendUniform("uniLineCount", static_cast<float>(lineCount));
  }, Raz::Input::ONCE);

  bool isSlowedDown = false;

  window.addKeyCallback(Raz::Keyboard::R, [&isSlowedDown, &lightningMat] (float) {
    isSlowedDown = !isSlowedDown;
    lightningMat.getProgram().use();
    lightningMat.getProgram().sendUniform("uniSpeed", (isSlowedDown ? 0.055f : 1.f));
  }, Raz::Input::ONCE);

  app.run([&] (float deltaTime) {
    static float time = 0.f;
    time += deltaTime;

    lightningMat.getProgram().use();
    lightningMat.getProgram().sendUniform("uniTime", time);

    // Making the lights flicker
    static std::mt19937 gen(std::random_device{}());
    static std::uniform_real_distribution<float> distrib(0.1f, 0.25f);
    leftLight.setEnergy(distrib(gen));
    rightLight.setEnergy(distrib(gen));
    backLeftLight.setEnergy(distrib(gen));
    backRightLight.setEnergy(distrib(gen));
    render.updateLights();
  });

  return EXIT_SUCCESS;
}
```