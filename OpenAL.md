For the audio module, OpenAL has been chosen. This seemed like the most standard choice, with many tutorials & good documentation materials available.

### Windows

Download the most recent version of the OpenAL Soft SDK's Windows binaries [here](https://www.openal-soft.org/#download). This alternative version of OpenAL is the most advanced, is cross-platform and includes many extensions.

OpenAL is expected to be found any of the C:, D: or E: drives, either directly in a directory with a name starting with `OpenAL`, or preceded by another starting with `Lib`. This means that any of the following examples will work:

```
C:/
  OpenAL/
    include/
    lib/

D:/
  Libs/
    OpenAL/
      include/
      lib/

E:/
  Libraries/
    OpenAL SDK X.XX/
      include/
      lib/
```

Alternatively, the path can be manually set by calling CMake with the argument `-DOPENAL_SDK_ROOT=...`, specifying the root path to OpenAL. Also, two environment variables `OPENALDIR` and `OPENAL_SDK_PATH` can be set to search from.

### Linux

OpenAL must be installed with your package manager. There's not much to be said aside from this, it will most likely be instantly found by RaZ.

- Ubuntu: `# apt install libopenal-dev`
- Arch: `# pacman -S openal`
- Fedora: `# dnf install openal-soft`