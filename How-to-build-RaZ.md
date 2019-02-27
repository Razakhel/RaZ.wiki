RaZ is built with the help of CMake. To generate the project, you must [download and install CMake](https://cmake.org/download/) (scroll down to get the latest stable release). If you are on Linux, you had better install it from your package manager.

## Building on Windows

***Writing in progress.***

Installing RaZ on Windows can be made from the RaZ build directory by executing the command `cmake --build . --target install`.

By default, the install location is `C:\RaZ`. Feel free to move the installed files wherever you see fit, or directly into the directory you want by modifying the CMAKE_INSTALL_PREFIX variable (beware that depending of the location, you may be required to execute the installation as an administrator).

## Building on Linux

***Writing in progress.***

Installing RaZ on Linux can be made from the RaZ build directory by executing either the command `make install` or `cmake --build . --target install`.

By default, the install location is `/usr/local`, which is a standard place for user builds. This needs superuser rights (`sudo make install` or `sudo cmake --build . --target install`). If you don't have those, feel free to change the install location by modifying the CMAKE_INSTALL_PREFIX variable.

If for some reason you want to manually install RaZ without using the command above, you can execute the following ones from the RaZ root directory:

```bash
sudo cp -r extern/glew/include/GL /usr/local/include
sudo cp -r extern/glfw/include/GLFW /usr/local/include
sudo cp -r include/RaZ /usr/local/include
sudo cp build/libRaZ.a /usr/local/lib
```

After doing this, you can include RaZ and link it with `-lRaZ` to use it in your project!