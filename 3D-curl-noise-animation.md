As the time of writing (2022-11-06, commit [fa6b4a6](https://github.com/Razakhel/RaZ/commit/fa6b4a6f3d1dcb1bfeb4b13907b984fa90f031e3)), the following files give the result shown in this video:

[![RaZ Playground - 3D curl noise animation](https://img.youtube.com/vi/v2sskcFdpDs/0.jpg)](https://www.youtube.com/watch?v=v2sskcFdpDs)

Please note that to run this program, you need to have a GPU supporting at least OpenGL 4.3 or the `GL_ARB_compute_shader` extension.

### main.cpp

```cpp
#include <RaZ/Application.hpp>
#include <RaZ/Data/Mesh.hpp>
#include <RaZ/Math/Transform.hpp>
#include <RaZ/Render/Camera.hpp>
#include <RaZ/Render/Material.hpp>
#include <RaZ/Render/MeshRenderer.hpp>
#include <RaZ/Render/RenderSystem.hpp>

using namespace Raz::Literals;
using namespace std::literals;

static constexpr int textureSize  = 128;
static constexpr int textureDepth = 128;

int main() {
  Raz::Application app;
  Raz::World& world = app.addWorld(2);

  auto& render = world.addSystem<Raz::RenderSystem>(1280, 720, "RaZ");

  if (!Raz::Renderer::checkVersion(4, 3) && !Raz::Renderer::isExtensionSupported("GL_ARB_compute_shader")) {
    throw std::runtime_error("Error: Compute is only available with an OpenGL 4.3 context or above, or with the 'GL_ARB_compute_shader' extension; "
                             "please update your graphics drivers or try on another computer");
  }

  Raz::Window& window = render.getWindow();

  Raz::Entity& camera = world.addEntityWithComponent<Raz::Transform>(Raz::Vec3f(-175.f, -200.f, -175.f));
  camera.addComponent<Raz::Camera>(window.getWidth(), window.getHeight(), Raz::Degrees(45.f), 0.1f, 100'000.f).setCameraType(Raz::CameraType::LOOK_AT);

  window.addKeyCallback(Raz::Keyboard::ESCAPE, [&app] (float /* deltaTime */) noexcept { app.quit(); });
  window.setCloseCallback([&app] () noexcept { app.quit(); });

  Raz::Texture3DPtr perlinTexture = Raz::Texture3D::create(textureSize, textureSize, textureDepth, Raz::TextureColorspace::GRAY, Raz::TextureDataType::FLOAT);
  Raz::Renderer::bindImageTexture(0, perlinTexture->getIndex(), 0, true, 0, Raz::ImageAccess::READ_WRITE, Raz::ImageInternalFormat::R16F);

  Raz::Texture3DPtr curlTexture = Raz::Texture3D::create(textureSize, textureSize, textureDepth, Raz::TextureColorspace::RGBA, Raz::TextureDataType::FLOAT);
  Raz::Renderer::bindImageTexture(1, curlTexture->getIndex(), 0, true, 0, Raz::ImageAccess::WRITE, Raz::ImageInternalFormat::RGBA16F);

  Raz::Texture3DPtr particlesPos = Raz::Texture3D::create(textureSize, textureSize, textureDepth, Raz::TextureColorspace::RGBA, Raz::TextureDataType::FLOAT);
  Raz::Renderer::bindImageTexture(2, particlesPos->getIndex(), 0, true, 0, Raz::ImageAccess::READ_WRITE, Raz::ImageInternalFormat::RGBA16F);

  Raz::ComputeShaderProgram perlinNoise(Raz::ComputeShader("perlin_noise_3d.comp"));
  perlinNoise.use();
  perlinNoise.sendUniform("uniNoiseFactor", 0.05f); // 0.1f gives an even more impressive result
  perlinNoise.sendUniform("uniOctaveCount", 1);
  perlinNoise.execute(textureSize, textureSize, textureDepth);

  Raz::ComputeShaderProgram curlNoise(Raz::ComputeShader("curl_noise_3d.comp"));
  curlNoise.execute(textureSize, textureSize, textureDepth);

  Raz::ComputeShaderProgram particlesUpdate(Raz::ComputeShader::loadFromSource(R"(
    layout(local_size_x = 1, local_size_y = 1, local_size_x = 1) in;

    layout(rgba16f, binding = 1) uniform readonly image3D uniCurlNoiseMap;
    layout(rgba16f, binding = 2) uniform image3D uniParticlesPos;

    void main() {
      ivec3 pixelCoords = ivec3(gl_GlobalInvocationID.xyz);
      ivec3 imgDims     = imageSize(uniParticlesPos);

      vec3 currentPos = imageLoad(uniParticlesPos, pixelCoords).xyz;

      // Assigning the initial particles' positions
      if (currentPos == vec3(0.0))
        currentPos = vec3(pixelCoords) - vec3(imgDims) / 2.0;

      ivec3 posCoords = ivec3(currentPos * 0.5 + vec3(imgDims) / 2.0);
      vec3 curlNoise  = imageLoad(uniCurlNoiseMap, posCoords).xyz;

      imageStore(uniParticlesPos, pixelCoords, vec4(currentPos + curlNoise * 3.0, 1.0));
    }
  )"sv));

  Raz::Mesh mesh;
  mesh.addSubmesh().getVertices().resize(textureSize * textureSize * textureDepth);

  Raz::Entity& particles = world.addEntity();
  auto& particlesTrans   = particles.addComponent<Raz::Transform>();

  Raz::Material& particlesMat = particles.addComponent<Raz::MeshRenderer>(mesh, Raz::RenderMode::POINT).getMaterials().front();
  particlesMat.getProgram().setShaders(Raz::VertexShader::loadFromSource(R"(
    layout(std140) uniform uboCameraInfo {
      mat4 uniViewMat;
      mat4 uniInvViewMat;
      mat4 uniProjectionMat;
      mat4 uniInvProjectionMat;
      mat4 uniViewProjectionMat;
      vec3 uniCameraPos;
    };

    layout(std140) uniform uboModelInfo {
      mat4 uniModelMat;
    };

    uniform sampler3D uniParticlesPos;

    layout(location = 0) out vec3 vertColor;

    void main() {
      ivec3 imgDims = textureSize(uniParticlesPos, 0);

      ivec3 particleCoords;
      particleCoords.x = gl_VertexID % imgDims.x;
      particleCoords.y = (gl_VertexID / imgDims.x) % imgDims.y;
      particleCoords.z = (gl_VertexID / imgDims.x) / imgDims.y;

      vertColor = vec3(float(particleCoords.x) / float(imgDims.x),
                       float(particleCoords.y) / float(imgDims.y),
                       float(particleCoords.z) / float(imgDims.z));

      vec3 vertPos = texelFetch(uniParticlesPos, particleCoords, 0).xyz;
      gl_Position  = uniViewProjectionMat * uniModelMat * vec4(vertPos, 1.0);
    }
  )"sv), Raz::FragmentShader::loadFromSource(R"(
    layout(location = 0) in vec3 vertColor;

    layout(location = 0) out vec4 fragColor;

    void main() {
      fragColor = vec4(vertColor, 1.0);
    }
  )"sv));

  particlesMat.clearAttributes();
  particlesMat.clearTextures();
  particlesMat.setTexture(particlesPos, "uniParticlesPos");

  app.run([&] (float deltaTime) {
    particlesTrans.rotate(10_deg * deltaTime, Raz::Vec3f(0.707106769f, 0.f, 0.707106769f));
    particlesUpdate.execute(textureSize, textureSize, textureDepth);
  });

  return EXIT_SUCCESS;
}
```