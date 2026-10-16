# Capturing Video and Audio

<a id="source-starting-and-ending-the-video-recording"></a> <a id="source-audio-settings"></a> <a id="source-deactivating-the-sound-system"></a> <a id="source-reactivating-the-sound-system"></a> <a id="source-configuration-files"></a>

With the values from the earlier sections in place, you can begin the recording using this command:

```
capture_frames N
```

Set *N* to **1** to begin recording; set *N* to **0** to end it.

### Audio Settings

To begin, decide whether you need stereo or 5.1 surround audio, then adjust your audio settings to match in the Windows control panel.

### Deactivating the Sound System

Once you've loaded the level you intend to capture, you have to turn off the sound system so the audio output can be redirected to a file. Deactivate the sound system with the command:

```
#Sound.DeactivateAudioDevice()
```

This sends the sound output into a `.wav` file in the game's root directory. The audio won't play in real time; instead it's tied exactly to the time step you set earlier.

To write the captured sound, use the command:

```
s_OutputConfig N
```

Setting *N* to `3` turns on the non-realtime writing of sound into the `.wav` file. Setting *N* to `0` selects auto-detection (the default).

### Reactivating the Sound System

To restore the sound system, use the command:

```
#Sound.ActivateAudioDevice()
```

This produces a `.wav` file in the game's root directory. Writing to that file continues until you run the following sequence of commands to deactivate the audio device:

```
#Sound.DeactivateAudioDevice()
```

```
s_OutputConfig 0
```

```
#Sound.ActivateAudioDevice()
```

**Tip**
These commands do reset the sound system, yet some sounds stay silent until they're triggered correctly again — looped sounds especially. To get looped sounds going, start recording the video and audio first, then walk into whatever area sets off the looped sounds you want captured.

### Configuration Files
