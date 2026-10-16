# Editing Resource Manager Files: Editing Resource Manager Files, Using the Internal Editor, Using an External Editor, Notes

<a id="source-editing-resource-manager-files"></a> <a id="source-editing-resource-manager-files-1"></a> <a id="source-using-the-internal-editor"></a> <a id="source-using-an-external-editor"></a> <a id="source-notes"></a>

Within the **Cloud Canvas Resource Manager** dialog, the navigation pane holds several nodes standing in for text files kept on disk. One such example is the [resource-template.json ](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-json-file-nodes.md#cloud-canvas-ui-rm-resource-template-json) node.

A template file's child nodes each correspond to one section of that parent template file. These children make it easier to find and edit the resource definition sections inside the parent template file.

### Using the Internal Editor

Pick a text file node in the navigation pane and its contents, along with the text editing controls, appear in the **Cloud Canvas Resource Manager** detail pane. The detail pane lets you read and edit what's in the file. The **Edit**, **Search** menu item finds text, while the **Previous** and **Next** buttons step you between matches. Once you've edited a file, save it by clicking **Save** in the toolbar or by choosing **File**, **Save**.

**Note**
Whatever you change inside a template file's child nodes always gets written back to the parent node template file.

### Using an External Editor

Rather than editing files in the **Cloud Canvas Resource Manager**, you can hand the job to an external script editor. Which editor that is gets set in Lumberyard Editor.

**To specify an external script editor**
+ In Lumberyard Editor, click **File**, **Global Preferences**, **Editor Settings**, **General Settings**, **Files**, **External Editors**, **Scripts Editor**.

**To open a file in an external script editor**
+ Right-click the file in the navigation pane and choose **Open in script editor**:

To put the template file's path on the clipboard, right-click the file in the navigation pane and choose **Copy path to clipboard**.

### Notes

Note the following:
+ Opening a template file's child node in a script editor actually opens the whole (parent) file for editing.
+  When your project files sit under source control, Lumberyard asks you to check them out before they can be edited. The source control icon in the toolbar updates on the fly to reflect the source-control status of whichever file is selected.
+  Should a file's on-disk contents change while you still have unsaved edits in the editor, Lumberyard asks whether to pull the updated contents from disk and overwrite the modified contents in the editor.
