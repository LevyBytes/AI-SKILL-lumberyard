# Object serialization: Object serialization

<a id="source-object-serialization"></a> <a id="source-object-serialization-1"></a>

Object serialization in the Lumberyard engine lets you keep objects around between sessions, ship them across to other clients, or move them back and forth between the editor and the engine. Its JSON-based system aims to stay readable and editable by people, whereas its XML system underpins a lot of the existing Lumberyard tooling. There's also a binary serialization path that the Asset Processor uses behind the scenes.

This part of the documentation shows you how to register classes and enums so they can be serialized, and how to work with the JSON serializers. For XML serialization aimed at Lumberyard tools, see Serialization Context and Reflecting a Component for Serialization and Editing.
