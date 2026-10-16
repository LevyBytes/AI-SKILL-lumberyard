# Understanding Cloud Canvas Resource Manager

<a id="source-understanding-cloud-canvas-resource-manager"></a> <a id="source-understanding-cloud-canvas-resource-manager-1"></a> <a id="source-the-role-of-aws-cloudformation"></a> <a id="source-a-closer-look-at-aws-cloudformation-stacks"></a> <a id="source-cloud-canvas-resource-management"></a> <a id="source-defining-the-resources"></a> <a id="source-deployments"></a>

Developing a game is by nature a local pursuit. The code, assets, and other resources for your game sit in a local copy, and you build, test, and tweak them again and again right on your own computer.

The cloud works differently; it's foreign territory. You push resources "out there" that your game leans on, yet those resources don't reside on your computer. Working with and changing resources in the cloud doesn't play out the way it does for local ones.

That divide is exactly what **Cloud Canvas Resource Manager** spans. It lets you hold local *descriptions* of the AWS cloud resources your game requires while giving you ways to create and work with the real instances of those resources in AWS. Such a resource could take the form of an event-triggered piece of code, a storage bucket for files, or a table in a database.

Illustration: Resource Manager ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-overview.md)).

On team projects, the source code and assets you work with most likely originate in a source control system, and the changes you make reach everyone else on the project through it. Several people can work simultaneously on different versions ("branches") of the code and on different asset versions without stepping on one another.

When your game depends on cloud resources in AWS, multiple people working on the game at once may share those resources. At times you'll need different versions of them to coexist in the cloud. You'll also want to make sure the developers use the cloud resource version that lines up with the code and asset version they're building against.

Illustration: Resource Manager in a team environment ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-overview.md)).

Once the game ships, the players run a production copy while your team keeps a separate, private copy for bug fixes and new content.

There's more you'll want to handle:
+ Keep the in-development copies of game resources out of players' reach
+ Stop developers from introducing changes that might break the live, shipped game
+ Shield player data such as e-mail addresses so team members can't get at it without authorization

The toolkit **Cloud Canvas Resource Manager** gives you covers all of this. With it you can:
+ Keep on hand the descriptions of whichever AWS resources your game relies on
+ Spin up however many copies of those AWS resources your release and development teams call for
+ Lock down who is allowed to reach those resources

### The Role of AWS CloudFormation

Through **Cloud Canvas Resource Manager**, [AWS CloudFormation] is brought into Lumberyard's game development environment. With AWS CloudFormation, the descriptions of the AWS resources you need live in text-file templates that you check into source control and branch and merge just as you would your game's code and other assets. The moment you actually want those resources stood up in AWS, **Cloud Canvas ****Resource Manager** forwards the descriptions on to AWS CloudFormation, which reads the template files and then creates, updates, or removes AWS resources until reality lines up with what the descriptions specify.

Illustration: How Resource Manager leans on AWS CloudFormation to build AWS resources ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-overview.md)).

Resource manager lets you sort your descriptions into however many ***resource groups*** you like. A single group can capture all the resources a game feature needs, say a high score tracking system. For details, see [Resource Definitions](../resource-definitions/game-resource-definitions.md).

Resource manager also lets you stand up as many ***deployments*** of the resources as you require. You might keep one deployment for the dev team, a second for the QA team, and a third for the shipped game, or whatever other setup fits you. Every deployment holds a complete, independent instance of all the project's resources. Deployments are built on AWS CloudFormation ***stack*** resources. For details, see [Resource Deployments](../resource-deployments/configuration-bucket.md).

Inside Lumberyard Editor you get to choose which deployment you want to work against. Build a "QA" deployment and test your game with it, for example, and Lumberyard Editor automatically routes your game code's resource references to the "QA" instance of those resources.

Illustration: Choosing your deployment ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-overview.md)).

Likewise, you get to designate which deployment the game's release builds should run against. For details, see [Resource Mappings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-mappings.md).

Every deployment ships with an AWS managed policy and an AWS role you can use to grant particular AWS users and groups access to that deployment. Players, for instance, are granted access to specific resources inside a deployment. For details, see [Controlling Access to Resources](../controlling-access-to-resources.md).

### A Closer Look at AWS CloudFormation Stacks

A Cloud Canvas Resource manager project is built out of one or more AWS CloudFormation stacks, with each stack's template checked into the project's source control as a file.
+ Exactly one *project stack*, holding the resources that prop up Cloud Canvas Resource Manager itself. Its template, too, lives as a file under the project's source control.
+ However many *deployment stacks* you want. A deployment is a self-contained, full set of every resource the game calls for. Within each deployment stack sits a nested child stack per resource group, and all the deployment stacks share one AWS CloudFormation stack template.
+ For each deployment stack, a matching *deployment access stack*. The access stack lays out the resources, IAM Roles and Amazon Cognito Identity Pools among them, that govern entry to a deployment. It is split off from the deployment stack so that developers can revise the deployment stack without being able to touch the deployment's permissions.
+ However many *resource group stacks* you need. A resource group bundles together the resources tied to some particular game feature, and these stacks exist purely as children of deployment stacks. Every resource group carries its own stack template, which spells out that group's stack for each deployment.

To put numbers on it: with 3 deployments and 4 resource groups you end up with 12 resource group stacks, 3 deployment stacks, 3 deployment access stacks, and 1 project stack, 19 stacks in all. On the template side you'd have 7 stack templates, one for the project stack, one shared by all the deployment stacks, one shared by all the deployment access stacks, and one apiece for each resource group. The scenario is drawn out in the image that follows.

### Cloud Canvas Resource Management

Beyond its role as a bridge to Amazon Web Services, Cloud Canvas also assists in handling your resources. AWS can spin up and administer whatever cloud resources a given game resource group calls for. Once a resource group is implemented, Cloud Canvas deployments let you handle the resources across development, test, and live builds of your title.

### Defining the Resources

Cloud resources get created through AWS CloudFormation templates. [AWS CloudFormation] is an Amazon Web Service that lets you define, build, and administer AWS resources in a predictable, repeatable fashion via templates. Those templates are JSON-formatted text files in which you list the set of resources to be provisioned together as one unit (a stack).

Each resource within a template carries its own AWS CloudFormation definition where you supply the parameters controlling it. Although the templates themselves fall outside this topic's scope, the key point for now is that you could, say, write a template holding one Amazon DynamoDB table alongside two AWS Lambda functions. For a sample AWS CloudFormation template that builds an Amazon DynamoDB table, refer to the [AWS CloudFormation User Guide].

### Deployments

As you develop a new resource group, it may need testing by your quality assurance team. The aim is to hand the test team a usable version of the resource group while your own work continues in parallel. So that the matching resources of each version stay separate, Cloud Canvas lets you set up distinct deployments. A deployment is simply a separate instance of your product's features.

For the situation just described, you might stand up three deployments: one serving the development team, one for the test team, and one for live players. The resources in each deployment stay independent and may hold different data, since (for instance) you wouldn't want test-team entries showing up for actual players.

Cloud Canvas lets you administer every one of these deployments on its own and flip between them freely. Once you've made edits, Cloud Canvas can push the update to your feature or deployment and refresh the matching AWS resources.
