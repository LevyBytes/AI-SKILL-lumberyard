# Resource Deployments: parameter Property

<a id="source-parameter-property"></a>

The `parameter` property supplies the values for resource template parameters. It has to take the form below.

```
{
    ...
                    "parameter": {
                        "{template-parameter-name-1}": {template-parameter-value-1},
                        ...
                        "{template-parameter-name-n}": {template-parameter-value-n}
                    }
    ...
}
```

Prerequisites: [owning command, object or section context](configuration-bucket.md).
