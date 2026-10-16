# Script Canvas Errors and Troubleshooting: Script Canvas Errors and Troubleshooting

<a id="source-script-canvas-errors-and-troubleshooting"></a> <a id="source-script-canvas-errors-and-troubleshooting-1"></a>

Script Canvas gives you a way to catch and report errors, which usually stem from invalid conditions.

For error management in C++, Script Canvas offers these macros:

```
#define SCRIPTCANVAS_NODE_DETECT_INFINITE_LOOP(node)
#define SCRIPTCANVAS_RETURN_IF_NOT_GRAPH_RECOVERABLE(graph)
#define SCRIPTCANVAS_HANDLE_ERROR(node)
#define SCRIPTCANVAS_REPORT_ERROR(node, ...)
#define SCRIPTCANVAS_RETURN_IF_ERROR_STATE(node)
```

Drop these into a graph's execution, and once one trips it stops any node carrying an error from running.

You're able to spot errors that crop up in a graph at run time and wire in an error handler to deal with them — a graceful way to cope when a graph hits an invalid condition.

Runtime execution errors get routed to the **Event Handler** node, which you can use to log them however you like or to act on them as needed.

Raising and handling errors inside a graph's own execution is also possible. The short example below shows how **Error** and **Error Handler** nodes might flag a problem in data validation, which helps you steer toward a fix that keeps the graph stable.

Illustration: Example that notifies users of errors in data validation ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-errors-and-troubleshooting.md)).
