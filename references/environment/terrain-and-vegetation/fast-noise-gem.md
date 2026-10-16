# Fast Noise Gem: Fast Noise Gem, Enable the FastNoise Gradient Gem

<a id="source-fast-noise-gem"></a> <a id="source-fast-noise-gem-1"></a> <a id="source-enable-the-fastnoise-gradient-gem"></a>

****

| --- |
| Currently shipping as a [preview] release, this feature may still change.  |

Drawing on the open-source third-party [FastNoise] library, the **FastNoise Gradient **Gem brings an assortment of fast noise-generation algorithms into Amazon Lumberyard. Such noise is handy for procedurally producing game content.

What the **FastNoise Gradient **Gem ships is the [FastNoise Gradient](fast-noise-gradient.md) component, which surfaces its noise algorithms as **Gradient signals**. That makes the noise usable by anything built on the **Gradient Signal Gem** — **Vegetation** being one example.

A gradient signal carries a value somewhere between 0.0 and 1.0, mapped onto world-space positions for you. The usual way to picture them is as greyscale imagery or as waveforms.

Examples of noise algorithms:

Illustration: Perlin Noise ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-fast-noise.md)).

Illustration: Cellular Noise. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-fast-noise.md)).

Illustration: White Noise ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-fast-noise.md)).

### Enable the FastNoise Gradient Gem

Before the FastNoise Gradient component shows up in Lumberyard, your project has to be built and configured with the FastNoise Gradient Gem switched on.

**To enable the FastNoise Gradient Gem**

1. Through Project Configurator, attach the FastNoise Gradient Gem to your project.

1. Configure your project. Use the following command.

```
   lmbr_waf configure
```

1. Build your project. Use the following command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
```

For more information on Gems, see the [Gems documentation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).
