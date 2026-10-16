# `deployment` Commands: `deployment` Commands

<a id="source-deployment-commands"></a>

The `lmbr_aws deployment` commands handle Cloud Canvas deployments.

**Note**
From Lumberyard 1.16 onward, the `deployment` commands install, change, or remove gems one after another rather than all at once. That sidesteps problems that crop up in AWS when several resource groups are created, updated, or deleted simultaneously.
You can override this default with the `--parallel` option, as shown in the examples below:

```
lmbr_aws deployment create --deployment deployment_name --parallel
lmbr_aws deployment update --parallel
lmbr_aws deployment delete --deployment deployment_name --parallel
```

**Warning**
Because it sharply raises the chance of errors when you change your deployment, the `--parallel` option is discouraged.


Prerequisites: [common arguments and configuration](../common-arguments.md).
