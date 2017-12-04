You can easily add a key callback to your window to execute an action on a key input.

The method Window::addKeyCallback() accepts a key (available in Raz::Keyboard) and a function. The easiest solution is to pass a lambda, capturing a naked pointer of whatever object you want to give an action to.

```cpp
// Raz::Window window(...);
// Raz::ModelPtr model = [...];
// Raz::LightPtr light = [...];

// You must keep a naked pointer from your model, camera, light, etc
auto modelPtr = model.get();
auto lightPtr = light.get();

// When W is pressed, your model will move along positive Z axis (far away from your screen)
window.addKeyCallback(Raz::Keyboard::W, [&modelPtr] () { modelPtr->translate(0.f, 0.f, 0.5f); });
// When J is pressed, your light will move along negative Y axis (to the left of your screen)
window.addKeyCallback(Raz::Keyboard::I, [&lightPtr] () { lightPtr->translate(-0.5f, 0.f, 0.f); });
```