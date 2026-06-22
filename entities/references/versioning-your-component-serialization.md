# Versioning Your Component Serialization, Fastnoise Gradient, High Quality Shadow, Creating Nested Slices

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Versioning your Component Serialization; FastNoise Gradient; High Quality Shadow; Creating Nested Slices.

## Versioning your Component Serialization

### Versioning your Component Serialization

Over time, shifting requirements, code, and data layouts can force you to revise how you reflect data. The trouble is that altering serialized data risks creating incompatibilities. You keep compatibility under control by bumping a version number on your serialized data structures. Taking that route lets you validate during serialization, confirming that what is being read lines up with the format the reflection system expects. Whenever a reflected field changes, the recommended practice is to raise the version number of the serialized data.

Specifying a version number for the serialization context looks like the code below.

```
serializeContext->Class<SerializedStruct>()
    ->Version(1)
```

Converting serialized data to a newer version reliably takes deliberate planning. Lean on the sections that follow to guide that planning.
+ [Version Converters](#component-entity-system-versioning-converters)
+ [Upgrade Class Builders](#component-entity-system-versioning-builders)
+ [Deprecation](#component-entity-system-versioning-deprecation)

**Important**
Should you have moved to Lumberyard v1.23 or newer from an earlier Lumberyard release without yet converting your slice files into the new slice file format, the NameChange and TypeChange class builders stay off-limits until you run those files through the Slice Upgrade Pipeline. To learn more about that upgrade tool and its usage, see [Converting Slices with the Slice Upgrade Pipeline](component-slice-upgrade-process.md).

**Important**
On Lumberyard v1.22 or earlier, make a point of reviewing the key guidance in [Avoiding Data Loss when Serializing Component Data](best-practices-for-component-data-serialization.md).

### Version Converters

Whenever a version shifts, the resulting incompatibilities can mean data has to move from one format into another. The fix is to write a version converter that reshapes data "on the spot" so compatibility holds. You might reach for one, say, when you swap a data type or a container (for instance, an `AZStd::vector` turns into an `AZStd::unordered_map`).

Designate a version converter by way of the `Version` function described in the prior section, as the sample below shows.

```
serializeContext->Class<EditorEntitySortComponent, EditorComponentBase>()
    ->Version(2, &SerializationConverter)
```

The serialized data itself is what version converters act on directly.

To make writing version converters easier, Lumberyard ships helper functions plus examples like the ones below:
+ The `AZ::Utils::FindDescendantElements` helper function is what you use to track down a particular element to work on.
+ Reaching and reshaping serialized data is handled through the public functions of the `DataElementNode` class (`\dev\Code\Framework\AzCore\AzCore\Serialization\SerializeContext.h`).
+ For samples of version converters, look at the AZ core serialization unit test inside the `dev\Code\Framework\AzCore\Tests\Serialization.cpp` file.

Swapping out a container during a version conversion tends to follow this familiar sequence:

1. Check the version number of the data being serialized against the current one. When they differ, carry out the steps below.

1. Track down the element to convert using its `Crc32` key.

1. Make a container that will hold the converted elements.

1. Fill that new container from the data that already exists.

1. Drop the old element out of the root data.

1. Reuse that same `Crc32` key to attach the new container into the root data as a fresh element.

When that sequence finishes, the data is in its new format. The next time it serializes, it gets written out in the most recent format.

A sample of converting data appears below:

```
if (rootElement.GetVersion() <= 1)
{
	// This line of code:
	//  using Events = AZStd::vector<EBusEventEntry>;
	//  is changed to this:
	//  using EventMap = AZStd::unordered_map<AZ::Crc32, EBusEventEntry>;
	auto ebusEventEntryElements = AZ::Utils::FindDescendantElements(serializeContext, rootElement, AZStd::vector<AZ::Crc32>{AZ_CRC("m_events", 0x191405b4), AZ_CRC("element", 0x41405e39)});
	EBusEventHandler::EventMap eventMap;
	for (AZ::SerializeContext::DataElementNode* ebusEventEntryElement : ebusEventEntryElements)
	{
		EBusEventEntry eventEntry;
		if (!ebusEventEntryElement->GetDataHierarchy(serializeContext, eventEntry))
		{
			return false;
		}
		AZ::Crc32 key = AZ::Crc32(eventEntry.m_eventName.c_str());
		AZ_Assert(eventMap.find(key) == eventMap.end(), "Duplicated event found while converting EBusEventHandler from version 1 to 2.");
		eventMap[key] = eventEntry;
	}
    // Remove the previous Events element.
	rootElement.RemoveElementByName(AZ_CRC("m_events", 0x191405b4));
    // Replace it with the new EventMap element.
	if (rootElement.AddElementWithData(serializeContext, "m_eventMap", eventMap) == -1)
	{
		return false;
	}
	return true;
}
```

**Note**
When a conversion fails and you need to raise a warning or an error (for asset builds, as an example), reach for the `AZ_Warning` or `AZ_Error` macro. The matching source code lives at `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Debug\Trace.h`.

### Upgrade Class Builders

Versioning your component data structures gets tricky in the face of slice data patches. Version converters cannot upgrade data patches, since those patches lack the full picture of a component class. If you change a component's serialization without also upgrading data patches that hold partial component data, you risk crashes, corrupted slice data, or invalid slice files that won't load or edit and have to be rebuilt from the ground up.

Usually the answer is to pair NameChange and TypeChange class builders with your version converters. Doing so makes the serializer revise the data patch and carry out basic type changes along with field name changes. You can chain these builders to upgrade through several version changes at once, and you can also write them to bypass versions altogether.

### Class Builder Syntax

A name-change class builder needs an input and an output version, then the serialized input name and the new output name.

```
NameChange(InputVersion, OutputVersion, "OldFieldName", "NewFieldName")
```

A type-change class builder takes the input and output data types as template arguments, then the field name involved, the input and output version, plus a conversion function.

```
TypeChange<InputType, OutputType>("FieldName", InputVersion, OutputVersion, Function<OutputType(InputType)>)
```

### NameChange Class Builder Examples

The example below puts a `NameChange` class builder to work, renaming a serialized field from `"MyData"`, as used in version `4` of the component serialization, over to `"Data"` in version `5`.

```
serializeContext->Class<ExampleClass>()
    ->Version(5)
    ->Field("Data", &ExampleClass::m_data)
    ->NameChange(4, 5, "MyData", "Data");
```

Renaming the serialized name of a struct or class member is also possible while reflecting a class to the serialize context. In the example below, a `NameChange` class builder switches the name from `"MyStructData"` at version `4` to `"StructData"` at version `5`.

```
class ExampleClass
{
    ...
    DataStruct m_data;
};

serializeContext->Class<ExampleClass>()
    ->Version(5)
    ->Field("StructData", &ExampleClass::m_data)
    ->NameChange(4, 5, "MyStructData", "StructData");
```

### TypeChange Class Builder Examples

In the example below, the class member `m_data` shifts from an `int` at version `4` to a `float` at version `5`. By adding a `TypeChange` class builder to the serialization context, any data patches that carry the serialized field name `"MyData"` get applied with the new data type.

```
// Serialization Context for Version 4:
class ExampleClass
{
    ...
    int m_data;
    reflect(...)
    {
        serializeContext->Class<ExampleClass>()
        ->Version(4)
        ->Field("MyData", &ExampleClass::m_data);
    }
};

// Serialization Context for Version 5:
class ExampleClass
{
    ...
    float m_data;
    reflect(...)
    {
        serializeContext->Class<ExampleClass>()
        ->Version(5)
        ->Field("MyData", &ExampleClass::m_data)
        ->TypeChange<int, float>("MyData", 4, 5, [](int in)->float { return (float)in; });
    }
};
```

Nesting value changes can be handled as well. In the example below, the `m_data` field becomes nested inside the new `MyData` struct at version `5`. A `TypeChange` class builder tells the serializer to turn the plain `int` data type into the richer `MyData` type.

```
// Serialization Context for Version 4:
class ExampleClass
{
    ...
    int m_data;
    reflect(...)
    {
        serializeContext->Class<ExampleClass>()
        ->Version(4)
        ->Field("MyData", &ExampleClass::m_data);
    }
};

// Serialization Context for Version 5:
struct MyData
{
    int m_data;
};

class ExampleClass
{
    ...
    MyData m_data;
    reflect(...)
    {
        serializeContext->Class<ExampleClass>()
        ->Version(5)
        ->Field("MyData", &ExampleClass::m_data)
        ->TypeChange<int, MyData>("MyData", 4, 5, [](int in)->MyData { MyData out; out.m_data = in; return out; });
    }
};
```

### Advanced Class Builder Examples

The examples that follow show off heavier use of class builders.

**Example : Multiple Upgrades in One Version**
Type changes outrank name changes. You may apply both within a single version upgrade, but the type change runs first. For that reason, when you alter both a type and a name together, always supply the *old* field name inside the `TypeChange`.
In the example below, a `TypeChange` swaps the type from `float` to `int`. Right after it, a `NameChange` renames the serialized name from `"FloatData"` to `"IntData"`.

```
// Serialization Context for Version 4:
class ExampleClass
{
    ...
    float m_data;
    static void Reflect(...)
    {
        serializeContext->Class<ExampleClass>()
            ->Version(4)
            ->Field("FloatData", &ExampleClass::m_data);
    }
};

// Serialization Context for Version 5:
class ExampleClass
{
    ...
    int m_data;
    static void Reflect(...)
    {
        serializeContext->Class<ExampleClass>()
            ->Version(5)
            ->Field("IntData", &ExampleClass::m_data)
            ->TypeChange<float, int>("FloatData", 4, 5, [](float in)->int { return (int)in; })
            ->NameChange(4, 5, "FloatData", "IntData");
    }
};
```

**Example : Version Skipping**
A single `TypeChange` is able to jump over several versions. Reserve version skipping for cases where the in-between type changes carry conversions that risk losing data.
In the example below, working with `ExampleClass`, the member variable `m_data` goes from a `float` at version 1 to an `int` at version 2. Then at version 3, `m_data` reverts to a `float`. Several `TypeChange` class builders come into play to keep floating point precision intact while older overrides are upgraded to version 3, all while still allowing data patches authored with version 2 of `ExampleClass` to be repaired.

```
// Version 1 of ExampleClass:
class ExampleClass
{
    ...
    float m_data;
    static void Reflect(...)
    {
        serializeContext->Class<ExampleClass>()
            ->Version(1)
            ->Field("Data", &ExampleClass::m_data);
    }
};

// Version 2 of ExampleClass:
class ExampleClass
{
    ...
    int m_data;
    static void Reflect(...)
    {
        serializeContext->Class<ExampleClass>()
            ->Version(2)
            ->Field("Data", &ExampleClass::m_data)
            ->TypeChange<float, int>("Data", 1, 2, [](float in)->int { return (int)in; });
    }
};

// Version 3 of ExampleClass:
class ExampleClass
{
    ...
    float m_data;
    static void Reflect(...)
    {
        serializeContext->Class<ExampleClass>()
            ->Version(3)
            ->Field("Data", &ExampleClass::m_data)
            ->TypeChange<float, int>("Data", 1, 2, [](float in)->int { return (int)in; })
            ->TypeChange<int, float>("Data", 2, 3, [](int in)->float { return (float)in; })
            ->TypeChange<float, float>("Data", 1, 3, [](float in)->float { return in; });
    }
};
```
Pairing this version skipping approach with the `NameChange` builder is something we strongly advise against. It will trip up any `TypeChange` builders applied to that same field across the skipped versions, since they attempt to match the serialized field name.

### Deprecation

Deprecating a class name that was reflected earlier is another thing the serialization context handles. You deprecate a class with the `ClassDeprecate` method. Once a class is deprecated, any of its instances get quietly thrown away during load.

The use of the `ClassDeprecate` method appears in the example below.

```
serializeContext->ClassDeprecate("DeprecatedClass", "{893CA46E-6D1A-4D27-94F7-09E26DE5AE4B}");
```

## FastNoise Gradient

### FastNoise Gradient

Generating gradient signals filled with pseudorandom values is what the **FastNoise Gradient** component does. Those values get mapped onto world positions in the game project. Under the hood it draws on the third-party, open source [FastNoise] library, which bundles a set of noise algorithms for producing different noises. You can read those values in various ways to drive a range of game effects across the world. As one example, you might combine this component with the Vegetation Gem to scatter vegetation randomly across your world.

The gradient signals it produces work together with the other components that the **Gradient Signal** gem supplies.

The [Fast Noise Gem](gems-system-gem-fast-noise.md) is what provides the **FastNoise Gradient** component.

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

## High Quality Shadow

### High Quality Shadow

****

| --- |
| This feature is in [preview] release and is subject to change.  |

Granting an entity its own shadow map at a resolution beyond what a global shadow map can deliver is what the **High Quality Shadow** component is for. It works on light coming from the sun and yields crisp, sharply defined shadows. Save it for main characters or standout elements whose look you want to sharpen.

Since this component can tax performance and memory, use it sparingly. Because of that, toggling the **Enabled** setting on the fly as performance demands shift over the game can be handy. The **[Set Enabled](high-quality-shadow-set-enabled.md)** node lets you turn the **High Quality Shadow** component on or off from the **Script Canvas** editor. For instance, if your main character carries a high quality shadow, you can switch it on during cutscenes and off during gameplay.

For details, see [Shadow Nodes](script-canvas-shadow-scripting-nodes.md).

### High Quality Shadow Component Properties

These are the properties on the **High Quality Shadow** component:

**Enabled**
Turns on the shadow map.

**Const Bias**
Keeps self shadow artifacts at bay.

**Slope Bias**
Keeps self shadow artifacts at bay.

**Jitter**
The filter kernel size, which directly drives how soft the shadow looks.

**Bounding Box Scale**
Sets the scale factor applied to the selected entity's bounding box. Handy when the engine bounding box comes out too small or too large.

**Shadow Map Size**
Sets the dimensions of the custom shadow map. The value rounds automatically up to the next power of two.

### High Quality Shadow

Within the **Script Canvas** editor, the following **High Quality Shadow** nodes let you drive effects on the **[High Quality Shadow](component-high-quality-shadow.md)** component.

**Topics**
+ [Get Enabled](high-quality-shadow-get-enabled.md)
+ [Set Enabled](high-quality-shadow-set-enabled.md)

## Creating Nested Slices

### Creating Nested Slices

When a slice holds instances of other slices, it is a nested slice. A nested slice can keep its own overrides for component and entity properties. It is also free to hold entities of its own.

To picture this, imagine you have a slice named `wheel.slice` made up of a single wheel. You have a second slice named `motorcyle_body.slice` made up of an engine, a seat, and a frame. You then create a fresh slice named `motorcycle.slice`, add two wheel slice instances along with one motorcycle body slice instance, and save what you changed. At that point the body and wheel slices sit nested within the motorcycle slice.

**To create a nested slice**

1. Within the **Entity Outliner**, drag one or more slices onto a different slice. The dragged slices turn into child entities of the slice you dropped them onto.

1. Right-click the parent entity and pick **Create slice**.

1. The **Create Slice** dialog box opens, letting you choose between making a fresh slice or a nested slice. Pick **Nested Slice**.
![Choose Nested Slice in the Create Slice dialog box.]

1. Type a file name for the slice, then save.

After you build a slice hierarchy, you get to select the root slice for it. That comes in handy with a large slice hierarchy when you want to jump quickly among the slice instances.

**To move up or down the slice hierarchy**

1. Inside the **Entity Outliner**, find a child entity within the slice hierarchy, right-click it, and pick **Select slice root**.

1. From the dialog menu, look over the slice hierarchy for the chosen slice.
![Select the slice root in the Entity Outliner.]

1. Pick a slice to select it within the **Entity Outliner**.

**Note**
To grab the topmost slice in the hierarchy, select a slice and press **Shift+R**.
To grab the next parent slice upward, press **R**.
