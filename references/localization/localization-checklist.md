# Localization Checklist: Localization Checklist

<a id="source-localization-checklist"></a> <a id="source-localization-checklist-1"></a>

Before localization works in your game, confirm that you've taken care of the following:

1. Built a tag definition XML and dropped it inside your game project directory.

1. Built localized text XML assets for one or more languages, likewise placed inside your game project directory.

1. Set the `g_language` and `sys_localization_folder` console variables as needed.
   + `g_language` defaults to English.
   + `sys_localization_folder` has to point at a game project sub-directory where your localized text XML assets sit in language-specific sub-directories.

1. Brought up the Localization Manager in your game's startup code.

With those steps done, you can begin localizing text by handing the localized key string to the localization manager. Keep in mind that certain Lumberyard systems, the UI System among them, already try to localize text on your behalf.
