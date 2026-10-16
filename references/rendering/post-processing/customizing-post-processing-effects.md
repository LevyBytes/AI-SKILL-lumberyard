# Customizing Post\-Processing Effects: Customizing Post\-Processing Effects, Customizing Post-Processing Effects

<a id="source-customizing-post-processing-effects"></a> <a id="source-customizing-post-processing-effects-1"></a>

Lumberyard ships with post-processing effects that can sharpen your game's graphics and lighting and ease how one effect blends into the next, among them color correction, bloom, and depth of field.

Tune effects by setting their parameters through XML files with the **Script Canvas** editor or Lua scripts, where you can also assemble prioritized groups of effect parameters and turn them on or off.

Effect groups additionally let you specify the following:
+ Curves that blend one effect into the next so the change reads as gradual rather than abrupt
+ A hold setting that keeps the group active until something turns it off
+ Strength that scales according to how far away the camera sits

**Note**
Adding a brand-new effect calls for modifying Lumberyard, whereas adding a new effect group does not.

**Topics**
+ [Post Effect Group XML Files](post-effect-group-xml-files.md)
+ [Enabling and Disabling Effect Groups](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/effect-groups-enabling-disabling.md)
+ [Specifying a Blend Curve for Smooth Effect Transitions](specifying-a-blend-curve-for-smooth-effect-transitions.md)
+ [Setting Effect Strength Based on Camera Distance](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/effect-groups-strength-camera-distance.md)
+ [Using the Screen Fader Effect](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/effect-groups-screen-fader-effect.md)
