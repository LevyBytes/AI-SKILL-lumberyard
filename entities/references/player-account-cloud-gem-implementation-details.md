# Player Account Cloud Gem Implementation Details, The Player Account Sample Level, Communicating To Clients From A Cloud Gem

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Player Account Cloud Gem Implementation Details; The Player Account Sample Level; Communicating to Clients from a Cloud Gem.

## Player Account Cloud Gem Implementation Details

### Player Account Cloud Gem Implementation Details

The API operations covered on this page let you manage player accounts through the [Player Account Cloud Gem Portal](cloud-canvas-cloud-gem-player-account.md).

### Functions and Callbacks

The bulk of Player Account Cloud Gem functions pair with a callback that delivers the call's results. Those results carry either the gathered information or error details. To send calls to and get responses back from the player registration and login component API operations, you rely on the [EBus](ebus-intro.md).

A naming convention governs the callbacks: for any function `X`, its paired callback is called `OnXComplete`. So once an EBus call to `SignUp()` has its response ready, that response is routed over the EBus to `OnSignUpComplete()`. For further examples, see `dev\Gems\CloudGemPlayerAccount\Code\Include\CloudGemPlayerAccount\CloudGemPlayerAccountBus.h`.

The lone exception to this convention is `HasCachedCredentials()`, since it runs synchronously and carries no paired handler.

### Functions for Key Player Account Cloud Gem Tasks

What this section's functions support is creating new accounts, recovering passwords, signing players in, and managing accounts. The bulk of the source for these classes and functions sits in the Lumberyard directory `\dev\Gems\CloudGemPlayerAccount\Code\Source`.

### Creating an Account (CloudGemPlayerAccountBus)

The functions below handle making new accounts.

`SignUp(username, password, attributes)`
Builds an account. Relevant data lives in the `attributes` parameter (for instance, email, address, name, and profile). Signup includes sending the player a confirmation email or text message. A valid email address is needed for password recovery.

`OnSignUpComplete(resultInfo, deliveryDetails, wasConfirmed)`
A callback that delivers the signup's [results](#cloud-canvas-cloud-gem-player-account-details-basicresultinfo-class). Where the confirmation code went is described by the [deliveryDetails](#cloud-canvas-cloud-gem-player-account-details-deliverydetails-class) attribute.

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

### Account Management (CloudGemPlayerAccountSystemComponent)

Every function below requires the player to be signed in.

`ChangePassword(username, previousPassword, proposedPassword)`
Lets a player swap a password without needing a confirmation code.

`DeleteOwnAccount(username)`
Erases the player's account. Treat this function with care.

`GetUser(username)`
Pulls back the attributes (for instance, email, address, name, and profile) tied to the player's account.

`UpdateUserAttributes(username, attributes)`
Refreshes the given set of attributes. Should any update call for verification, confirmation codes go out. The specifics land in the `deliveryDetailsArray` parameter handed to `OnUpdateUserAttributesComplete`. Worth noting: you can update attributes that had no prior associated information.

`VerifyUserAttribute(username, attributeName, confirmationCode)`
After a `UpdateUserAttributes` call, confirms a single attribute that needs verification. The majority of attribute updates need no verification.

`DeleteUserAttributes(username, attributesToDelete)`
Strips the given set of attributes off the player's account. Those attributes can be put back with a `UpdateUserAttributes` call.

### Key Player Account Cloud Gem Classes and Functions

This section walks through the major classes and functions of the Player Account Cloud Gem.

### BasicResultInfo Class

Information returned in nearly every response from the component is gathered together by the `BasicResultInfo` class. The class exposes no run-time functions and holds the following public values:

`wasSuccessful`
A Boolean telling you if the request went through.

`username`
The player's name that the request targeted.

`errorTypeName`
The name of the error type.

`errorTypeValue`
The error type's numeric value. When `errorTypeValue` is 0 or above, it lines up with a standard `CognitoIdentityProviderErrors` value. Otherwise something unexpected went wrong. Most often, the player simply hasn't signed in yet for the operation. For that case, check `errorTypeName` for the error details.

`errorMessage`
A human-readable string spelling out the error.

### DeliveryDetails Class

Details about how confirmation codes get sent to the player are supplied by the `DeliveryDetails` class. It carries the following string functions:

`GetAttributeName()`
Which attribute the confirmation code went out for (for instance, `email`).

`GetDeliveryMedium()`
The medium the confirmation code went out over (for instance, `EMAIL`).

