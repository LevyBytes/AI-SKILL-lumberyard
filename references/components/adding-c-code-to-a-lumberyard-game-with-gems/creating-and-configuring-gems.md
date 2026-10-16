# Adding C\+\+ Code to a Lumberyard Game with Gems

<a id="source-adding-c-code-to-a-lumberyard-game-with-gems-registering-your-component"></a> <a id="source-overview"></a> <a id="source-adding-c-code-to-a-lumberyard-game-with-gems"></a> <a id="source-adding-c-code-to-a-lumberyard-game-with-gems-1"></a> <a id="source-creating-and-configuring-gems"></a>

A [gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md) is how you bring C++ code or assets into your Lumberyard game. The pages below walk through building a gem and the assorted ways you can put code inside it.

### Creating and Configuring Gems

There is nothing complicated about making a gem. Follow the steps in [Add modular features and assets with Gems](../../gems/add-modular-features-and-assets-with-gems.md) to create or turn on a gem for your project. Whatever gem you create or enable ends up in the `\dev\Gems\<gem name>` directory. A gem's folder layout resembles the example that follows. Not every directory shown will necessarily appear in your gem.

```
\3rdParty
\Assets
\Code
    \Include
    \Source
    \Tests
\External
```
+ `3rdParty` – Holds third-party definition files that belong specifically to the gem.
+ `Assets` – Holds assets specific to the gem that get bundled into the game project.
+ `Code\Include` – An extra header include path that the gem adds to a game project using it.
+ `Code\Source` – Holds the gem's source code.
+ `Code\Tests` – Holds unit-test source code for projects compiled in a test configuration.
+ `External` – Holds the gem's own external libraries, the ones it depends on.
