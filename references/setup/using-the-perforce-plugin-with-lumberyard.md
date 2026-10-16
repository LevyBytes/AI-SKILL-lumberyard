# Using the Perforce Plugin with Lumberyard: Using the Perforce Plugin with Lumberyard

<a id="source-using-the-perforce-plugin-with-lumberyard"></a> <a id="source-using-the-perforce-plugin-with-lumberyard-1"></a>

For source control, Lumberyard works together with Perforce. Settings are applied through the `p4 set` command, while the Perforce visual client (P4V) handles selectively syncing and submitting changed assets.

Configure the way Lumberyard talks to Perforce through the **Perforce Settings** dialog box. When that dialog box opens, it caches and fills in these settings:
+ **Server** (`P4PORT`)
+ **User** (`P4USER`)
+ **Workspace** (`P4CLIENT`)
+ **Charset** (`P4CHARSET`)
**Note**
`P4_<P4PORT>_CHARSET` gets cached as well. When that value lines up with your current `P4PORT`, it is the one applied; if not, the `P4CHARSET` value takes over. As an illustration, with `P4PORT` set to **my.perforce.server.com:1666**, the engine would apply the value **P4_my.perforce.server.com:1666**.

When a method that supersedes the `p4 set` command supplies your Perforce connection settings, some values can become read-only. These are the connection methods that may take away your ability to edit a setting:
+ Config – This connection setting is governed by a configuration file. When one is found, its path is shown. When none is found, you can inspect the `P4CONFIG` setting.
+ Environment – This connection setting is governed by your system environment. To clear such overrides, look in your system's control panel.

**To use the Perforce plugin menu**

1. In Lumberyard Editor, click the P4 icon in the bottom toolbar.
**Note**
The connection status appears when you hover over the icon.

1. From the drop-down menu, you have these choices:
   + Toggle the plugin by clicking **Enable** or **Disable**. Choosing **Enable** lets you operate online, while choosing **Disable** keeps you working offline.
**Note**
No changes are recorded while offline. Working offline means you have to reconcile your work by hand once you reconnect to Perforce.
   + Click **Settings** to inspect or change your Perforce settings.

Click **Reset** on any value to bring back its default. Once done, click **OK** so your changes take effect.
