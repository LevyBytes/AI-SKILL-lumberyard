# Running the Shader Compiler on Amazon EC2

<a id="source-running-the-shader-compiler-on-amazon-ec2-creating-a-release-app-ios-debugging-and-troubleshooting-building-your-ios-app"></a> <a id="source-overview"></a> <a id="source-running-the-shader-compiler-on-amazon-ec2"></a> <a id="source-running-the-shader-compiler-on-amazon-ec2-1"></a> <a id="source-prerequisites"></a> <a id="source-setting-up-the-amazon-ec2-instance"></a>

Amazon Elastic Compute Cloud (Amazon EC2) offers a [GPU instance] on which you can run the Lumberyard shader compiler for mobile (Android and iOS) and macOS work. As one example, the AWS device farm lets you test a build instead of exposing a PC on a public IP address. Amazon EC2 also has a G2 instance type backing advanced rendering features such as texturing, shadows, and anti-aliasing. For more, see [Amazon EC2 Instances].

Running the Lumberyard shader compiler takes the following:

1. Set up the Amazon EC2 instance.

1. Install virtual network computing (VNC) software.

1. Connect to the shader compiler.

**Topics**
+ [Prerequisites](prerequisites.md#source-prerequisites)
+ [Setting Up the Amazon EC2 Instance](prerequisites.md)
+ [Installing VNC Software](installing-vnc-software.md)
+ [Connecting to the Shader Compiler](installing-vnc-software.md)

### Prerequisites

To run the Lumberyard shader compiler on Amazon EC2, you'll need all of the following:
+ AWS account
+ Familiarity with the [AWS Management Console]
+ Understanding of [Amazon EC2 instances], [VNC], security groups, and the Lumberyard tool chain

### Setting Up the Amazon EC2 Instance

Setting up the Amazon EC2 instance first requires requesting a GPU instance through the [Request to Increase Amazon EC2 Instance Limit] link. Once that's granted, work through the steps below. For details on Windows GPU instances, see [Windows Accelerated Computing Instances].

**To set up the Amazon EC2 instance**

1. Open the Amazon EC2 console.

1. From the console dashboard, choose **Launch Instance**.

1. On the **Amazon Machine Image (AMI)** page, enter **GPU**.

1. In the search results, select **Windows Server 2012 R2 with NVIDIA GRID GPU Driver**.

1. On the **Choose an Instance Type** page, select the **g2.2xlarge** type.

1. Choose **Review and Launch** to let the wizard complete the other configuration settings for you.

1. On the **Add Storage** page, add a drive with sufficient space (512 GB minimum).

1. On the **Add Tags** page, add a memorable tag for the computer. For example, **ShaderCompilerMachine**.

1. On the **Review Instance Launch** page, create a new security group or use an existing one.

1. Open port number **61453** for the shader compiler.

1. On the **Review Instance Launch** page, click **Launch**.

1. When prompted for a key pair, select **Choose an existing key pair**, and then select the key pair that you created when getting set up.

1. When you are ready, select the acknowledgement check box, and then click **Launch Instances**.

1. A confirmation page tells you the instance is spinning up. Click **View Instances** to dismiss that page and head back to the console.
