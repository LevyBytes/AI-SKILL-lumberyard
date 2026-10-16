# Player Account Cloud Gem Implementation Details

<a id="source-account-management-cloudgemplayeraccountsystemcomponent"></a> <a id="source-key-player-account-cloud-gem-classes-and-functions"></a> <a id="source-basicresultinfo-class"></a> <a id="source-deliverydetails-class"></a> <a id="source-deliverydetailsarray-class"></a> <a id="source-userattributevalues-class"></a> <a id="source-resource-group"></a>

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

An Amazon Cognito user pool holding every registered player is what the Player Account Cloud Gem relies on. It serves as an authentication provider via `PlayerAccessIdentityPool`. For more, see [Controlling Access to Resources](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-setting-access-permissions.md).


Prerequisites: [owning section or bus context](functions-and-callbacks.md).
