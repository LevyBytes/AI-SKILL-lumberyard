# Using Profiler for Networking: Using Replica View, Chunk Type View

<a id="source-using-replica-view"></a> <a id="source-chunk-type-view"></a>

Under replica view, the table reports how much data each replica consumed during a given frame.

**To change the view to Replica**
+  On the toolbar, choose **Replica**.

In the graphs above the toolbar, every replica shows up in its own assigned color. Replica view reports the following:
  + ** Bytes Sent** – Reports, for a given frame, the bandwidth in bytes the object sent.

+ **Bytes Received** – Reports, for a given frame, the bandwidth in bytes the object received.

**To display or hide an individual line in the graph**
+ Double-click the matching row in the tree.

The toolbar additionally provides these options:
  + **Hide All** – Conceals the line graphs for every replica in the table.

+ **Show All** – Reveals the line graphs for every replica in the table.

+ **Hide Selected** and **Show Selected** – Hold **Ctrl+click** to pick individual replicas in the table, then click **Hide Selected** or **Show Selected** to hide or reveal the graphs for the replicas you chose.

+ **Display Range** – Sets how many frames the graph shows, with the frame you've currently selected sitting in the middle. Use it to zoom into or out of the data.

**To display replica chunk details for a particular replica**
+ Click its details icon.

The graph plots the bytes sent and received for a replica chunk, data set, and RCP.

This details view lets you learn which replica chunk types a given replica draws on, how much data each of those chunk types consumes, and how much bandwidth individual data sets and RPCs use.

**Tip**
Click **Expand All** to lay out every replica chunk across all replicas, plus every data set and remote procedure call (RPC) inside each replica chunk.

**To use the Replica Activity profiler tree view**
+ Do one of the following:
  + Pick a row to light up its matching line in the graph.
  + Double-click a row to show or hide that row's graph.

The information on offer is:
  + **Display Name** – The debug name tied to the table's matching row.

+ **Sent Bytes** – The byte count sent for an item, counting everything its children sent.

+ **Received Bytes** – The byte count received by an item, counting everything its children received.

### Chunk Type View

Chunk type view tells you how much data each chunk type used over a given frame. It's handy for gauging how much information one system might be consuming across every entity.

**To change the view to Chunk Type**
+ On the toolbar of the main detail page for **Replica activity**, choose **Chunk Type**.

The chunk type view reports how much data one replica chunk type is consuming over a given frame.

**To inspect chunk type details**
+ Click the details icon for the chunk type.

The details window reveals which replicas draw on a chunk type's bandwidth, how much data they consume, and how much data the individual data sets and RPCs use.

As you did before, you can open up the items in the tree to view detailed information about each one.


Prerequisites: [owning section or bus context](prerequisites.md).
