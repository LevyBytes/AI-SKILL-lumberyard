# Debugging the AZ Code Generator Utility: Setting Xcode Debug Arguments

<a id="source-setting-xcode-debug-arguments"></a>

To wire up debugging of AZ Code Generator from Xcode, work through the steps below.

**To debug AZ Code Generator from Xcode**

1.  Work through the macOS debugging setup described in [Prerequisites](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-utility-debugging.md#az-code-gen-utility-debugging-prerequisites).

1.  Within Xcode, from the **Product**, **Scheme** menu, pick **AzCodeGenerator**.

1.  Down at the bottom of the **Product**, **Scheme** menu, pick **Edit Scheme**.

1.  Beneath **Arguments, **add a fresh entry under **Arguments Passed On Launch** holding your debug arguments.

1.  Beneath **Info**, from the **Executable** drop down, pick **Other**.

1.  Browse to the directory `dev/BinMac64.Debug/azcg/AzCodeGenerator`.

1.  Click **Choose**.

1.  **Close** the scheme editor.

1.  Pick **Product, Run** to launch the debugger.


Prerequisites: [owning command, object or section context](prerequisites.md).
