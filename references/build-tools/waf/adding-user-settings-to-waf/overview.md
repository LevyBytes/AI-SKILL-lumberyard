# Adding User Settings to Waf: Adding User Settings To Waf, Adding A Game Project, Using Waf, Overview, Adding User Settings to Waf

<a id="source-adding-user-settings-to-waf-adding-a-game-project-using-waf"></a> <a id="source-overview"></a> <a id="source-adding-user-settings-to-waf"></a> <a id="source-adding-user-settings-to-waf-1"></a>

A fresh user setting can be introduced by editing the `default_settings.json` file inside the `Waf` folder at the root. Follow the conventions already present in that file and adapt them to your needs. Once your setting is in place, at least three utility functions are required so that both the GUI and console can validate it.

Define these utility functions by adding the following to `default_settings.py`:
+ **Getter** – Retrieves the value of your new setting and performs necessary transformations
+ **Validator** (optional) – Validates new values
+ **Hinter** (optional) – Tells GUI the available options

The sections that follow describe each of these functions in more detail.

These functions may also live in any new .py file, provided you register that module at build and configure time. Load the file with this command:

```
(opt.load('<YOUR PYTHON NAME>', tooldir='<DIRECTORY WHERE ITS STORED>')
```
