# function get-log: function get-log

<a id="source-function-get-log"></a>

Pulls data out of a CloudWatch Logs log file.

On top of the [Common Arguments](../common-arguments.md), the `function get-log` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. A deployment's name. Give this and you must also give `--resource-group`. Leave it off and the function has to exist in the project stack.
+ `--function {function-name}` or `-f {function-name}`

Required. The logical name of a Lambda function resource.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Optional. A resource group's name. Give this and you must also give `--deployment`.
+ `--log-stream-name {log-stream-name}` or `-l {log-stream-name}`

Optional. A full or partial log stream name. Left off, the newest log stream is shown.


Prerequisites: [common arguments and configuration](../common-arguments.md).
