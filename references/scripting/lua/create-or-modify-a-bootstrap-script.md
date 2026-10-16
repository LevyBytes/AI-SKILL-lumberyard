# Create or modify a bootstrap script: Create or modify a bootstrap script

<a id="source-create-or-modify-a-bootstrap-script"></a> <a id="source-create-or-modify-a-bootstrap-script-1"></a>

Making your Python Asset Builder script reachable by the asset processing system means either adding a `bootstrap.py` file to the path or editing one that already exists. We suggest a spot relative to wherever your Python Asset Builder scripts live, such as one of these:
+ `lumberyard_version\dev\MyProject\Editor\Scripts\bootstrap.py`
+ `lumberyard_version\dev\Gems\MyGem\Editor\Scripts\bootstrap.py`

Register your Python Asset Builder by importing it in the `bootstrap.py` file.

```
import asset_builder_my_asset_type
```

The example above assumes the Python Asset Builder is called `asset_builder_my_asset_type.py` and sits in the same directory as the `bootstrap.py` file.
