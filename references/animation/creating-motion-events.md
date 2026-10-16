# Creating Motion Events: Creating Motion Events

<a id="source-creating-motion-events"></a> <a id="source-creating-motion-events-1"></a>

Deriving from `EMotionFX::Event`, the `EMotionFX::MotionEvent` class captures an event occurring at a set time or span of time over the course of a motion.

Among the things a motion event might trigger are playing a footstep sound, spawning a particle system, or running a script. Since motion events are entirely generic, EMotion FX leaves their handling to you — you have to create and handle whatever events your game calls for.

Every motion event holds a list of `[`EventData`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-custom-events-parameters-creating-eventdata-types.md)` instances bound to it. An event handler reads that `EventData` list to carry out the necessary actions.

A motion event table stores all motion events. That table (see `Motion.h`) holds the data for the event types and parameters that events can share among themselves.

For listening to motion events, hook into the `ActorNotificationBus` and supply an implementation of `OnMotionEvent()`.

For details on building `EventData` instances and attaching motion events to a motion, see [Creating EventData Types](creating-event-data-types/overview.md).

**Topics**
+ [MotionEvent Public Member Functions](motion-event-public-member-functions/overview.md)
