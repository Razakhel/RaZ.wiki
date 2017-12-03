Creating a window is available through the Window class.

```cpp
#include "RaZ/Render/Window.hpp"

Raz::Window window(800, 600, "RaZ"); // Create a window with dimensions 800x600, and entitled RaZ (optional parameter)
```

To draw things in the window, you must loop onto its run method:

```cpp
while (window.run()) {
  // Process your scene
}
```