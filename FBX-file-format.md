RaZ supports FBX importation, without materials yet (thus only positions, texcoords, normals & tangents are recovered).

At the time of writing, the latest available version is the 2020.0.1: https://www.autodesk.com/developer-network/platform-technologies/fbx-sdk-2020-0

### Windows

- Download the SDK from https://www.autodesk.com/content/dam/autodesk/www/adn/fbx/2020-0-1/fbx202001_fbxsdk_vs2017_win.exe (or later versions if any, as well as another MSVC versions), and install it.
- It will be assumed to be installed at the default place in `C:\Program Files\Autodesk\FBX\FBX SDK\<version>` (`<version>` being for example `2019.0` if downloaded from the link right above; having it installed in `Program Files (x86)` will work, though it is not supposed to be in there).
- When building RaZ, just check the box to use FBX, and select the path to your SDK root directory if not installed in the assumed place.

### Linux

- Download the SDK from https://www.autodesk.com/content/dam/autodesk/www/adn/fbx/2020-0-1/fbx202001_fbxsdk_linux.tar.gz (or later versions if any).
- It is recommended to install it into `/usr` or `/usr/local`, though the building stage will also seek it under `/home/<username>/*FBX*` (lowercase `fbx` as well).
  - Recommended commands for doing so:
  - `$ cd /tmp`
  - `$ wget https://www.autodesk.com/content/dam/autodesk/www/adn/fbx/2020-0-1/fbx202001_fbxsdk_linux.tar.gz`
  - `$ tar xvf fbx202001_fbxsdk_linux.tar.gz`
  - `$ sudo ./fbx202001_fbxsdk_linux /usr/local`
    - _The parameter, here `/usr/local`, will indicate where to install it._
- When building RaZ, just check the box to use FBX, and select the path to your SDK root directory if not installed in one of the assumed places.