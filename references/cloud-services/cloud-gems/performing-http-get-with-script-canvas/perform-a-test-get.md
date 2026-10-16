# Performing HTTP GET with Script Canvas: Step 4: Perform a Test GET

<a id="source-step-4-perform-a-test-get"></a>

With the graph built, attach it to an entity and run a test.

**To test HTTP GET**

1. Inside Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. Within **Entity Inspector**, click **Add Component**.

1. Beneath **Scripting**, click **Script Canvas** to attach a **[Script Canvas](../../../scripting/script-canvas/script-canvas.md)** component to the entity.

1. Beneath **Script Canvas**, click the browse button (**...**).

1. From the **Pick Script Canvas** dialog box, select the canvas you built — for instance, **myhttpgettest (Script Canvas)** — and then click **OK**.

1. Should the Lumberyard console window not yet be open, press **`** or pick **Tools**, **Console** to open it. If it's already open and you'd like a clean slate, press **Ctrl+Shift+C**.

1. Press **Ctrl+G** to launch the level. The console reports that the operation succeeded and prints the response, as in the example below. The captured console excerpt includes a partial HTML response and formatted response headers; it is output, not a complete HTML program.

```text
general.enter_game_mode
Returned:
(Found resource management based identity pool %s.) - us-east-1:guid
(Found resource management based identity pool %s for authenticated access.) - us-east-1:guid
(CloudCanvas) - Anonymous Credentials pulled successfully for identity pool us-east-1:guid.
Disable Accelerators
(Script Canvas) - Success!
(Script Canvas) - 200.000000
(Script Canvas) - text/html
(Script Canvas) - <!doctype html>
<html>
<head>
    <title>Example Domain</title>

    <meta charset="utf-8" />
    <meta http-equiv="Content-type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <style type="text/css">
    body {
        background-color: #f0f0f2;
        margin: 0;
        padding: 0;
        font-family: "Open Sans", "Helvetica Neue", Helvetica, Arial, sans-serif;
        
    }
    div {
        width: 600px;
(Script Canvas) - 
{
  "date": "Mon, 23 Apr 2018 20:42:03 GMT",
  "etag": "\"1541025663+gzip+ident\"",
  "expires": "Mon, 30 Apr 2018 20:42:03 GMT",
  "last-modified": "Fri, 09 Aug 2013 23:54:35 GMT",
  "vary": "Accept-Encoding",
  "x-cache": "HIT",
  "cache-control": "max-age=604800",
  "content-type": "text/html",
  "content-length": "1270",
  "via": "network_information",
  "connection": "keep-alive",
  "server": "server_information"
}
```

Prerequisites: [owning section or bus context](add-nodes-to-perform-an-http-get-operation.md).
