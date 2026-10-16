# Cloud Canvas Overview: Identity and Permissions

<a id="source-identity-and-permissions"></a>

To handle a player's identity and gate access to AWS resources in the cloud, lean on the Amazon Cognito service that Cloud Canvas brings in.

Amazon Cognito can mint unique anonymous identities for your players, each bound to a specific device. It can likewise authenticate identities from identity providers such as Login with Amazon, Facebook, or Google. That hands your game a steady player ID able to move smoothly from anonymous play on one device to authenticated play across many. Consider these cases:
+ Players begin your game anonymously and keep their progress on the device. Later, to "upgrade" the experience, you invite them to authenticate through one of the login providers noted. Once a player supplies an authenticated ID, you can park their progress in the cloud, letting them reach it from device to device.
+ You get to dictate which AWS resources players may reach. You might, say, let the "Get the Latest High Scores" Lambda function be invoked by anyone at all, your game and outside websites included. Yet you could restrict the "Submit High Scores" function to your game's players so the high score table stays trustworthy. Cloud Canvas is where you manage permissions like these.


Prerequisites: [owning section or bus context](prerequisites.md).
