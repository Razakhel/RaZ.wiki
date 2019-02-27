RaZ is built with the help of CMake. To generate the project, you must [download and install CMake](https://cmake.org/download/) (scroll down to get the latest stable release). If you are on Linux, you had better install it from your package manager.

## Building on Windows

Writing in progress.

## Building on Linux

Writing in progress.

To install RaZ after having compiled it, you can perform the following commands from the RaZ root directory:

```
sudo cp -r extern/glew/include/GL /usr/local/include
sudo cp -r extern/glfw/include/GLFW /usr/local/include
sudo cp -r include/RaZ /usr/local/include
sudo cp build/libRaZ.a /usr/local/lib
```

After doing this, you can include RaZ and link it with `-lRaZ` to use it in your project!