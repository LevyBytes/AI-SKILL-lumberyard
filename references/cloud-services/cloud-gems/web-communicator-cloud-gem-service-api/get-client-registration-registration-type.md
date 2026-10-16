# Web Communicator Cloud Gem Service API

<a id="source-get-clientregistrationregistration_type"></a> <a id="source-portal-requests"></a> <a id="source-get-portalchannel"></a> <a id="source-post-portalchannel"></a> <a id="source-get-portalusers"></a> <a id="source-post-portalusers"></a>

Asks to register a new client. Hands back a `RegistrationResult` object along with a `ChannelRequestResult` object.

**Request Parameters**

| Name | Type | Description |
| --- | --- | --- |
| registration_type | String | The connection type the client uses. Give OPENSSL or WEBSOCKET. |

**RegistrationResult Object**

| Name | Type | Description |
| --- | --- | --- |
| ConnectionType | String | Either OPENSSL or WEBSOCKET. |
| DeviceCert | String | A one-time device certificate, for OpenSSL connections. |
| Endpoint | String | The AWS IoT connection address. |
| EndpointPort | Double | The AWS IoT connection port. |
| PrivateKey | String | A one-time private key, for OpenSSL connections. |
| Result | String | Either DENIED or SUCCESS. |

The `ChannelRequestResult` object holds a `ChannelRequestResultArray` object.

The `ChannelRequestResultArray` object holds a `ChannelInfo` object.

For what the `ChannelInfo` object contains, see [GET /client/channels](general-requests.md).

### Portal Requests

### GET /portal/channel

Lists every requested channel, each with its `CommunicationChannel` or subscription channel.

### POST /portal/channel

Issues a request from the Cloud Gem Portal to broadcast onto a channel. Hands back a response from AWS IoT.

A `BroadcastRequest` object serves as the request parameter.

For what the `BroadcastRequest` object contains, see [POST /client/channel](general-requests.md).

### GET /portal/users

Hands back the list of users to show in the web portal. That list comes inside a `PortalUserListResults` object.

The `PortalUserListResults` object holds a `PortalUserListResultArray`.

The `PortalUserListResultArray` holds a `PortalSetUserStatus` object.

**PortalSetUserStatus Object**

| Name | Type | Description |
| --- | --- | --- |
| ClientID | String | The Amazon Cognito Identity belonging to each user. |
| RegistrationStatus | String | Either REGISTERED or BANNED. |

### POST /portal/users

A request from the portal to change a user's registration status. On success, it adjusts the user's AWS IoT policy to ban or unban them. Hands back a `PortalSetUserStatus` object carrying the user's new status.

A `PortalSetUserStatus` object serves as the request parameter.

For what the `PortalSetUserStatus` object contains, see [GET /portal/users](get-client-registration-registration-type.md).

Prerequisites: [owning command, object or section context](general-requests.md).
