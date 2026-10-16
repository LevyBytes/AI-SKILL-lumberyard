# Using Protected Deployments

<a id="source-using-protected-deployments"></a> <a id="source-using-protected-deployments-1"></a> <a id="source-when-protected-deployments-are-detected"></a> <a id="source-marking-a-deployment-as-protected"></a> <a id="source-viewing-protected-status-in-cloud-canvas-resource-manager"></a>

Cloud Canvas lets you flag particular deployments as protected. That protected status raises the bar against users like programmers, testers, or game developers accidentally hooking a development game client up to live resources.

When someone launches a protected game, a message box warns them that they're about to use a protected deployment. They then get the chance to back out before any potentially damaging data goes across.

The protection feature deliberately relies on a message box that "breaks" automation. Should the scripts running your tests be set to use a protected deployment, the Lumberyard client stalls until a human steps in.

### When Protected Deployments Are Detected

Run a game from Lumberyard Editor and protection is always caught. Run a game from a Windows launcher and protection is caught only while the launcher runs in debug mode.

### Marking a Deployment as Protected

For now, you have to set protection through the `lmbr_aws` command line tool with the `protect-deployment` command.

The `protect-deployment` command takes the parameters below.

`--set <deployment_name>` – Marks the deployment as protected.

`--clear <deployment_name>` – Marks the deployment as not protected.

`--show` - Lists the deployments currently protected.

To see the protected status of deployments, the `list-deployments` or `list-mappings` command works too.

### Viewing Protected Status in Cloud Canvas Resource Manager

Cloud Canvas Resource Manager lets you see, though not alter, the protected status of deployments. The ability to change that status from Lumberyard Editor is slated for a later release.

**Note**
Flagging a deployment as protected won't stop you from deploying or deleting resources via Cloud Canvas Resource Manager or the `lmbr_aws` command line tool; all it does is switch on the warning. So take care not to make needless changes to critical deployments. A fuller model for protecting deployments is planned for a future Lumberyard version.
