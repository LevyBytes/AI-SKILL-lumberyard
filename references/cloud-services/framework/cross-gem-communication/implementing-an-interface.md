# Cross\-Gem Communication: Implementing an Interface

<a id="source-implementing-an-interface"></a>

To carry out an interface, a gem's `swagger.json` file puts an `x-cloud-gem-framework-interface-implementation` extension object inside a path object. That interface implementation object carries these properties:
+ `interface` – The complete interface name (`gem-name.interface-name-interface-version`) of the interface being carried out.
+ `module` – Names the Python module directory that holds the API implementation. When left out, the complete interface name is used instead. That directory holds the child modules whose functions are named as the interface definition dictates.

The referenced interface definition and the gem's swagger definition are stitched together before they go up to configure Amazon API Gateway. In effect, the path objects from the interface definition are slotted in as child paths under the path object that declares the interface implementation extension object. To keep them from clashing with definitions from the gem's swagger definition or other interfaces, the data definitions in each interface receive a distinct prefix.

Suppose, for example, the gem's `swagger.json` file holds the following:

```
{
     ...
     "paths": {
           "/foo": {
                "x-cloud-gem-framework-interface-implementation": {
                      "interface": "ExampleGem_ExampleInterface_1_0_0"
                }
           },
           "/bar": {
                "get": ...
           }
     },
     "definitions": {
           "Bar": ...
     }
}
```

And the interface definition holds this:

```
{
    ...
    "paths": {
        "/aaa":{ "get": { ... "$ref": "#/definitions/ExampleData" ... } }
        "/bbb": ...
    },
    "definitions": {
        "ExampleData": ...
    }
}
```

The swagger that results looks roughly like this:

```
{
    ...
    "paths": {
        "/foo/aaa": { "get": { ... "$ref": "#/definitions/ExampleGem_ExampleInterface_1_0_0.ExampleData" ... } }
        "/foo/bbb": ...
        "/bar": {
            "get": ...
        }
    },
    "definitions": {
        "Bar": ...,
    	"ExampleGem_ExampleInterface_1_0_0.ExampleData": ...
    }
}
```

For now, you have to wire the interface into the service code by hand, though tooling to ease the implementation is slated for a later release.

Carry out the interface with the same `@service.api` annotated methods you use for other [service API operations](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-operations.md#cloud-canvas-cgf-service-api-operations-request-execution). To build the API, the functions in your modules have to carry the names dictated by the `[`x-amazon-cloud-canvas-lambda-dispatch`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-cgf-extension-object.md)` extension object. Override those defaults by dropping `x-amazon-cloud-canvas-lambda-dispatch` extension objects that carry module and function properties into your interface definition.

Since the preceding example didn't lean on extension objects to override the defaults, the code that carries out the interface would be laid out like this:

```
api\
    __init__.py
    bar.py
        def get …
    foo_aaa.py
        def get …
    foo_bbb.py
    …
```

**Note**
For now, naming the interface's `path` parameter inside the gem swagger file isn't supported. Declare that `path` parameter within the interface swagger definition file rather than there.


Prerequisites: [owning command, object or section context](defining-an-interface.md).
