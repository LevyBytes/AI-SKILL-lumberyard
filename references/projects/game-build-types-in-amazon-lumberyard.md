# Game Build Types in Amazon Lumberyard: Game Build Types in Amazon Lumberyard

<a id="source-game-build-types-in-amazon-lumberyard"></a> <a id="source-game-build-types-in-amazon-lumberyard-1"></a>

Amazon Lumberyard supports a range of build types, one suited to each phase of your development workflow:

**Profile mode builds for game developers, designers, and artists**
+ Delivers an optimized build geared toward game development.
+ Carries performance instrumentation along with debugging output.
+ Builds shaders at runtime, which can call for the remote shader compiler.
+ Talks to Asset Processor and compiles assets on demand.
+ Offers logging, crash reporting, metrics, and similar troubleshooting aids.

**Debug mode builds for programmers**
+ Delivers an unoptimized engine that still carries every feature the profile version does.
+ Layers on extra memory checks and tests.
+ Supplies step-by-step code that lets programmers debug execution.

**Release mode builds for customer previews, demos, and launches**
+ Pulls assets and data only out of `.pak` files.
+ Reads shaders from `.pak` files for speed, though it may compile DirectX shaders at runtime when one isn't present in the `.pak` files.
+ Cannot rely on the virtual file system (VFS) or remote asset access.
+ Skips talking to Asset Processor, since Asset Processor doesn't ship alongside the game.
+ Strips out most logging, instrumentation, profiling, and other measurement metrics.
+ Strips out all developer and programmer conveniences such as the console, cheat commands, command-line parsing, and batch-mode processing.
+ Folds everything into one executable file rather than DLLs.

For how to run each build type and configure builds, see [Waf Commands and Options](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-commands.md)
