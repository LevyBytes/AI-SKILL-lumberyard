# Legacy Sample Project \(GameSDK\): Legacy Sample Project \(GameSDK\), Legacy Sample Project (GameSDK)

<a id="source-legacy-sample-project-gamesdk"></a> <a id="source-legacy-sample-project-gamesdk-1"></a>

Shipped with Lumberyard is a package called the Legacy Game Sample, which illustrates how to make use of Lumberyard features such as CryAction and CryAISystem. This fully working game puts in place the parts a game needs to talk to several of Lumberyard's low-level systems. For anyone who knows CryEngine, the legacy game sample amounts to a reworked take on the GameSDK project.

The legacy game sample is handy for gauging the impact of edits you make to the engine core and for confirming those edits don't trigger unintended side effects. Treat it as a reference for how to communicate with Lumberyard engine systems. We'd advise against building a brand-new game on top of it.

**Note**
Only Windows runs the legacy game sample; console and mobile devices aren't supported. The sample works with Lumberyard 1.9 and earlier.

**To download and access GameSDK**

1. Grab the `GameSDK.zip` package from [Lumberyard Previous Versions] and unpack it into your Lumberyard directory — for instance, `\lumberyard\1.x.0.0`.

1. Launch [Lumberyard Setup Assistant](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-launcher-using.md), and from the **Summary** page click **Project Configurator**.
**Note**
For the GameSDK project to start up properly, you have to open the Project Configurator by way of Lumberyard Setup Assistant. That path lets Lumberyard Setup Assistant move the SDKs it needs out of the `3rdParty` directory and into the `dev\GameSDK` directory.

1. In the Project Configurator, pick **GameSDK**.

1. Click **Set as default**, then close the Project Configurator.

1. [Rebuild](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md) the GameSDK project.

1. Bring up Lumberyard Setup Assistant. From the **Summary** page, click **Launch editor**.

**Note**
Reaching the audio for this project calls for Audiokinetic Wave Works Interactive Sound Engine (Wwise) version 2014.1.14 or newer.
