# Cloud Gem Framework Resource Manager Hooks: Cloud Gem Framework Resource Manager Hooks, Cloud Gem Framework Resource Manager Hooks

<a id="source-cloud-gem-framework-resource-manager-hooks-part-1"></a> <a id="source-cloud-gem-framework-resource-manager-hooks"></a>

The Cloud Canvas Resource Manager keeps the AWS resources your game relies on in sync with how those resources are defined in the game's source code. There are times, though, when you'll want to layer extra behavior onto these processes. With the Dynamic Content Cloud Gem, for example, any default packages for the project have to be uploaded right after you create a new deployment.

For cloud gems, the resource manager supplies several Python hook modules. You'll find the code for them in the `resource-manager-code` directory inside the cloud gem's AWS directory (for instance, `\dev\Gems\CloudGemDynamicContent\AWS\resource-manager-code`).

These are the supported modules:
+ `update.py` – Holds functions that run both before and after stack update operations. See [Update Hook Functions](update-hook-functions.md) for more.
+ `command.py` – Holds functions that extend the resource manager with new CLI and GUI support. See [Command Hook Functions](command-hook-functions.md) for more.
