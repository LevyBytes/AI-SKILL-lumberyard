# Web Communicator Cloud Gem Authentication and AWS Policies

<a id="source-web-communicator-cloud-gem-authentication-and-aws-policies"></a> <a id="source-web-communicator-cloud-gem-authentication-and-aws-policies-1"></a> <a id="source-amazon-cognito-policy-sample"></a> <a id="source-aws-iot-policy-sample"></a>

Out of the box, the Web Communicator authentication system relies on authenticated Amazon Cognito users together with AWS Signature Version 4. For more information, see [Authenticating Requests (AWS Signature Version 4)] in the *AWS General Reference*.

**Note**
Lumberyard recommends against opening up unauthenticated access. Surrender the say over which clients reach your [AWS IoT] network and you may end up footing surprise charges.

Web Communicator produces two policies for you, both needed to reach AWS IoT:
+ A `PlayerAccess` role permitted to connect, subscribe, and pull messages from whatever AWS resource has been wired into Web Communicator.
+ An AWS IoT policy under which authenticated users present their Amazon Cognito Identity as the connecting client ID. The aggregate channel is then granted exactly the permissions requested by the other cloud gems.

These generated policies work as-is; you needn't alter them. Should you want to tweak them, the sections that follow give reference samples of what gets generated.

### Amazon Cognito Policy Sample

The sample Amazon Cognito policy below grants the `IotPlayerPermissions1` user the rights to connect, subscribe, and receive.

```
{
    "Action": [
        "iot:Connect",
        "iot:Subscribe",
        "iot:Receive"
    ],
    "Resource": [
        "*"
    ],
    "Effect": "Allow",
    "Sid": "IotPlayerPermissions1"
}
```

### AWS IoT Policy Sample

The sample AWS IoT policy below is the kind attached to a client. The policy that ends up applied is an aggregation of the channels drawn from whichever cloud gems the client relies on.

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iot:Connect"
      ],
      "Resource": [
        "arn:aws:iot:us-east-1:123456789012:client/${cognito-identity.amazonaws.com:sub}"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "iot:Receive"
      ],
      "Resource": [
        "*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "iot:Subscribe"
      ],
      "Resource": [
        "arn:aws:iot:us-east-1:123456789012:topicfilter/Gems/CloudGemWebCommunicator/Broadcast",

"arn:aws:iot:us-east-1:123456789012:topicfilter/Gems/CloudGemWebCommunicator/Private/${cognito-identity.amazonaws.com:sub}"
      ]
    }
  ]
}
```
