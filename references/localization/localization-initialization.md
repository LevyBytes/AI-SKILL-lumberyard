# Localization Initialization

<a id="source-localization-initialization-localizing-game-projects-ui-system-localization-features-uiimagecomponent-"></a> <a id="source-overview"></a> <a id="source-localization-initialization"></a> <a id="source-localization-initialization-1"></a> <a id="source-localization-manager"></a> <a id="source-console-variables"></a> <a id="source-localizing-text"></a> <a id="source-uitextcomponent"></a>

To bring the localization system online, you need the following:
+ C++ call to initialize the Localization Manager at game startup
+ Tag Definition XML
+ Localized text XML

### Localization Manager

When the game starts, you have to initialize the **Localization Manager** (`ILocalizationManager`) using the tag definition XML.

As an example, here's a code snippet drawn from `dev/SamplesProject/Gem/Code/Source/Core/GameplaySampleGame.cpp` inside the Samples Project:

```
void LoadLocalizationData()
    {
        ILocalizationManager* pLocMan = GetISystem()->GetLocalizationManager();
        if (pLocMan)
        {            
            AZStd::string localizationXml("libs/localization/localization.xml");
            if (pLocMan->InitLocalizationData(localizationXml.c_str()))
            {
                const bool initLocSuccess = pLocMan->LoadLocalizationDataByTag("init");
                AZ_Error("Localization", initLocSuccess, "LoadLocalizationData() failed to load localization file=%s", localizationXml.c_str());
            }
        }
    }
```

What the code sample above accomplishes:
+ Initializes the localization manager with the tag definition XML.
+ Loads every localized text XML for the current language that's grouped under the `init` tag inside the tag definition XML.

### Console Variables

These two console variables, or CVars, have an effect on the localization system:

`g_language`
The name of the language the game is currently using. Defaults to **English**.

`sys_localization_folder`
The directory searched for localization assets. It holds either language PAK files or 'loose' localized text XML files.

For instance, in the Samples Project the game config file `/dev/SamplesProject/game.cfg` sets `sys_localization_folder` to `Localization`. Given the game's directory structure, that puts the location at `dev/SamplesProject/Localization`.

### Localizing Text

Once the localization manager is properly initialized, you can localize text into the current language. You do so by handing in the localization key you want localized.

For example:

```
string locText;
gEnv->pSystem->GetLocalizationManager()->LocalizeString("@ui_Hello", locText);
```

Provided the key `@ui_Hello` has a localization for the current language, `locText` ends up holding the Unicode (UTF8) encoding of the localized value stored in the localized text XML.

### UiTextComponent

Lumberyard's UI System, which lives in the LyShine Gem and is installed by default, includes a text component that automatically localizes text for you. Entering a valid localized text key (`@ui_Hello`, as in the previous example) prompts the engine to swap the rendered string's contents for the localized text. That key has to be localized for the current language.

For source-code examples of calls into the localization manager, open `ui/Gems/LyShine/Code/Source/UiTextComponent.cpp`.
