# deployment list: deployment list

<a id="source-deployment-list"></a>

List every deployment in the local project.

Example output:

```
Name               Status           Reason                                                                        Timestamp          Id
-----------------  ---------------  ----------------------------------------------------------------------------  -----------------  --------------------------------------------------------------------------------------------------------------------------
AnotherDeployment  CREATE_PENDING   Resource is defined in the local project template but does not exist in AWS.
Development        CREATE_COMPLETE                                                                                03/04/16 18:43:11  arn:aws:cloudformation:us-east-2:<ACCOUNTID>:stack/foo-hw-Development-ZDLXUB7FKR94/8e6492f0-e248-11e5-8e7e-50d5ca6e60ae


User Default Deployment:    (none)
Project Default Deployment: Development
Release Deployment:         (none)
```


Prerequisites: [common arguments and configuration](../common-arguments.md).
