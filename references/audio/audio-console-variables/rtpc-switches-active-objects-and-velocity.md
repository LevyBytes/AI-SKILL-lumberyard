# Audio Console Variables: s_SetRtpc, s_SetSwitchState, active objects, stopping and velocity



**s_SetRtpc**
Assigns a value to an Audio Rtpc. The first argument is the audio RTPC's name, the second the float value to assign, and the third an optional audio object ID. Hand in that third argument and the RTPC lands on the audio object with that ID; otherwise it lands on the global audio object.

**s_SetSwitchState**
Pushes an audio switch into a given state. The first argument names the audio switch, the second names the switch state to apply, and the third is an optional audio object ID. Provide that third argument and the switch is set on the audio object with that ID; otherwise it is set on the global audio object.

**s_ShowActiveAudioObjectsOnly **
When audio object names get painted on screen, this picks between showing every registered audio object and showing only those tied to active audio triggers.
Default value: 1 (active only)

**s_StopTrigger**
Halts an audio trigger. Name the audio trigger to stop in the first argument; the second, optional, is an audio object ID. Pass that second argument and the trigger halts on the audio object with that ID; otherwise it halts on the global audio object.

**s_VelocityTrackingThreshold**
An audio object withholds any `object_speed` RTPC update from the audio system until its velocity has shifted by at least this much.
Default value: 0.1 (10 cm/s)
