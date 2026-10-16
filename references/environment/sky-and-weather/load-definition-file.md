# Load Definition File: Load Definition File, Inputs, Outputs

<a id="source-load-definition-file"></a> <a id="source-load-definition-file-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Loads a time of day preset `XML` file `file_name.xml` and refreshes the sky afterward. The preset file might, for example, carry the name `Time_Of_Day.xml`.

**Contents**
+ Inputs
+ Outputs

Illustration: loaddefinitionfile, timeofdaypresetfile, loadtimeofdayfile ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/load-definition-file.md)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node to load the time of day preset .xml file. |
| File Name | String | Path to the time of day preset `.xml` file. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Success | Boolean | Returns true if the file loads successfully. |
