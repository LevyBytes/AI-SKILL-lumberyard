# Reference for Android: Lumberyard project settings for Android — **`rc_pak_job`**



**`rc_pak_job`**
Path to the RC job XML file that stands in for the usual APK expansion file generation in release builds.
The path must be relative to `lumberyard_install_dir/dev/Bin64/rc`.
Type: String (Path)
Default: `" RCJob_Generic_Android_MakeObb.xml"`

**`multi_window_options`**
Information for multi-window support when targeting Android N (API 24) or later.
The window-setting keys this dictionary takes are as follows:
**`enabled`**
Turns multi-window support on or off.
Type: Boolean
Default: `false`
**`default_width`**
The density-independent pixel width the application prefers to launch at in multi-window mode. The figure is in dp, always reckoned against a 160dpi screen (1dp = 1 pixel on a 160dpi screen).
Type: Integer
Default: None
**`default_height`**
The density-independent pixel height the application prefers to launch at in multi-window mode. The figure is in dp, always reckoned against a 160dpi screen (1dp = 1 pixel on a 160dpi screen).
Type: Integer
Default: None
**`min_width`**
The smallest density-independent pixel width at which your application can run in multi-window mode. Drop the window below this and your application gets cropped.
The figure is in dp, always reckoned against a 160dpi screen (1dp = 1 pixel on a 160dpi screen).
Type: Integer
Default: None
**`min_height`**
The smallest density-independent pixel height at which your application can run in multi-window mode. Drop the window below this and your application gets cropped.
The figure is in dp, always reckoned against a 160dpi screen (1dp = 1 pixel on a 160dpi screen).
Type: Integer
Default: None
**`gravity`**
Where the window prefers to first appear when launched in multi-window mode.
See the [Android LinearLayout documentation] for valid values.
Type: String
Default: None
Type: Dictionary
Default: Empty


Prerequisites: [owning command, object or section context](build-command-reference.md), [full section setup and conditions](lumberyard-project-settings-for-android.md).
