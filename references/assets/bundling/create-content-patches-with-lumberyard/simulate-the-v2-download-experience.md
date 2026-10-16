# Create content patches with Lumberyard: Simulate the v2 download experience, Conclusion

<a id="source-simulate-the-v2-download-experience"></a> <a id="source-conclusion"></a>

1. Delete the content patch and v1 data out of your game release:

```
   del %USERPROFILE%\StarterGameRelease\startergame\dlc_level2_v1_to_v2_patch_pc.pak
   del %USERPROFILE%\StarterGameRelease\startergame\dlc_level2_pc.pak
```

1. Copy the level2 v2 content into the release:

```
   copy dlc_level2_v2_pc.pak %USERPROFILE%\StarterGameRelease\startergame
```

1. Launch the starter game and check whether the new 1x1 box shows up in the level2 scene.

```
   %USERPROFILE%\StarterGameRelease\release\StarterGameLauncher.exe +map level2
```

### Conclusion

You've now learned how to generate a content patch and apply it to a game that's already out. With that, here are the general steps for distributing extra content and patches for your Lumberyard game:
+ With your newly created or updated content serving as the seed, generate a complete asset list.
+ Run a *complement* of that list against the original game and engine assets, so only what your new content actually needs survives.
+ Patching content that's already out there means running a *delta* between the patch's asset list and the list for whatever the patch sits on top of.


Prerequisites: [owning section or bus context](prerequisites.md).
