To capture audio, a Microphone object needs to be declared. It must take several parameters:

```cpp
#include <RaZ/Audio/Microphone.hpp>

// ...

Raz::Microphone mic(Raz::AudioFormat::MONO_U8, // Format; mono & stereo are supported, in 8 & 16 bits
                    16000,                     // Frequency, in Hertz
                    1.f,                       // Minimum duration to record, in seconds. The internal buffer may be bigger
                    {});                       // Optional device name to open; if unspecified or empty, will open the default one
```

It should be noted that a stereo mode can be used even with a mono-only capable microphone. You however probably should not do this, as it increases the amount of samples that are captured, this for no actual gain since the left & right samples will be duplicated. Use a stereo format only if your application actually requires it.

You can then start capturing audio:

```cpp
mic.start();
```

At any point, you can check how many samples have been captured and are able to be recovered:

```cpp
// The number of samples can be fetched
int sampleCount = mic.recoverAvailableSampleCount();

// Alternatively, the duration can be recovered
float duration = mic.recoverAvailableDuration();

// Note that a sample already takes the format into account. With a frequency of 16000,
//   one second will be equal to 16000 samples, whether in mono/stereo or 8/16 bits
```

## Opening a specific device

Any available audio capture device on your computer can be used. Those can be fetched by calling `Raz::Microphone::recoverDevices()`. One of the recovered names can then be given at the Microphone's creation, or later as an argument to its `openDevice()` member function.