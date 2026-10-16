# TerrainDataRequestBus API: TerrainDataRequestBus API

<a id="source-terraindatarequestbus-api"></a> <a id="source-terraindatarequestbus-api-1"></a>

Shipping first in Lumberyard release 1.24, `TerrainDataRequestBus` exposes an EBus interface for querying *a terrain* system. Because it sits behind this bus, you can substitute one terrain implementation for another with ease. Under the hood, the **Legacy Terrain** level component relies on the `TerrainDataRequestBus` API.

This EBus uses a single address with a single handler. As a result, no more than one component offering the `TerrainService` service may be live at the same moment.

Provided by the [Legacy Terrain Gem](../legacy-terrain-gem.md), the [Legacy Terrain level component](../legacy-terrain-level-component.md) acts as a `TerrainService` provider and is therefore able to respond to requests sent over the `TerrainDataRequestBus`.

You can find the header for this bus at: *`lumberyard_version`*`/Code/Framework/AzFramework/AzFramework/Terrain/TerrainDataRequestBus.h`.

Everything terrain-related that used to live in *`lumberyard_version`*`/Code/CryEngine/CryCommon/I3DEngine.h` and *`lumberyard_version`*`/Code/CryEngine/CryCommon/ITerrain.h` is now superseded by the `TerrainDataRequestBus` API. Those earlier APIs carry deprecation markers together with pointers to the new replacement. Below is a sample drawn from `I3DEngine.h`:

**I3DEngine.h GetTerrainElevation()**

```
        
//! LUMBERYARD_DEPRECATED(LY-107351) Use AzFramework::Terrain::TerrainDataRequestBus::GetHeight*(Sampler::BILINEAR) instead.
// Summary:
//     Gets the interpolated terrain elevation for a specified location.
// Notes:
//     All x,y values are valid.
// Arguments:
//     x                        - X coordinate of the location
//     y                        - Y coordinate of the location
// Return Value:
//     A float which indicate the elevation level.
virtual float GetTerrainElevation(float x, float y, int nSID = DEFAULT_SID) = 0;
```
