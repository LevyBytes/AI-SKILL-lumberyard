# Engaging Broadcasters and Viewers on Twitch: Engaging Broadcasters and Viewers on Twitch, Prerequisites

<a id="source-engaging-broadcasters-and-viewers-on-twitch"></a> <a id="source-engaging-broadcasters-and-viewers-on-twitch-1"></a> <a id="source-prerequisites"></a>

Thanks to Lumberyard's Twitch integration, you can create games that connect with both broadcasters and viewers on Twitch.

**Twitch ChatPlay**
Lumberyard's Twitch ChatPlay feature lets you craft gameplay that responds to Twitch viewers in real time. As examples, you might build a game where viewers vote on what happens, hand power-ups to the players they favor, or shift the level according to how many viewers are watching the player.

**Twitch JoinIn**
Lumberyard's Twitch JoinIn feature lets you create multiplayer games in which Twitch broadcasters can invite fans to play right alongside them. After an invite, a fan drops into the broadcaster's game with one click in the Twitch chat channel while everyone else keeps watching.

**Twitch API**
The Twitch API in Lumberyard draws on the publicly available RESTful functions laid out in the [Twitch API reference]. Each such function maps to a call on Lumberyard's **TwitchApiRequestBus** that queues an HTTP request, and you watch for the reply over the **TwitchApiNotifyBus**.

### Prerequisites

Adding Twitch support to your Lumberyard project through the Twitch gem requires that you:
+ Be authorized as a Twitch development partner. To register, visit the Twitch Developer Portal at .

**Topics**
+ [Prerequisites](engaging-broadcasters-and-viewers-on-twitch.md#source-prerequisites)
+ [Twitch ChatPlay System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/chatplay-intro.md)
+ [Twitch C++ API Reference](twitch-c-api-reference.md)
