# The Player Account Sample Level: The Player Account Sample Level

<a id="source-the-player-account-sample-level"></a> <a id="source-the-player-account-sample-level-1"></a>

Inside the CloudGemSamples project you'll find a sample level called `PlayerAccountSample`. Through its menu, players can register an account, confirm their email address, sign in and back out, and reset forgotten passwords over email.

Files that make up the player account sample level are described in the table that follows.

****

| Location | Description |
| --- | --- |
| \dev\CloudGemSamples\Levels\PlayerAccountSample | A level holding an entity that carries the Lua script component. |
| \dev\CloudGemSamples\Scripts\PlayerAccount | The Lua scripts driving the UI canvases and talking to the Player Account Cloud Gem's EBus API. |
| \dev\CloudGemSamples\UI\Canvases\PlayerAccount | The UI canvases shown to the player. |

Keep in mind that the sample's UI canvases have no graphical error-message handling built in; errors go to the console instead. Folding this gem into a real project means routing error messages through the UI canvas yourself. Cases where you'd want that include a mistyped confirmation code or a password that falls short of the minimum length. For more information on using the Player Account Cloud Gem in an existing project, see [Integrating the Player Account Cloud Gem into an Existing Project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-integrating-existing-project.md).

How the UI canvases link together is laid out in the diagram below. For more information on the Amazon Cognito user pool signup process, see the [Signing Up and Confirming User Accounts] page in the [Amazon Cognito Developer Guide].
