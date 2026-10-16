# Creating and Using Annotations: Viewing Annotations in Trace Messages Profiler

<a id="source-viewing-annotations-in-trace-messages-profiler"></a>

The Trace Messages profiler offers another way to verify your annotations are in place.

Over in the Profiler **Logging** channel, the **Trace messages** profiler details icon — once clicked — reveals which logging systems are active right now:

Illustration: Trace messages details icon ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-annotations-creating-and-using.md)).

The **Trace messages** profiler instance lists every trace message produced from the capture's start through the frame you're analyzing. The oldest message sits at the top and the newest at the bottom:

Illustration: Trace messages details view ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-annotations-creating-and-using.md)).

The **Window Filter** narrows things to a particular system, and the **Message Filter** narrows to the message text you care about.

The example below, filtered on "GridMate", displays the message produced by the line of code added to the application:

Illustration: Trace messages filtered details view ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-annotations-creating-and-using.md)).


Prerequisites: [owning command, object or section context](using-annotations.md).
