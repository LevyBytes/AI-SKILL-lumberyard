# Using Profiler for Networking

<a id="source-using-profiler-for-networking-providing-your-own-interpolation-logic-for-the-transform-component"></a> <a id="source-overview"></a> <a id="source-using-profiler-for-networking"></a> <a id="source-using-profiler-for-networking-1"></a> <a id="source-prerequisites"></a> <a id="source-carrier-profiler"></a> <a id="source-replica-activity-profiler"></a>

****
Profiler is a preview release and may change.

The Lumberyard Profiler tool lets you study how your game consumes network bandwidth, GridMate carrier connections and replica activity included. With the network-specific profilers you can dig further into what particular replica chunks, RPCs, and data sets are doing.

### Prerequisites

This topic takes for granted that you're familiar with Lumberyard networking and the Lumberyard Profiler tool. For Lumberyard networking, see [Using Lumberyard Networking](../using-lumberyard-networking.md). For a primer on the Profiler tool, see [Profiler](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-intro.md).

**Topics**
+ [Prerequisites](prerequisites.md#source-prerequisites)
+ [Carrier Profiler](prerequisites.md)
+ [Replica Activity Profiler](prerequisites.md)

### Carrier Profiler

Within the Profiler tool, the GridMate channel holds **Carrier** and **Replica activity** profiler instances. The Carrier profiler detail view lets you study the bandwidth a chosen GridMate carrier connection is using.

**To open the detail view for the Carrier profiler**
+ Click the **Detailed Profiling Information** icon next to **Carrier** in the GridMate channel.

What you'll see in the Carrier profiler detail view summarizes, from every bit of data captured during the session, the bandwidth flowing through the GridMate carrier for the chosen connection. It reports the following:
  + **Total Sent/Total Received** – The full count of bytes sent and the full count of bytes received over the chosen connection.

+ **User Data Sent/User Data Received** – The user data sent and received over the chosen connection, leaving out the overhead from carrier or connection upkeep.

+ **Packets Sent/Packets Received** – How many packets went out and how many came in.

+ **Return Trip Time (Latency)** – The number of seconds a packet needed for a round trip.

### Replica Activity Profiler

The Replica Activity profiler shows you the amount of replica bandwidth your application consumes.

**To open the Replica Activity profiler**
+ Click the **Detailed Profiling Information** icon next to **Replica activity**.

At the top of the Replica Activity profiler detail view sit a pair of **Bytes Sent** and **Bytes Received** graphs, a toolbar to manage the display runs through the middle, and a table of replicas fills the bottom.

This view helps you learn how much bandwidth one entity consumes and what data gets synchronized in reaction to specific events on specific entities.

Replica activity comes with two main detail views: **Replica** and **Chunk Type**. It opens on **Replica**, but Profiler keeps track of whichever you picked last and reuses it the next time you open replica activity details.
