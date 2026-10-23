# Capturing Video and Audio

<a id="source-capturing-video-and-audio"></a> <a id="source-capturing-video-and-audio-1"></a> <a id="source-preparation"></a> <a id="source-video-settings"></a> <a id="source-frame-size-and-resolution"></a> <a id="source-frames-per-second"></a> <a id="source-video-capture-file-format"></a> <a id="source-video-capture-file-location"></a>

This walkthrough covers configuring the Lumberyard editor (or game) so that it can capture video. The video that Lumberyard produces comes out as individual frames. When you need it, the engine can also write stereo or 5.1 surround audio in `.wav` format. The captured output is editable in any of the widely available video editing packages.

### Preparation

Before you kick off the video and audio streams for capture, you have to set a few options that govern how the video gets recorded. Those options are set through console commands. Rather than typing the commands straight into the console each time, you can save time by writing configuration files that run them for you. Sample configuration files appear later in this topic.

The sections that follow walk through the settings together with the console commands that set them.

### Video Settings

### Frame Size and Resolution

By default, the height and width of frames captured in the editor match the exact view size of your rendered perspective window. You change that view size by re-scaling the perspective window, or by right-clicking the top-right corner of the perspective viewport where the frame size appears.

Lumberyard Editor and Launcher can also capture images at a higher resolution than what is rendered.

The console variables that now pair with Capture Frames are:
+ `r_CustomResHeight=N` - Sets the frame height you want, given as *N* pixels.
+ `r_CustomResWidth=M` - Sets the frame width you want, given as *M* pixels.
+ `r_CustomResMaxSize=P` - Caps the resolution the engine renders frames at, given as *P* pixels.
+ `r_CustomResPreview=R` - Controls whether, and how, the preview shows in the viewport. The values *R* accepts are:
  + `0` - No preview.
  + `1` - The preview is scaled to fit the viewport. This is the default.
  + `2` - The preview renders at the custom resolution, clipped to the viewport.

### Frames Per Second

As you settle on a frames-per-second value, keep the following in mind:
+ NTSC standard video runs at roughly 30 frames per second, which strikes a solid balance between quality and file size.
+ High quality video can reach as high as 60 frames per second, but the quality gain from those extra frames is hard to notice and eats up a lot of disk space.
+ Video below 24 FPS (a cinema standard) won't look smooth.

For a fixed frame rate, use this command:

```
t_fixedstep N
```

Here *N* sets the time step. The time step comes from the formula

```
step = 1 second/<number of frames>
```

A table of common time-step values follows.

****

| FPS | Time Step |
| --- | --- |
| 25 (PAL) | 0.04 |
| 30 | 0.033333333 |
| 60 | 0.0166666667 |

### Video Capture File Format

Captured stills can be saved in a handful of different file formats. For average quality, `.jpeg` is a sensible pick. The  and `.bmp` formats suit higher quality, while `.hdr` is the choice for stills that rely on [high-dynamic-range imaging].

To set the capture file format, use the console command

```
capture_file_format N
```

Here *N* is `jpg`, `bmp`, `tga` or `hdr`.

### Video Capture File Location

By default, captured frames go into the `<root>\CaptureOutput` directory. To point them somewhere else, use the command:

```
capture_folder N
```

Here *N* is the name of the custom directory.

**Warning**
Once a recording begins, the captured frames go into whatever directory is currently set and will overwrite any existing files that share their names. To keep from losing work, set up a separate directory for each recording, or relocate the existing files elsewhere before you start.
