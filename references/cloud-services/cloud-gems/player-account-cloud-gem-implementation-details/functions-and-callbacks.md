# Player Account Cloud Gem Implementation Details

<a id="source-player-account-cloud-gem-implementation-details-the-player-account-sample-level-communicating-to-clients-from-a-cloud-gem"></a> <a id="source-overview"></a> <a id="source-player-account-cloud-gem-implementation-details"></a> <a id="source-player-account-cloud-gem-implementation-details-1"></a> <a id="source-functions-and-callbacks"></a> <a id="source-functions-for-key-player-account-cloud-gem-tasks"></a> <a id="source-creating-an-account-cloudgemplayeraccountbus"></a> <a id="source-password-recovery-cloudgemplayeraccountsystemcomponent"></a> <a id="source-sign-in-and-sign-out"></a>

The API operations covered on this page let you manage player accounts through the [Player Account Cloud Gem Portal](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account.md).

### Functions and Callbacks

The bulk of Player Account Cloud Gem functions pair with a callback that delivers the call's results. Those results carry either the gathered information or error details. To send calls to and get responses back from the player registration and login component API operations, you rely on the [EBus](../../../engine-apis/reflection-and-serialization/behavior-context/enums.md).

A naming convention governs the callbacks: for any function `X`, its paired callback is called `OnXComplete`. So once an EBus call to `SignUp()` has its response ready, that response is routed over the EBus to `OnSignUpComplete()`. For further examples, see `dev\Gems\CloudGemPlayerAccount\Code\Include\CloudGemPlayerAccount\CloudGemPlayerAccountBus.h`.

The lone exception to this convention is `HasCachedCredentials()`, since it runs synchronously and carries no paired handler.

### Functions for Key Player Account Cloud Gem Tasks

What this section's functions support is creating new accounts, recovering passwords, signing players in, and managing accounts. The bulk of the source for these classes and functions sits in the Lumberyard directory `\dev\Gems\CloudGemPlayerAccount\Code\Source`.

### Creating an Account (CloudGemPlayerAccountBus)

The functions below handle making new accounts.

`SignUp(username, password, attributes)`
Builds an account. Relevant data lives in the `attributes` parameter (for instance, email, address, name, and profile). Signup includes sending the player a confirmation email or text message. A valid email address is needed for password recovery.

`OnSignUpComplete(resultInfo, deliveryDetails, wasConfirmed)`
A callback that delivers the signup's [results](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-details.md#cloud-canvas-cloud-gem-player-account-details-basicresultinfo-class). Where the confirmation code went is described by the [deliveryDetails](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-details.md#cloud-canvas-cloud-gem-player-account-details-deliverydetails-class) attribute.

`ResendConfirmationCode(username)`
Sends the confirmation code to the player once more. Whatever confirmation code the player supplies gets passed along as an argument to `ConfirmSignUp(username, confirmationCode)`.

### Password Recovery (CloudGemPlayerAccountSystemComponent)

Reach for the functions below when a player has lost a password and holds an account with a valid email or phone number.

`ForgotPassword(username)`
Prompts the system to dispatch a confirmation code toward the player.

`OnForgotPasswordComplete(resultInfo, deliveryDetails)`
Carries information about the password reset.

`ConfirmForgotPassword(username, password, confirmationCode)`
Accepts from the player a confirmation code, user name, and fresh password, then puts that new password in place.

### Sign In and Sign Out

The functions below cover signing players into your game and signing them back out.

`InitiateAuth(username, password)`
Call this to sign players in. The sign-in runs in two steps. Once `InitiateAuth` completes, the server poses a challenge the client must answer correctly. For now, authorization by user name and password works; MFA and other extra authentication forms do not.

Signing out happens two ways: `SignOut(username)` and `GlobalSignOut(username)`.

`SignOut`
Purges every bit of cached authentication information from memory, effectively making the player's credentials forgotten. Nothing changes server-side, so that authentication information could still be used if someone knew it. `SignOut` always succeeds, even when the player isn't actually signed in.

`GlobalSignOut`
Voids every access and refresh token belonging to the player across all devices the player might be signed in on. In contrast to `SignOut`, `GlobalSignOut` succeeds only while the player is signed in.
