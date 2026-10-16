# Console in Depth: Example, Details

<a id="source-example"></a> <a id="source-details"></a>

Take the following example.

```
--- autotest.cfg --
hud_startPaused = "0"
wait_frames 100
screenshot autotestFrames
wait_seconds 5.0
screenshot autotestTime

-- console --
StarterGameLauncher.exe -devmode +map SinglePlayer +exec autotest +quit
```

Here, the operations carried out were:
+ Load the SinglePlayer map.
+ Wait 100 frames.
+ Capture a screenshot named autotestFrames.
+ Wait 5 seconds.
+ Capture a screenshot named autotestTime.
+ Quit the application.

### Details

Commands fall into two categories: blocker and normal.

Each frame, the deferred command list is worked through as a fifo. The list keeps consuming elements for as long as it meets normal commands.

Once a blocker is pulled from the list and run, the process holds until the next frame. For example, `map` and `screenshot` are blockers.

A console command (either a command or a variable) can be flagged as a blocker at declaration time with the `VF_BLOCKFRAME` flag.

These synchronization commands are available.

**Optional Title**

| Command | Type | Description |
| --- | --- | --- |
| wait_frames num: | &lt;int&gt; | Hold for *num* frames before list execution continues. |
| wait_seconds sec: | &lt;float&gt; | Hold for *sec* seconds before list execution continues. |
