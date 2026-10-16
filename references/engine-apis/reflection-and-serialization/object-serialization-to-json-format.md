# Object serialization to JSON format

<a id="source-object-serialization-to-json-format-serialize-and-deserialize-json-objects-register-objects-for-serialization-console-variables-for-color-charts-"></a> <a id="source-overview"></a> <a id="source-object-serialization-to-json-format"></a> <a id="source-object-serialization-to-json-format-1"></a>

As of Lumberyard 1.25, objects can be written out to the JSON format. JSON is machine-readable yet still built to be straightforward for people to read and edit, which lets contributors tweak small bits of data without reaching for specialized tools or a detailed XML schema. On top of that, robust and easy JSON support across many programming languages makes it simple to build the build and design tools your project needs outside the Lumberyard editor.

Within Lumberyard, going the JSON serialization route brings these upsides as well:
+ **Minimal serialization** – Only the data that actually pertains to the object gets written; defaults and anything recoverable at runtime are left out. That keeps objects smaller and hand-editing simpler.
+ **Best-effort deserialization** – Pairing with the minimal output, the engine applies as much of the data as it can on the way back in. A field missing from the JSON falls back to a default, and JSON fields the object doesn't recognize are ignored. That makes JSON less error-prone than XML and its rigid structure.
+ **Forgiving** – Thanks to JSON's leniency, serialization and deserialization can carry on even when they hit missing data, emitting a warning (and reporting an error if you ask for one). The same applies to Lumberyard-specific types such as vectors: a 3D vector carrying a stray 4th coordinate just has it ignored and a warning logged. That makes manual edits and custom tooling far safer.
+ **Easier to use with source control** – Merging XML, or getting a legible diff out of it, is something version-control tools tend to handle poorly. Because JSON is flexible and compact, your versioning setup treats its files much the way it treats ordinary text.

This portion of the documentation walks through serializing and deserializing data as JSON, and how Lumberyard's data types map onto JSON's.

**Topics**
+ Serialize and deserialize JSON objects
+ Data types in serialized JSON
