A Lua wrapper is available to make use of the [Lua language](https://www.lua.org/about.html) as a scripting language for the engine. This wrapper uses [Sol2](https://github.com/ThePhD/sol2), a library allowing to bind C++ features in Lua (and conversely) extremely easily.

There is nothing to do to use the engine with Lua: just build it or get the artifacts, and you will be good to go. If you do not need the wrapper though, you can avoid compiling it by giving `-DRAZ_USE_SOL2=OFF` when generating the project with CMake.

All functionalities are normally available using Lua. If some are not, please file an issue or create a pull request to add them! To see some examples, check the repo's [scripts](https://github.com/Razakhel/RaZ/tree/master/scripts).

## Potential issues

Due to certain mechanisms of Lua, which forces to drop some safety guarantees, care must be taken in order to use the engine properly.

### Adding components, systems, render processes, ...

As move semantics are not available in Lua, everything that should be (and is) moved on the C++ side, as are components, systems and other objects, are ***NOT*** moved in Lua. For example, to add a Mesh component, you would do:

```cpp
// In C++

// Constructing in-place...
entity.addComponent<Mesh>(...);
// ... or moving a variable
Raz::Mesh mesh(...);
entity.addComponent<Mesh>(std::move(mesh)); // Moving it
```

```lua
-- In Lua

-- There is no in-place construction, an object must be given
-- This example works fine, as the component is moved internally and is inaccessible after the call
entity:addComponent(Mesh.new(...))
-- When giving a variable however...
local mesh = Mesh.new(...)
entity:addComponent(mesh) // No move!
```

Due to this, all objects not given directly to the function must NOT be used anymore; adding a component to an entity, a system to a world, a render process to a render graph and so on (basically giving any non-copyable type), ALWAYS moves the given object. This is obviously the same that is done on the C++ side, but in a hidden way. There is currently nothing that can be done to make this error-prone behavior clearer. In the future, a kind of handle mechanism could be used in the Lua wrapper to track lifetimes specifically for this purpose.