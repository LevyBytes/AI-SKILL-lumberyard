# FastNoise Gradient: FastNoise Gradient, Properties, Advanced Settings

<a id="source-fastnoise-gradient"></a> <a id="source-fastnoise-gradient-1"></a> <a id="source-properties"></a> <a id="source-advanced-settings"></a>

Generating gradient signals filled with pseudorandom values is what the **FastNoise Gradient** component does. Those values get mapped onto world positions in the game project. Under the hood it draws on the third-party, open source [FastNoise] library, which bundles a set of noise algorithms for producing different noises. You can read those values in various ways to drive a range of game effects across the world. As one example, you might combine this component with the Vegetation Gem to scatter vegetation randomly across your world.

The gradient signals it produces work together with the other components that the **Gradient Signal** gem supplies.

The [Fast Noise Gem](fast-noise-gem.md) is what provides the **FastNoise Gradient** component.

![Properties of the FastNoise Gradient component]

### Properties

These are the properties on the **FastNoise Gradient** component. Which properties appear depends on the **Noise Type** property.

**Preview and Preview Settings**
A preview image of the gradient signal.

**Noise Type**
Which pseudorandom algorithm generates the noise.
+ **Value**: To begin, this algorithm produces noise much like the **White Noise** noise type does. After that, each value gets interpolated against its neighboring values. The outcome resembles a zoomed-out take on the **White Noise** noise type.
+ **Value Fractal**: To begin, this algorithm produces noise much like the **Value** noise type does. After that, it builds fractals out of those values.
+ **Perlin**: The perlin noise algorithm produces noise in a more natural, ordered progression. This noise type suits the modeling of natural phenomena well, things like clouds, water, and vegetation distributions
+ **Perlin Fractal**: To begin, this algorithm produces noise much like the **Perlin** noise type does. After that, it builds fractals out of those values.
+ **Simplex**: This algorithm produces noise much like the Perlin noise type, but with fewer directional artifacts and better computational complexity.
+ **Simplex Fractal**: To begin, this algorithm produces noise much like the **Simplex** noise type does. After that, it builds fractals out of those values.
+ **Cellular**: To begin, the cellular noise algorithm scatters random feature points across the world and gives each one a value. After that, the gradient signals mapped onto the world coordinates inherit the value of their nearest feature point. The outcome resembles clusters of differing values.
+ **White Noise**: This algorithm produces pseudo-random values from the world coordinates. The outcome yields wildly different values for neighboring world points.
+ **Cubic**: To begin, this algorithm produces noise much like the **White Noise** noise type does. After that each value gets interpolated against its neighboring values through a cubic function. The outcome resembles the **Perlin** noise type, though with fewer directional artifacts and more frequent extreme values
+ **Cubic Fractal**: To begin, this algorithm produces noise much like the **Cubic** noise type does. After that, it builds fractals out of those values.

**Random Seed**
This value seeds the algorithm's random number sequence. Distinct values yield distinct sequences. Though the slider spans **1** to **100**, you can type any value from **1** to **214748647**.

**Frequency**
*A value that scales the generated noise.* Lowering it pulls the view in close, so the noise reads as bigger and spaced further apart. Raising it pushes the view back, so the noise reads as smaller and packed closer together.

**Octaves**
*Fractal noise types only.* How many times the algorithm repeats while generating Fractal noise. Raising it brings finer detail into the noise. Anything past 4 is nearly imperceptible.

**Lacunarity**
*Fractal noise types only.* A multiplier governing how far the frequency moves between successive octaves. A lower setting draws the view inward, leaving the noise looking coarser and more spread out. A higher setting backs the view away, leaving the noise looking finer and more crowded.

**Gain**
*Fractal noise types only.* A multiplier that mixes the lower octaves against the higher ones. Drop it to weight the lower octaves, raise it to weight the higher octaves.

**Distance Function**
*Cellular noise types only.* For any world point, the cellular noise algorithm applies the distance function to work out which cell values to draw on. It shapes how the cellular form gets distorted.

**Return Type**
*Cellular noise types only.* Whatever the cellular noise calculation returns here is what feeds the gradient signal.
+ **Distance2Div** the nearest feature point's distance over that of the second-nearest feature point.
+ **Distance** how far it is to the closest feature point from any world position.
+ **Distance2** how far it is to the second-closest feature point from any world position.
+ **Distance2Add** the two nearest feature points' distances summed.
+ **Distance2Mul** the two nearest feature points' distances multiplied.
+ **Distance2Sub** the two nearest feature points' distances subtracted.
+ **CellValue** the closest feature point's value at any given world position.

**Jitter**
*Cellular noise types only.* A value scaling where the feature points land. For best results, keep it within **0.0** to **1.0**; at **0.0** there is no jitter.

### Advanced Settings

On top of those, the **FastNoise Gradient** component carries the following advanced properties:

![Advanced properties of the FastNoise Gradient component]

**Interpolation**
*Value, Value Fractal, Perlin, and Perlin Fractal noise only.* As it works out the noise values, this is the interpolation style the generation algorithm reaches for.
+ **Linear** yields angular artifacts.
+ **Hermite** yields softened, blurry noise.
+ **Quintic** behaves much like hermite, yet sharpens the edges while skipping the angular artifacts.

**Fractal Type**
*Fractal noise types only.* As it works out the noise values, this is the fractal style the generation algorithm reaches for.
+ **FBM (Fractional Brownian Motion)** sums up multiples of the noise signal's frequencies and amplitudes.
+ **Billow** is an FBM variant that instead sums the absolute value across multiple frequencies and amplitudes. The result is extreme gradient signal values.
+ **Rigid Multi** is yet another FBM variant, subtracting from one another the inverse of the absolute value across multiple frequencies and values of the noise signal. The result is extreme spikes in the gradient signal values.
