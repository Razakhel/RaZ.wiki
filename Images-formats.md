Using [stb_image](https://github.com/nothings/stb), RaZ supports the following image formats:
- [PNG](https://en.wikipedia.org/wiki/Portable_Network_Graphics)
- [JPEG](https://en.wikipedia.org/wiki/JPEG)
- [BMP](https://en.wikipedia.org/wiki/BMP_file_format)
- [HDR](https://en.wikipedia.org/wiki/RGBE_image_format)
- [TGA](https://en.wikipedia.org/wiki/Truevision_TGA)
- [GIF](https://en.wikipedia.org/wiki/GIF)
- [PPM/PGM](https://en.wikipedia.org/wiki/Netpbm#File_formats)
- [PSD](https://en.wikipedia.org/wiki/Adobe_Photoshop#File_format)
- Softimage PIC

These formats can currently only be imported, and can be through `Raz::ImageFormat::load()` given a file path, or `Raz::ImageFormat::loadFromData()` given a byte array.

---

Custom loaders were added prior to stb_image's integration and remain available for now:
- [PNG](https://en.wikipedia.org/wiki/Portable_Network_Graphics) import/export (using [libpng](http://www.libpng.org/pub/png/libpng.html)), usable through `Raz::PngFormat::load()`/`save()`
- [TGA](https://en.wikipedia.org/wiki/Truevision_TGA) import, usable through `Raz::TgaFormat::load()`