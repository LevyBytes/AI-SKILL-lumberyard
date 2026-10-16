# Resource Type Specification: DisplayInfo

<a id="source-displayinfo"></a>

Optional. Holds user interface details to show. For now this is solely *&lt;console-url&gt;*, made up of a *&lt;label&gt;* and a *&lt;url&gt;*. The *&lt;url&gt;* is relative to  and can take the same substitutions as `ArnFormat`.

The example below declares links to view resources in the AWS Management Console and in CloudWatch Logs.

```
"AwsConsoleUrls": [
        {
        "Label": "View resource in AWS console",
        "Url":
          "/lambda/#/functions/<resource-name>"
        },
        {
        "Label": "View CloudWatch Logs",
        "Url":
          "/cloudwatch/?#logStream:group=/aws/lambda/<resource-name>"
        }
        ]
```


Prerequisites: [owning command, object or section context](overview.md).
