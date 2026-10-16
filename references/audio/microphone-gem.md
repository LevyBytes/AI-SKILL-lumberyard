# Microphone Gem: Microphone Gem

<a id="source-microphone-gem"></a> <a id="source-microphone-gem-1"></a>

The [Cloud Canvas Speech Recognition Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-aws-cloud-gems.md) depends on the Microphone Gem — so enabling Cloud Canvas Speech Recognition in the Project Configurator pulls the Microphone Gem in automatically.

You'll find the Microphone Gem's API at `\dev\Code\CryEngine\CryCommon\MicrophoneBus.h`.

This gem ties into a hardware recording device so you can grab an audio signal. Pick your default recording device at the OS level before launching the game or editor, then check your levels and tune the gain to match. With that done, the Microphone Gem latches onto the device when the application starts. Capture begins when you open a capturing session and ends when you close it.

Whoever consumes the mic data is expected to keep up with — or stay ahead of — the microphone's data rate. Consume too slowly and the captured stream falls steadily further behind real time.

As you pull samples, you can name the output format you want, and the conversion happens automatically.

Note the following:
+ Windows is the only platform supported right now.
+ For both microphone input and client output, only mono and stereo layouts work.
+ Samples must be linear PCM, in either 32-bit IEEE float or 16-bit signed integer form. Mics generally hand back float samples.
+ Run-time changes to the hardware setup — swapping the default recording device, for one — aren't accounted for.
+ Picking which device to attach to isn't available yet; the Microphone gem only ever binds to the default device.
+ Stick to one consumer. Pulling samples advances the read position in the internal buffers that hold the mic data, so if two clients both pull, each ends up with only fragments of the original.
