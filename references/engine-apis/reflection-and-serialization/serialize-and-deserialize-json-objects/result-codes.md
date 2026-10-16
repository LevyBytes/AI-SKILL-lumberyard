# Serialize and deserialize JSON objects: Result codes

<a id="source-result-codes"></a>

To flag errors, warnings, and successful serialization or deserialization, the JSON serializer hands back an `AZ::JsonSerializationResult::ResultCode`. Each result code splits into three pieces — task, processing result, and final outcome — which you read with the `GetTask()`, `GetProcessing()`, and `GetOutcome()` methods respectively. Begin by inspecting the processing to learn whether the task wrapped up cleanly or ran into an error. For anything other than `Success`, the task tells you where in processing the trouble surfaced, and the outcome tells you why it failed.

To turn serialization results into a string, call `AZ::JsonSerializationResult::ResultCode::AppendToString()` and `AZ::JsonSerializationResult::ResultCode::ToString()`, or `AZ::JsonSerializationResult::ResultCode::ToOSString()`.

**Processing results**

`Completed`
Processing completed successfully.

`Altered`
Processing wrapped up after running into an error, and since recovery kicked in, the input and output may not line up exactly.

`PartialAlter`
Processing wrapped up after several errors, recovering by applying more than one alteration along the way.

`Halted`
Processing failed and couldn't finish, signaling an unrecoverable error or some other grave failure.

**Tasks**

`RetrieveInfo`
Pulling information out of the system, such as querying a serialization context.

`CreateDefault`
Building a default instance to furnish default values during processing.

`Convert`
Converting between value types.

`Clear`
Wiping out a field or value.

`ReadField`
Reading a field out of JSON to set an object value.

`WriteValue`
Writing an object value out to a JSON field.

`Merge`
Merging a pair of JSON values or documents.

`CreatePatch`
Building a patch that turns one JSON value into another.

**Outcomes**

`Success`
The task ran through to a clean finish.

`Skipped`
The task passed over a field or value.

`PartialSkip`
The task passed over one or more fields while working through a JSON object or array.

`DefaultsUsed`
The task finished relying solely on default values.

`PartialDefaults`
The task finished using defaults for a portion of the values.

`Unavailable`
The task reached for space that wasn't available.

`Unsupported`
An action the task doesn't support was requested mid-task.

`TypeMismatch`
The source and target had nothing in common, so no type conversion was possible.

`TestFailed`
A test check against a value didn't pass.

`Missing`
A field or value that was required wasn't there.

`Invalid`
A field or element held an invalid value.

`Unknown`
Something the system couldn't make sense of came up mid-task.

`Catastrophic`
Some unidentifiable, unknown catastrophic failure hit while the task was running.


Prerequisites: [owning command, object or section context](serialization.md).
