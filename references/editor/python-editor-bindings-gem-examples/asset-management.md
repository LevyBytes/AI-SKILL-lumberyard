# Python Editor Bindings Gem Examples: Asset management

<a id="source-asset-management"></a>

A handful of methods are surfaced by the editor automation API for managing assets, all through the `azlmbr.asset.AssetCatalogRequestBus` bus.

```
# type: azlmbr.asset.AssetId
#   - method: IsValid()

# Retrieves an asset-root-relative path by Id.
# input: asset Id (azlmbr.asset.AssetId)
# output: (string) relative file path if it's in the catalog, otherwise an empty string
'GetAssetPathById'

# Retrieves an asset Id given a full or asset-root-relative path.
# input: asset path (string) asset full or asset-root relative path
# input: typeToRegister (azlmbr.math.Uuid) if autoRegisterIfNotFound is setand the asset isn't already registered, it will be registered as this type
# input: autoRegisterIfNotFound (bool) registers the asset if not already in the catalog
# output: (azlmbr.asset.AssetId) valid AssetId if it's in the registry, otherwise an empty AssetId
'GetAssetIdByPath'
```

**Example usage**:

```
import azlmbr.bus as bus
import azlmbr.math

emptyTypeId = azlmbr.math.Uuid()

# get the cube asset ID
bRegisterType = False
cubeAssetId =  azlmbr.asset.AssetCatalogRequestBus(bus.Broadcast, 'GetAssetIdByPath', 'objects/default/primitive_cube.cgf', emptyTypeId, bRegisterType)
print ('cube asset ID validity is {}'.format(cubeAssetId.IsValid()))

# get the cube path name (relative in project)
cubePath =  azlmbr.asset.AssetCatalogRequestBus(bus.Broadcast, 'GetAssetPathById', cubeAssetId)
print ('cube asset path is {}'.format(cubePath))
```

Prerequisites: [owning Python Editor Bindings Gem Examples context](level-management.md).
