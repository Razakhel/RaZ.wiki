Creating a window is available through the Window class.

```cpp
#include "RaZ/Utils/Window.hpp"

// Create a window with:
// - dimensions 800x600
// - entitled RaZ (optional parameter, default empty)
// - with 4 anti-aliasing samples (optional parameter, default 1)
Raz::Window window(800, 600, "RaZ", 4);
```

To draw things in the window, you must simply loop onto its run method:

```cpp
while (window.run()) {
  // Process your scene
}
```