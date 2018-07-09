RaZ supports FBX importation, without materials yet (thus only positions, texcoords, normals & tangents are recovered).

Windows:
- Download the SDK from http://download.autodesk.com/us/fbx/2019/2019.0/fbx20190_fbxsdk_vs2015_win.exe (or later versions if any, as well as another MSVC versions), and install it.
- It will be assumed to be installed at the default place in `C:\Program Files\Autodesk\FBX\FBX SDK\<version>` (`<version>` being for example `2019.0` if downloaded from the link right above).
- When building RaZ, just check the box to use FBX, and select the path to your SDK if not installed in the assumed place.