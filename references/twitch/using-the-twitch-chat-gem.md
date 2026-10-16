# Using the Twitch Chat Gem: Using the Twitch Chat Gem, Gem Usage, Keyword System

<a id="source-using-the-twitch-chat-gem"></a> <a id="source-using-the-twitch-chat-gem-1"></a> <a id="source-gem-usage"></a> <a id="source-keyword-system"></a>

Bringing the Twitch Chat Gem into your project gives you a link to the Twitch IRC, so you can engage players through Twitch ChatPlay.

Through Twitch ChatPlay you get chat commands, polls, and surveys that viewers can fire off from inside the Twitch chat channel.

The setup procedure lives in the [Twitch Chat Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gem-twitch-chatplay.md) documentation.

### Gem Usage

After the gem is in your project and once your Twitch account and OAuth token are in place, connecting to Twitch IRC and joining a channel is possible from C++, Lua, or Script Canvas.

**Connect to Twitch ChatPlay**
Call `ConnectToChatplay` to open a ChatPlay connection, passing your OAuth token as the 1st argument and your username as the 2nd argument. A confirmation that Twitch is connected then arrives over the `TwitchChatPlayNotificationBus`. To pick up that message, subscribe to this bus from C++ or Lua, or just drop in the Script Canvas node.

**Join a channel**
Call `JoinChannel` to enter a Twitch channel. Where your account holds moderator rights on the channel, the moderator features become available to your ChatPlay connection.

**Game usage**
Below are several ways a ChatPlay connection can be put to work inside your game:
+ React to new subscribers of the channel.
+ Watch the channel's messages and screen them through a [keyword system](using-the-twitch-chat-gem.md).
+ Respond to specific keywords.
+ Implement voting using keywords.

Any of these is achievable with a bus call from C++, Lua, or Script Canvas nodes. For sample Lua and Script Canvas usage, browse the `Gems\TwitchChatPlay\Assets` directory.

### Keyword System

With ChatPlay you can scan the messages arriving from Twitch for keywords, and your game can act on them. Keep the following rules and suggestions in mind as you define keywords for your game:

**To create keywords**
The system sets keywords through three functions, the first two of which Script Canvas also exposes. Register any keyword exactly once, picking one of these handlers:

1. **SetKeywordWithDefaultHandler** – Registers a keyword that stays available for the whole session. Its handler is wired automatically to the `TwitchChatPlayNotificationBus`, so triggering the keyword routes messages through that system.

1. **SetKeywordWithFormattedHandler** – Registers a keyword whose result is split apart into separate username and message fields.

1. **SetKeywordWithSpecificHandler** – Attaches a dedicated function that fires whenever its keyword is matched. One handler can cover several keywords, yet distinct keywords can each point at their own handler. As an example, "!vote" might route to a `CountVote` function while "!subscribe" routes to the `PlayFanfare` function.

**To enable or disable keywords**
Toggle keywords on or off with the `ActivateKeywordMatching` command — handy for, say, switching voting on and off at will. When a keyword is no longer needed, drop it with `RemoveKeyword`.

**Choosing and using keywords**
Twitch commonly expresses keywords as `!<keyword> <value>` — for instance, `!vote yes`.

Sticking to this layout keeps your keywords simple, though nothing forces it. Just type your keywords this way and switch the system over to them by setting `UseTwitchPattern` to true.

**Troubleshooting**
When keywords appear unresponsive, confirm that the keywords coming in line up with the keyboard format you picked. Passing the raw messages through, or wiring up a custom handler, can reveal whether players are behaving unexpectedly or whether the built-in keyword matching is simply too narrow for what you need.
