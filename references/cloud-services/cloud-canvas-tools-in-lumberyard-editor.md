# Cloud Canvas Tools in Lumberyard Editor: Cloud Canvas Tools in Lumberyard Editor

<a id="source-cloud-canvas-tools-in-lumberyard-editor"></a> <a id="source-cloud-canvas-tools-in-lumberyard-editor-1"></a>

Connecting your game to AWS is made simple by the tools built into Lumberyard Editor. As a starting point, click **AWS** in the Lumberyard Editor menu bar:

Illustration: AWS menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-intro.md)).

Options on the **AWS** menu are as follows:
+  **Credentials manager** – Pick or administer the AWS profile (or profiles) whose credentials let you into your AWS account. For more information, see [Managing Cloud Canvas Profiles](managing-cloud-canvas-profiles.md).
+  **Cloud Canvas** – Choose from among the following options:
Illustration: Cloud Canvas menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-intro.md)).
  + **Select a Deployment** – Tell Lumberyard Editor which of the project's AWS resource sets it should be operating on. For more information, see [Making a Cloud Canvas Deployment Active](making-a-cloud-canvas-deployment-active.md).
  + **Cloud Canvas Resource Manager** – Set up and look after the AWS resources behind your Lumberyard project. For the concepts behind resource manager, see [Understanding Cloud Canvas Resource Manager](understanding-cloud-canvas-resource-manager/the-role-of-aws-cloud-formation.md).
  + **Dynamic Content Manager** – Handle delivering dynamic content updates to your game by way of AWS. For more information, see [Using Dynamic Content Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md).
+  **Commerce** – Pick from these ways to make money off your game:
  + Produce game-themed T-shirts.
  + Get your Windows and macOS apps out to customers.
+  **GameLift** – Lean on the Amazon GameLift service to stand up and scale session-based multiplayer games quickly without paying anything up front. For more information, see [Amazon GameLift]. The **GameLift** menu itself also has links to more information.
+  **Open AWS Console** – Jump straight to the main AWS Management Console as well as the individual consoles for Amazon Cognito, DynamoDB, Amazon S3, and Lambda:
Illustration: Open the AWS Management Console ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-intro.md)).

These links connect to AWS using whichever AWS profile is currently active. Which profile that is can be set through **Credentials Manager**.
