RaZ supports FBX importation, without materials yet (thus only positions, texcoords, normals & tangents are recovered).

### Windows

- Download the SDK from http://download.autodesk.com/us/fbx/2019/2019.0/fbx20190_fbxsdk_vs2015_win.exe (or later versions if any, as well as another MSVC versions), and install it.
- It will be assumed to be installed at the default place in `C:\Program Files\Autodesk\FBX\FBX SDK\<version>` (`<version>` being for example `2019.0` if downloaded from the link right above; having it installed in `Program Files (x86)` will work, though it is not supposed to be in there).
- When building RaZ, just check the box to use FBX, and select the path to your SDK root directory if not installed in the assumed place.

### Linux

- Download the SDK from http://download.autodesk.com/us/fbx/2019/2019.0/fbx20190_fbxsdk_linux.tar.gz (or later versions if any).
- It is recommended to install it into `/usr` or `/usr/local`, though the building stage will also seek it under `/home/<username>/*FBX*` (lowercase `fbx` as well).
  - Recommended commands for doing so:
  - `$ cd /tmp`
  - `$ wget http://download.autodesk.com/us/fbx/2019/2019.0/fbx20190_fbxsdk_linux.tar.gz`
  - `$ tar xvf fbx20190_fbxsdk_linux.tar.gz`
  - `$ sudo ./fbx20190_fbxsdk_linux /usr/local`
    - _The parameter, here `/usr/local`, will indicate where to install it._
- When building RaZ, just check the box to use FBX, and select the path to your SDK root directory if not installed in one of the assumed places.