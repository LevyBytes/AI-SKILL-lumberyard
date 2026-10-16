# Create cinematic sequences: Create cinematic sequences

<a id="source-create-cinematic-sequences"></a> <a id="source-create-cinematic-sequences-1"></a>

Cinematics — also called sequences or cutscenes — are interactive movie animations whose control over objects and events plays out over time. Lumberyard lets you fold such cutscenes into your game.

You can also script events so that a run of objects, animations, and sounds fires off in the game. Players take in these sequences from their own (first person) angle or someone else's (third person).

A sequence is built from the elements below (given top-down), all created and managed out of the Track View:
+ **Node** – Every sequence is headed by a top-level director (scene) node and then holds one or more camera nodes, image effects nodes, and entity nodes.
+ **Track** – Each node, depending on its kind, carries several tracks — position, animation, sound, lighting, text, events, and so on. The track timeline pane is where tracks appear.
+ **Key** – A key fixes a property's value at one moment. As the sequence runs, keys are interpolated from the in and out tangent values you set in the Track View.

**Topics**
+ [Using the Track View Editor](using-the-track-view-editor.md)
+ [Populating a Scene](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-populating-a-scene.md)
+ [Animating Characters in Scenes](animating-characters-in-scenes.md)
+ [Capturing Image Frames](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-image-capture.md)
+ [Debugging Cinematic Scenes with Console Variables](debugging-cinematic-scenes-with-console-variables.md)
