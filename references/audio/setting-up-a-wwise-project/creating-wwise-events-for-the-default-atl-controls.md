# Setting up a Wwise Project: Creating Wwise Events for the Default ATL Controls

<a id="source-creating-wwise-events-for-the-default-atl-controls"></a>

**To create Wwise events for the default ATL controls**

1. Open the Wwise project if it isn't open already.

1. Click the **Events** tab.

1. Beneath the **Default Work Unit**, pick or make a directory to hold default ATL controls.

1. Right-click that directory to bring up the context menu, then choose **New Child**, **Empty Event**.

1. Make five empty events with these names:
   + **do_nothing**
   + **get_focus**
   + **lose_focus**
   + **mute_all**
   + **unmute_all**
**Note**
The **get_focus** and **unmute_all** events unmute the Master Audio Bus.
The **lose_focus** and **mute_all** events mute the Master Audio Bus.

1. Save the project.

1. [Generate soundbanks](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-wwise-project-setting-up.md#audio-wwise-generating-new-soundbanks).

1. Within Lumberyard Editor, open the **Audio Controls Editor**.

1. Map these Wwise events onto the default ATL controls.

1. Choose **File**, **Save All**.
