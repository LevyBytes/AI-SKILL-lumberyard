# Twitch Chat Gem: Twitch Chat Gem, Gem Setup

<a id="source-twitch-chat-gem"></a> <a id="source-twitch-chat-gem-1"></a> <a id="source-gem-setup"></a>

The Twitch Chat Gem hands you a flexible framework for crafting tailored game interactions between streamers and their spectators on Twitch — the world's foremost social video platform and gaming community. Bolt Twitch ChatPlay onto your project and connecting to Twitch IRC over WebSocket becomes quick and painless.

Twitch ChatPlay also handles chat commands, polls, and surveys that Twitch viewers can set off from the Twitch chat channel. You might, for example, wire up a `#cheer` chat command that kicks off celebration animations in your game.

### Gem Setup

Putting the Twitch Chat Gem to work in your project takes the following setup:

1. Add the **Twitch Chat API** Gem and the **Websockets** Gem to your project.

The Twitch Chat API Gem has a dependency on the Websockets Gem.

1. Set up the Twitch account the game will use. You'll supply your own username, or whatever username you want standing in for you (a bot id, perhaps, possibly carrying mod permissions in the channel, depending on what you're after).

1. Get a [Twitch OAuth token].
**Important**
Guard this token and **do not share** it publicly! It's effectively your connection password, and anyone you hand it to can impersonate your account.

For more on **Twitch IRC** and authentication, see the [Twitch documentation].

That's everything — the Gem is ready to use. For how to put Twitch ChatPlay to work in your game, see [Intro to ChatPlay](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/chatplay-intro.md) and [Using the Twitch Chat Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/chatplay-using-twitch-chat-gem.md).
