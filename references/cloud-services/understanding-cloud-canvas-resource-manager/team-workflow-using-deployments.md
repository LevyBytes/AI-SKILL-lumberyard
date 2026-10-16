# Understanding Cloud Canvas Resource Manager: Team Workflow Using Deployments, Managing Permissions Using Cloud Canvas

<a id="source-team-workflow-using-deployments"></a> <a id="source-managing-permissions-using-cloud-canvas"></a>

Here is a sample workflow showing how Cloud Canvas deployments operate:

1. The test team finds a bug. You fix the bug in your Lambda code.

1. You switch to the dev deployment and upload the new version of the Lambda function. The Lambda code in the test and live deployments remain untouched for now, and they continue working as is.

1. After you are satisfied that the bug has been fixed, you update the Lambda code in the test deployment. The test team can now test your fix. The live deployment continues unchanged.

1. After the test team approves the fix, you update the live deployment, propagating the fix to your live players without requiring them to download a new version of the game.

### Managing Permissions Using Cloud Canvas

Handling permissions is a core piece of constructing a secure, cloud-connected game. Keeping permissions separate and distinct matters throughout the development, testing, and production phases. Permissions can be assigned to your dev and test teams, to the AWS resources the game relies on, and to the people who play it. The central aim is to lock down your game's AWS resources against hackers and other misuse.

With permissions you can pin down precisely who may perform which actions on the AWS resources that make up your game. Suppose, for instance, that a game feature uploads screenshots; you could create an Amazon S3 bucket to hold them. You might grant the game write access (sending files) to that bucket while withholding read access. That keeps curious users from peeking at whatever has been uploaded. Your team members, on the other hand, can be given read access so they can review and sign off on the files. Cloud Canvas also lets you tune permissions per deployment, so (for example) live and test deployments can carry separate permission sets.

As with features, permissions are defined using AWS CloudFormation templates. Those permissions take effect each time you push an update to your cloud resources through the Cloud Canvas resource management tools.

For more information, see [Controlling Access to Resources](../controlling-access-to-resources.md).


Prerequisites: [owning command, object or section context](the-role-of-aws-cloud-formation.md).
