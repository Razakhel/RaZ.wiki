You can easily add a key callback to your window to execute an action on a key input.

The method Window::addKeyCallback() accepts a key (available in Raz::Keyboard) and a function. The easiest solution is to pass a lambda, capturing a raw pointer of whatever object you want to apply an action to.

Note that the keys are based on the QWERTY layout. As such, with an AZERTY keyboard for example, you must indicate `Raz::Keyboard::W` if you want to use your Z key.

```cpp
// Raz::Window window(...);
// Raz::ModelPtr model = ...;
// Raz::LightPtr light = ...;

// You must keep a raw pointer from your model, camera, light, etc
auto modelPtr = model.get();
auto lightPtr = light.get();

// When W is pressed, your model will move along positive Z axis (far away from your screen)
window.addKeyCallback(Raz::Keyboard::W, [&modelPtr] () { modelPtr->translate(0.f, 0.f, 0.5f); });
// When J is pressed, your light will move along negative X axis (to the left of your screen)
window.addKeyCallback(Raz::Keyboard::J, [&lightPtr] () { lightPtr->translate(-0.5f, 0.f, 0.f); });
```