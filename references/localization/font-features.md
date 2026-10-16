# Font Features: Font Features, Language-Specific Font Assets, Unique Characters



Font Family XML definitions can be grouped using a `lang` attribute. That attribute signals the localization system to load font assets solely for the language that's currently active. For a sample, open the **Samples Project** and, within the **UI Editor**, open `dev/Gems/LyShineExamples/Assets/UI/Fonts/LyShineExamples/NotoSans/NotoSans.fontfamily`.

### Unique Characters

Certain languages carry a wide range of distinct characters. Font XML files include attributes that tune font texture resolution along with the number of slots set aside for holding unique characters. See Configuring Font Quality for further detail.

To watch unique character support work, open the **Samples Project**, then load the **UiFeatures** level. Hit **Ctrl+G** to play the game. Pick **Language Support**, then choose either **Unique Characters: 32px** or **Unique Characters: 64px**.
