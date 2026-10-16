# mappings list: mappings list

<a id="source-mappings-list"></a>

Show how logical resource names map to physical ones.

Example output:

```
Name                                     Type                         Id
---------------------------------------  ---------------------------  ----------------------------------------------------------------
HelloWorld.SayHello                      AWS::Lambda::Function        foo-hw-Development-ZDLXUB7FKR94-HelloWo-SayHello-1FADMFNE5M1CO
PlayerAccessIdentityPool                 Custom::CognitoIdentityPool  us-east-2:108f6d6a-f929-4212-9947-a03269b9582e
PlayerLoginIdentityPool                  Custom::CognitoIdentityPool  us-east-2:3020e175-0ddd-4860-8dad-1db57162cbb2
PlayerAccessTokenExchange  AWS::Lambda::Function        foo-hw-PlayerAccessTokenExchange-1BG6JJ94IZAUV
account_id                               Configuration                <ACCOUNTID>
region                                   Configuration                us-east-2
```


Prerequisites: [common arguments and configuration](../common-arguments.md).
