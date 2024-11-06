XR stands for [Extended Reality](https://en.wikipedia.org/wiki/Extended_reality), regrouping the concepts of [Virtual Reality (VR)](https://en.wikipedia.org/wiki/Virtual_reality), [Augmented Reality (AR)](https://en.wikipedia.org/wiki/Augmented_reality) & [Mixed Reality (MR)](https://en.wikipedia.org/wiki/Mixed_reality). In RaZ, it is supported with the help of [OpenXR](https://www.khronos.org/openxr/).

At the time of writing, only VR (with OpenXR-compatible [runtimes](https://www.khronos.org/openxr/#xr-runtimes) & [devices](https://www.khronos.org/conformance/adopters/conformant-products/openxr)) is supported.

## Use VR in RaZ

An application made with RaZ can easily be used in VR mode. All you have to do is add a `Raz::XrSystem` in your world, then enable XR in the render system:

```cpp
#include <RaZ/XR/XrSystem.hpp>

// ...

Raz::Application app;
Raz::World& world = app.addWorld();

// Creating the XR system *will* fail if no XR runtime or device is found. Make sure both are available
Raz::XrSystem& xrSystem = world.addSystem<Raz::XrSystem>("Your application's name");

// You can give whichever dimensions you want for the window. Do note though that you *should* use the same aspect
//  ratio as the XR device's views to have an undistorted image. Currently, the view that will be displayed in the
//  window is the latest rendered one, which should be the right eye's
// You should also keep the window non-resizable, as at the time of writing resizing it will also resize the rendering
//  viewport, breaking the VR visualization
Raz::RenderSystem& renderSystem = world.addSystem<Raz::RenderSystem>(xr.getOptimalViewWidth() / 3,
                                                                     xr.getOptimalViewHeight() / 3,
                                                                     "Your window's title",
                                                                     Raz::WindowSetting::NON_RESIZABLE);

// Now that's done, all you need to do is to enable XR rendering:
renderSystem.enableXr(xrSystem);

// The rest of the application is the same as usual
```

Note that although the camera isn't used for rendering per se (as all view information are given by the XR device), its transform still is. It can be very useful to, for example, move around the scene without actually putting the headset on, and still visualize what is rendered from the window.

For more information, see the [XR demo](https://github.com/Razakhel/RaZ/blob/master/examples/xrDemo.cpp). It has been tested with a Meta Quest 2 and using SteamVR as the runtime.

⚠️ At the time of writing, only rendering is supported. Various interactions (hand movements, controllers, etc) are not available yet, but will be later.