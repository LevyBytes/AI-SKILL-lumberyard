# Creating Custom Motion Events and Parameters Using C\+\+

<a id="source-creating-custom-motion-events-and-parameters-using-c"></a> <a id="source-creating-custom-motion-events-and-parameters-using-c-1"></a>

You're able to write your own event classes with custom parameters and reflect them into the edit context so they're usable in Animation Editor. Defining motion events ahead of time with known parameters cuts the performance cost of complex parameters and lowers the chance of human error.

Within Animation Editor, users can do the following with the events and parameters you've made:
+ Pick which events get attached to motions
+ Supply their own parameter values
+ When two events share the same timing, tack extra parameters onto one event rather than spinning up duplicate events
+ Spin up events that carry complex parameters in short order
+ Color-code motion events with hues of their choosing, building a color scheme that means something to them
+ Persist the event and parameter details to an XML file for later reloading

**Topics**
+ [Creating Motion Events](creating-motion-events.md)
+ [Creating EventData Types](creating-event-data-types/overview.md)
