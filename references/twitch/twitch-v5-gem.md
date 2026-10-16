# Twitch v5 Gem: Twitch v5 Gem, Enable the Twitch v5 Gem

<a id="source-twitch-v5-gem"></a> <a id="source-twitch-v5-gem-1"></a> <a id="source-enable-the-twitch-v5-gem"></a>

The **Twitch v5** Gem wraps the Legacy Twitch v5 RESTful API. Add this Gem to your Lumberyard project to reach the legacy [Twitch API v5] feature set.

**Warning**
Because Twitch API v5 is deprecated, you should consider [migrating] to the current Twitch API, which Lumberyard supports through the newer [Twitch API Gem](twitch-api-gem.md).

For guidance on bringing the Twitch v5 Gem into your Lumberyard project, see [Engaging Broadcasters and Viewers on Twitch](engaging-broadcasters-and-viewers-on-twitch.md).

### Enable the Twitch v5 Gem

Switching the Twitch v5 Gem on goes like this:

1. Use [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md) to add the **Twitch v5** Gem to your project. The **Twitch v5** Gem requires the following Gem as a dependency:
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
