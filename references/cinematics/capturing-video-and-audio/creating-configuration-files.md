# Capturing Video and Audio: Creating Configuration Files, Executing the Config Files

<a id="source-creating-configuration-files"></a> <a id="source-executing-the-config-files"></a>

+ So that several recordings all use identical settings, build one configuration file you can apply to each. That way every captured file ends up in the same format.

A sample configuration file:

```
  sys_spec = 4
  Fixed_time_step 0.0333333333
  Capture_file_format jpg
  Capture_folder myrecording
  r_width 1280
  r_height 800
```

The `sys_spec = 4` command pushes the game's graphics settings to "very high" for the best-looking output.
+ To make starting and stopping a recording quicker, you can write two configuration files: one that begins the video and one that ends it.
  + For starting a recording, use a config file like this:

```
    #Sound.DeactivateAudioDevice()
    s_OutputConfig 3
    #Sound.ActivateAudioDevice()
    Capture_frames 1
```
  + For stopping a recording, use a config file like this:

```
    Capture_frames 0
    #Sound.DeactivateAudioDevice()
    s_OutputConfig 0
    #Sound.ActivateAudioDevice()
```

#### Executing the Config Files

To launch the config file, open the console and type the command below:

```
Exec N
```

Here *N* is the name of the config file.
