# Twitch API Gem: Twitch API Gem, Enable the Twitch API Gem

<a id="source-twitch-api-gem"></a> <a id="source-twitch-api-gem-1"></a> <a id="source-enable-the-twitch-api-gem"></a>

The **Twitch API** Gem wraps the Twitch RESTful API. Add this Gem to your Lumberyard project to tap Twitch features by way of the [Twitch API]. It makes engaging broadcasters and reusing existing Twitch functionality in your game straightforward.

What the Twitch API Gem won't do is fetch the credentials you need to authenticate with the Twitch API — things like the User ID, Application/Client ID, or Bearer tokens. You have to feed that information to the Gem yourself through EBus calls. The kinds of Bearer tokens and how to obtain them are spelled out in the [Authentication] section of the Twitch developer documentation.

For guidance on bringing the Twitch API Gem into your Lumberyard project, see [Engaging Broadcasters and Viewers on Twitch](engaging-broadcasters-and-viewers-on-twitch.md).

### Enable the Twitch API Gem

Switching the Twitch API Gem on goes like this:

1. Use [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md) to add the **TwitchApi** Gem to your project. The **TwitchApi** Gem requires the following Gem as a dependency:
   + **HttpRequestor**

1. Configure your project. Use the following command.

```
   lmbr_waf configure
```

1. Build your project. Use the following command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
```

For more on Gems, see the [Gems system documentation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).