`GetDestination()`
Where the confirmation code was sent. For security the destination is partly masked (for instance, `d***@a***.com`).

### DeliveryDetailsArray Class

A collection of `DeliveryDetails` objects is what the `DeliveryDetailsArray` class holds, and it carries these functions:

`GetSize()`
How many `DeliveryDetails` objects the array holds.

`At(index)`
Hands back a copy of the object sitting at the given index.

### UserAttributeValues Class

`UserAttributeValues` ties attribute names such as `address`, `email`, and `family_name` to their attribute values. An attribute value may be a string of up to 256 characters. As a rule, the attributes are those drawn from the [OpenID Connect specification]. Consult the `UserAttributeValues.h` file for the specifics.

Phone numbers have to obey these formatting rules:
+ A plus (+) sign must lead the phone number, with the country code coming right after.
+ Only the + sign and digits are allowed in the phone number.
+ Before you submit the value, strip out characters like parentheses, spaces, or dashes from the phone number. For example, a phone number based in the United States must take the format `+14325551212`.

### Resource Group

An Amazon Cognito user pool holding every registered player is what the Player Account Cloud Gem relies on. It serves as an authentication provider via `PlayerAccessIdentityPool`. For more, see [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

## The Player Account Sample Level

### The Player Account Sample Level

Inside the CloudGemSamples project you'll find a sample level called `PlayerAccountSample`. Through its menu, players can register an account, confirm their email address, sign in and back out, and reset forgotten passwords over email.

Files that make up the player account sample level are described in the table that follows.

****

| Location | Description |
| --- | --- |
| \dev\CloudGemSamples\Levels\PlayerAccountSample | A level holding an entity that carries the Lua script component. |
| \dev\CloudGemSamples\Scripts\PlayerAccount | The Lua scripts driving the UI canvases and talking to the Player Account Cloud Gem's EBus API. |
| \dev\CloudGemSamples\UI\Canvases\PlayerAccount | The UI canvases shown to the player. |

Keep in mind that the sample's UI canvases have no graphical error-message handling built in; errors go to the console instead. Folding this gem into a real project means routing error messages through the UI canvas yourself. Cases where you'd want that include a mistyped confirmation code or a password that falls short of the minimum length. For more information on using the Player Account Cloud Gem in an existing project, see [Integrating the Player Account Cloud Gem into an Existing Project](cloud-canvas-cloud-gem-player-account-integrating-existing-project.md).

How the UI canvases link together is laid out in the diagram below. For more information on the Amazon Cognito user pool signup process, see the [Signing Up and Confirming User Accounts] page in the [Amazon Cognito Developer Guide].

## Communicating to Clients from a Cloud Gem

### Communicating to Clients from a Cloud Gem

When your cloud gem needs to push messages into the Web Communicator service, it can ride either the default channel the Web Communicator cloud gem ships with or a channel you've defined yourself. Web Communicator can check the message type and pass it along to AWS IoT, which then distributes it to one or more clients.

**Note**
Since the originator of a cross-gem request can't be identified, any cloud gem is free to ask to broadcast on any valid channel. With that in mind, weigh the behavior of every gem in your project that uses [cross-gem communication].

To get your cloud gem pushing events through Web Communicator out to connected clients, work through these steps:

[1. (Optional) Define Broadcast and/or Private Channels](#cloud-canvas-cloud-gem-web-communicator-creating-define-broadcast-andor-private-channels)

[2. Add the Web Communcator Service Interface ID to Your Gem's resource-template.json File](#cloud-canvas-cloud-gem-web-communicator-creating-add-the-web-communcator-service-interface-id-to-your-gems-resource-template.json-file)

[3. Send the Lambda Request from Your Service](#cloud-canvas-cloud-gem-web-communicator-creating-send-the-lambda-request-from-your-service)

[4. Handle the Response on the Client](#cloud-canvas-cloud-gem-web-communicator-creating-handle-the-response-on-the-client)

### 1. (Optional) Define Broadcast and/or Private Channels

If you like, you can declare channels of your own in your cloud gem's `lumberyard_version\dev\Gems\gem_name\AWS\resource-group-settings.json` file. A channel is made up of a unique name, a type (`BROADCAST` or `PRIVATE`), and an optional `CommunicationChannel`. To cut down on how many subscriptions the server needs, the communication channel system lets a channel piggyback on a base channel by embedding the real channel name inside the message. When other cloud gems broadcast their events as [EBus](ebus-intro.md) events, that channel name travels inside the message and is parsed out on the client.

To set up broadcast and/or private channels, add them under the `GemSettings`, `CloudGemWebCommunicator`, `Channels` section of your cloud gem's `resource-group-settings.json` file. The example below comes from the [Dynamic Content](cloud-canvas-cloud-gem-dc-manager.md) cloud gem.

```
{
    "GemSettings":
    {
        "CloudGemWebCommunicator":
        {
            "Channels":
            [
                 {
                      "Name": "CloudGemDynamicContent",
                      "Types": ["BROADCAST","PRIVATE"],
                      "CommunicationChannel": "CloudGemWebCommunicator"
                 }
            ]
       }
    }
}
```

Here is what the relevant fields mean.

****

| Property | Description |
| --- | --- |
| Name | Sets the channel's name. |
| Types | Which channel type to turn on. Valid choices are BROADCAST, PRIVATE, or both. |
| CommunicationChannel | The name of the base WebCommunicator channel (for example, CloudGemWebCommunicator). For efficiency, the channel that truly carries the message is folded into this base channel. The name of the carried channel (here, CloudGemDynamicContent) rides inside the message itself. On the client side, Lumberyard transparently unpacks that name for the EBus handler. |

### 2. Add the Web Communcator Service Interface ID to Your Gem's resource-template.json File

The request API linking your cloud gem to the Web Communicator gem rests on the [cross-gem communication system](cloud-canvas-cgf-service-api-cross-gem-communication.md). The interface for the Web Communicator's `broadcast` and `send` API operations is defined in `lumberyard_version\dev\Gems\CloudGemWebCommunicator\AWS\api-defintion\sendmessage_1_0_0.json`.

For your cloud gem's service Lambda function to be able to call this interface, add an `InterfaceID` property to the `lumberyard_version\dev\Gems\gem_name\AWS\resource-template.json` file.

Within the `ServiceLambdaConfiguration` section, beneath `Properties`, insert a `Services` entry like the one below.

```
"Services": [
    {
        "InterfaceId": "CloudGemWebCommunicator_sendmessage_1_0_0",
        "Optional": "True"
     }
]
```

**Note**
Should you count on the Web Communicator always being there, set the `Optional` property to `False`.

For more information, see the [Using an Interface](cloud-canvas-cgf-service-api-cross-gem-communication.md#cloud-canvas-cgf-service-api-cross-gem-communication-using-an-interface) section of the cross-gem communication topic.

### 3. Send the Lambda Request from Your Service

For your cloud gem to deliver a message to one or more clients, its Lambda code calls the Web Communicator. That call carries the message you want to either broadcast to many clients or hand to a single user.

To begin, inside the Python module you'll be making the messaging request from, add the following import statements.

```
import cgf_lambda_settings
import cgf_service_client
```

### Broadcasting a Message

For a broadcast, call the *__send_communicator_broadcast* function and hand the message text to the `message` parameter, as shown below.

```
def __send_communicator_broadcast(message):
    interface_url = cgf_lambda_settings.get_service_url("CloudGemWebCommunicator_sendmessage_1_0_0")
    if not interface_url:
        print('Messaging interface not found')
        return

client = cgf_service_client.for_url(interface_url, verbose=True, session=boto3._get_default_session())
    result = client.navigate('broadcast').POST({"channel": "CloudGemDynamicContent", "message": message})
```

### Sending a Message Directly to a Client

To deliver a message straight to one client, call the *__send_communicator_direct* function. Just as before, pass the message text through the `message` parameter, but this time also name the specific client in the `client_id` parameter.

```
def __send_communicator_direct(message, client_id):
    interface_url = cgf_lambda_settings.get_service_url("CloudGemWebCommunicator_sendmessage_1_0_0")
    if not interface_url:
        print('Messaging interface not found')
        return

client = cgf_service_client.for_url(interface_url, verbose=True, session=boto3._get_default_session())
    result = client.navigate('send', client_id).POST({"channel": "CloudGemDynamicContent", "message": message})
```

### 4. Handle the Response on the Client

To process the response on the client, subscribe to Web Communicator messages either manually or automatically, then build a handler that deals with the messages as they arrive.

### Requesting a Connection

For a connection request, call the `RequestConnection` function.

```
CloudGemWebCommunicatorRequestBus.Broadcast.RequestConnection("connection_type")
```

For *connection_type*, pass either `WEBSOCKET` or `OPENSSL`.

### Requesting a Registration

For a registration request, call the `RequestRegistration` function.

```
CloudGemWebCommunicatorRequestBus.Broadcast.RequestRegistration("connection_type")
```

For *connection_type*, pass either `WEBSOCKET` or `OPENSSL`.

### Subscribing to Channels

The `RequestChannelList` function lets you request and subscribe to whichever channels the client listens on.

#### Subscribing to All Channels

To request and subscribe to every channel the client needs, call the `RequestChannelList` function.

```
CloudGemWebCommunicatorRequestBus.Broadcast.RequestChannelList()
```

Subscribing to channels one at a time is also possible, but the `RequestChannelList` function is simpler and is the approach you should treat as standard.

#### Subscribing to Individual Channels

To subscribe by hand, call the `RequestSubscribeChannel` function and pass the channel's name in the `channelName` parameter, as shown below.

```
CloudGemWebCommunicatorRequestBus.Broadcast.RequestSubscribeChannel(channelName)
```

**Note**
If you set the `CommunicationChannel` property back in the [channel definitions step](#cloud-canvas-cloud-gem-web-communicator-creating-define-broadcast-andor-private-channels) (meaning you're working with a base channel), supply that value as the `channelName` parameter.

#### Unsubscribing from a Channel

To drop a channel, call the `RequestUnsubscribeChannel` function and pass the channel's name in the `channelName` parameter, as shown below.

```
CloudGemWebCommunicatorRequestBus.Broadcast.RequestUnsubscribeChannel(channelName)
```

### Disconnecting

To disconnect, call the `RequestDisconnect` function.

```
CloudGemWebCommunicatorRequestBus.Broadcast.RequestDisconnect()
```

### Create a Message Handler

Once the client is subscribed to one or more channels, build a message handler to process whatever Web Communicator sends.

#### In Lua

In Lua, within an `OnActivate` call, open an EBus connection that listens for Web Communicator updates:

```
if CloudGemWebCommunicatorUpdateBus ~= nil then
    Debug.Log("Listening for communicator updates")
    self.communicatorUpdateBus = CloudGemWebCommunicatorUpdateBus.Connect(self, WebCommunicator.ModuleEntity)
else
    Debug.Log("Web Communicator not found")
end
```

After that, define your message handler, like the example below.

```
function DynamicContentTest:MessageReceived(channelName, messageData)
    if self:IsDynamicContentUpdate(channelName) then
        Debug.Log("DynamicContent update received: " .. messageData)
        DynamicContentRequestBus.Event.HandleWebCommunicatorUpdate(DynamicContent.ModuleEntity, messageData)
    end
end
```

For a sample Lua script, see `lumberyard_version\dev\CloudGemSamples\Scripts\CommunicatorSample.lua`.

#### In C++

In C++, declare a component handler class along these lines:

```
class SomeHandler :
public CloudGemWebCommunicator::CloudGemWebCommunicatorUpdateBus::Handler
virtual void ConnectionStatusChanged(const AZStd::string& connection) = 0;
virtual void MessageReceived(const AZStd::string& channelName, const AZStd::string& channelMessage) = 0;
virtual void RegistrationStatusChanged(const AZStd::string& registrationStatus) = 0;
virtual void SubscriptionStatusChanged(const AZStd::string& channelName, const AZStd::string& subscriptionStatus) = 0;
Connect:
void SomeHandler::Activate()
{
    CloudGemWebCommunicator::CloudGemWebCommunicatorUpdateBus::Handler::BusConnect();
}
Handle:
void SomeHandler::MessageReceived(const AZStd::string& channelName, const AZStd::string& channelMessage)
{
    DoStuff;
}
```

### Resources

The following are worth consulting for more:
+ For a sample level, see the [CommunicatorSample](cloud-canvas-cloud-gem-web-communicator-sample-level.md) sample level inside the **CloudGemSamples** project.
+ For more on cross-gem communication within Cloud Canvas, see [Cross-Gem Communication](cloud-canvas-cgf-service-api-cross-gem-communication.md).
+ For the Web Communicator cloud gem API, see [Web Communicator Cloud Gem Service API](cloud-canvas-cloud-gem-web-communicator-service-api.md).
+ For the Web Communicator cloud gem source code, see the files under `lumberyard_version\dev\Gems\CloudGemWebCommunicator\Code\` and its subdirectories.
