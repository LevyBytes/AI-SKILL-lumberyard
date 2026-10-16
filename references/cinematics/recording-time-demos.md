# Recording Time Demos: Recording Time Demos, Overview, Recording Controls, Related Console Variables

<a id="source-recording-time-demos"></a> <a id="source-recording-time-demos-1"></a> <a id="source-overview-1"></a> <a id="source-recording-controls"></a> <a id="source-related-console-variables"></a>

Player input together with camera motion can be captured and replayed inside Lumberyard Editor.

**Note**
Certain player actions, vehicle movement among them, can't be recorded.

Working with the feature means entering game mode within Lumberyard Editor and recording from there. You enter game mode by pressing **Ctrl+G** once a level has finished loading, or by opening the level in pure-game mode.

The console and the `timedemo.log` file — found in the directory matching the level in use — both show output resembling this:

```
TimeDemo Run 131 Finished.
Play Time: 3.96s, Average FPS: 50.48
Min FPS: 0.63 at frame 117, Max FPS: 69.84 at frame 189
Average Tri/Sec: 14037316, Tri/Frame: 278071
Recorded/Played Tris ratio: 0.99
```

### Recording Controls

**Optional Title**

| Command | Keystroke | Console Commands |
| --- | --- | --- |
| Start Recording | Ctrl + PrintScreen | record |
| End Recording | Ctrl + Break | stoprecording |
| Start Playback | Shift + PrintScreen | demo |
| Stop Playback | Ctrl + Break | stopdemo |

### Related Console Variables
+ `stopdemo` – Halts a time demo that's currently playing.
+ `demo demoname` – Runs the time demo held in the named file.
+ `demo_fixed_timestep` – Sets how many updates occur each second.
+ `demo_panoramic` – Switches playback to a panoramic view.
+ `demo_restart_level N` – Reloads the level at the close of every loop. Possible values for *N*: 0 = Off; 1 = use quicksave on first playback; 2 = load level start.
+ `demo_ai` – Turns AI on or off for the duration of the demo.
+ `demo_savestats` – Writes out level stats once a loop ends.
+ `demo_max_frames` – Caps how many frames get saved.
+ `demo_screenshot_frame N` – Captures a screenshot of the named frame as the demo plays. Feed *N* a negative value and it grabs a screenshot every *N* frame.
+ `demo_quit` – Closes the game once the demo run wraps up.
+ `demo_noinfo` – Hides the information display while the demo plays.
+ `demo_scroll_pause` – Lets the **ScrollLock** key pause demo play and recording.
+ `demo_num_runs` – Sets how many times the demo loops.
+ `demo_profile` – Switches on demo profiling.
+ `demo_file` – Names the time demo file.
