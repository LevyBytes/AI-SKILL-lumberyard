# Creating Lumberyard Executables for Linux: Creating Lumberyard Executables for Linux, Prerequisites

<a id="source-creating-lumberyard-executables-for-linux"></a> <a id="source-creating-lumberyard-executables-for-linux-1"></a> <a id="source-prerequisites"></a>

****

| --- |
| This feature is in preview release and is subject to change. |

With Lumberyard you can compile a Windows client for a multiplayer project and have it connect to a Linux dedicated server. For the Windows client to behave correctly against a Linux dedicated server, you have to complete the following:
+ Compile the assets on a Windows computer
+ Compile the server executable for use on a Linux computer
+ Compile a Windows client to use to connect to the Linux server

After these tasks are done, you're free to deploy assets to either a Linux server or a Windows client.

**Topics**
+ Prerequisites
+ Deploy a Lumberyard multiplayer project's server on Linux
+ Testing the Windows Client to Linux Server Connection
+ Preparing the Amazon GameLift Package

### Prerequisites

Building Lumberyard executables for Linux calls for the following:
+ A Windows 10 Lumberyard install set up to compile both your project and the Lumberyard engine.
+ A machine running Ubuntu Bionic (18.04 LTS) on which you hold superuser access and have at least 50Gb of free disk space. That can be a native host, Windows Subsystem for Linux (WSL), or a virtual machine. For guidance on hosting an Ubuntu instance on Amazon Elastic Compute Cloud, see Getting started with Amazon EC2 Linux Instances. When creating an Amazon EC2 instance, choose **Ubuntu 18.04 LTS** for the image and **x86_64** for the architecture so that Lumberyard is supported.

**Important**
Starting in Lumberyard version 1.23, enabling the EMotionFX Gem on Linux means you must also install `libxmu` to run the Linux Dedicated Server. Install `libxmu` with this command:
 `apt install libxmu6`
