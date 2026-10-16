# Compute Farm Cloud Gem: Compute Farm Cloud Gem, Workflow Summary, Account Limits

<a id="source-compute-farm-cloud-gem"></a> <a id="source-compute-farm-cloud-gem-1"></a> <a id="source-workflow-summary"></a> <a id="source-account-limits"></a>

****

| --- |
|  Support for this cloud Gem has ended and it is deprecated. Part of it stopped working once Lumberyard 1.28 dropped the Cloud Gem Portal it relied on. For documentation covering this Gem in earlier Lumberyard releases, look in the [Documentation Archive].  |

For divide-and-conquer jobs at scale, the Compute Farm cloud gem spreads the work across a fleet of Amazon EC2 instances. It shines on demanding, compute-bound Windows jobs such as nav mesh generation, static lightmap baking, and terrain generation. Broadly, it targets workloads that parallelize well through recursive subdivision.

Three pieces make up the Compute Farm cloud gem:

1. **Harness** – The gem's controller, which coordinates the job. It's a Python script running on every Amazon EC2 instance, looping endlessly to poll the [Amazon Simple Workflow Service (SWF)] for pending decisions and activities to execute. You're free to tailor the harness to your own needs.

1. **[Amazon Machine Image (AMI)]** – A snapshot of the machine that does the work. The AMI has to come loaded with every piece of software the job needs plus a copy of the harness. A script for building the AMI ships with the Compute Farm cloud gem.

1. **Launch Configuration and Auto Scaling Group** – Once the AMI exists, set up an [Amazon EC2 Launch Configuration] and an [Amazon EC2 Auto Scaling Group] to govern the fleet of Amazon EC2 instances that runs the AMI. The instance count you want is set on the Auto Scaling Group.

### Workflow Summary

Driven by events it pulls from [Amazon SWF], the harness runs work in three categories: **divide**, **build**, and **merge**.

You extend the harness with Python scripts that carry out these three jobs for whatever you're targeting. In the dictionary-sorting sample bundled with the cloud gem, the three jobs play out like this:
+ **Divide** a dictionary of words into several pieces.
+ **Build** a sorted slice of the dictionary out of one subset.
+ **Merge** two already-sorted subsets back together into a single sorted one.

For a top-level walkthrough and demo of the Compute Farm cloud gem applied to large-scale terrain generation, watch the [2018 GDC classroom session] on YouTube. If that specific implementation interests you, get in touch at lumberyard-feedback@amazon.com

### Account Limits

How far you can push the Compute Farm cloud gem depends on the limits set on your AWS account. These are the ones you're most apt to bump into:
+ Caps on how many on-demand Amazon EC2 instances of a given type you may run at once. For details, see [Q: How many instances can I run in Amazon EC2?]
+ Caps on your EBS volume storage. For details, see [Amazon Elastic Block Store (Amazon EBS) Limits] in the *Amazon Web Services General Reference*.
+ With many instances active, throttling caps on Amazon SWF. For details, see [Amazon SWF Limits] in the *Amazon Simple Workflow Service Developer Guide*.

If you need any of these raised, head to the [AWS Support Center].
