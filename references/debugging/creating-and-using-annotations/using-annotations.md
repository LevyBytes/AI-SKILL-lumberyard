# Creating and Using Annotations: Creating and Using Annotations, Using Annotations, Creating Annotations, Alternatives to `AZ_T`racePrintf

<a id="source-creating-and-using-annotations"></a> <a id="source-creating-and-using-annotations-1"></a> <a id="source-using-annotations"></a> <a id="source-creating-annotations"></a> <a id="source-alternatives-to-az_traceprintf"></a>

****
Released as a preview, Profiler may still change.

Within Profiler, annotations give you a handy way to call out per-frame log information drawn from your application's captured data. Once you understand how Profiler handles annotations, you can adjust your application so they show up in Profiler.

**Topics**
+ [Using Annotations](using-annotations.md)
+ [Creating Annotations](using-annotations.md)
+ [Viewing Annotations in Trace Messages Profiler](viewing-annotations-in-trace-messages-profiler.md)

### Using Annotations

In the Lumberyard Profiler tool, annotations mark the frames in your capture that carry attached log information. They start out turned off.

**To use annotations**

1. Switch annotations on in the Lumberyard Profiler tool by clicking **Configure Annotations**:
Illustration: Configure Annotations ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-annotations-creating-and-using.md)).
Illustration: Configure Annotations dialog box ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-annotations-creating-and-using.md)).

Inside the **Configure Annotations** dialog box you'll find the available annotations alongside their display colors. To learn how to create annotations for your application, see [ Creating Annotations](using-annotations.md).

1. Selecting an annotation in the dialog box drops a marker and a same-colored line into the channel display. You might need to scroll sideways to spot the marker.
Illustration: Annotation marker ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-annotations-creating-and-using.md)).

1. Hover the pointer over an annotation marker to reveal the details of the annotations on that frame. IP addresses are redacted in the example image.
Illustration: Annotation content ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-annotations-creating-and-using.md)).

### Creating Annotations

To make an annotation, you drop a line or two of C++ logging code into your application. That added code tells Lumberyard's logging system to fold the logging information you name into your capture. Lumberyard then converts those logged messages into annotations on your behalf. After that, clicking **Configure Annotations** in Profiler is where you pick which system's annotations get shown (**GridMate** or **MultiplayerProject**, for instance).

To make an annotation, drop a line of C++ code such as the following into your application:

```
AZ_TracePrintf("GridMate","Connection %s => %s (%s) (Connections=%d!\n")
```

Here the first parameter is the trace's window (that is, system) — `GridMate` in this case — and the second is the trace content that appears as the annotation.

This example yields the annotation text below:

`GridMate - Connection <IP_Address>|64090 => <IP_Address>|57455 (Client) (Connections=1)! `

Profiler renders that text like so:

Illustration: Annotation display in Profiler ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-annotations-creating-and-using.md)).

### Alternatives to `AZ_T`racePrintf

Rather than `AZ_TracePrintf`, your code can call `AZ_Error` or `AZ_Warning`, whichever matches the severity you're after. `AZ_TracePrintf` logs a message every time but ranks lowest in terms of inspection concern.

Here is an example using `AZ_Error`:

```
if (networkTableContext.ReadValue(elementIndex,forcedDataSetIndex))
{
    AZ_Error("ScriptComponent",forcedDataSetIndex >= 1 && forcedDataSetIndex <= ScriptComponentReplicaChunk::k_maxScriptableDataSets,"Trying to force Property (%s) to an invalid DataSetIndex(%i).",scriptProperty->m_name.c_str(),forcedDataSetIndex);
    if (forcedDataSetIndex >= 1 && forcedDataSetIndex <= ScriptComponentReplicaChunk::k_maxScriptableDataSets)
    {
        networkedTableValue.SetForcedDataSetIndex(forcedDataSetIndex);
    }
}
else
{
    AZ_Error("ScriptComponent",false,"Trying to force Property (%s) to unknown DataSetIndex. Ignoring field.", scriptProperty->m_name.c_str());
}
```

In this example, an annotation gets created if either error condition is hit.
