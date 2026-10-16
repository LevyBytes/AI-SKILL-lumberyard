# Building the Menus for the Player Account Cloud Gem: Building the Menus for the Player Account Cloud Gem

<a id="source-building-the-menus-for-the-player-account-cloud-gem"></a> <a id="source-building-the-menus-for-the-player-account-cloud-gem-1"></a>

To construct the menus, draw on the code for `CloudGemPlayerAccountRequestBus` and `CloudGemPlayerAccountNotificationBusHandler` found in the `dev\Gems\CloudGemPlayerAccount\Code\Include\CloudGemPlayerAccount\CloudGemPlayerAccountBus.h` file. Bear these points in mind:
+ The bulk of the EBus events wrap Amazon Cognito user pool API operations. For the Amazon Cognito API reference, see [Amazon Cognito Identity Provider].

+ To get the user name of whoever is currently logged in, call the `GetCurrentUser` function, which pairs with an `OnGetCurrentUserComplete` event. Neither this function nor its EBus event belongs to the Amazon Cognito user pool API, yet most API calls depend on them.

+ The `GetCurrentUser` function additionally loads the returned credentials and caches them within the gem's system component. That makes later `GetCurrentUser` calls quicker.

+ Signing in likewise caches the player's credentials within the gem's system component.

To read about Player Account Cloud Gem functions covering account creation, password recovery, signing in and out, and account management, see [Player Account Cloud Gem Implementation Details](player-account-cloud-gem-implementation-details/functions-and-callbacks.md).
