# Using a Different Wwise Version

<a id="source-using-a-different-wwise-version"></a> <a id="source-using-a-different-wwise-version-1"></a> <a id="source-configuring-an-earlier-version-of-wwise-for-lumberyard"></a> <a id="source-configuring-a-later-version-of-wwise-for-lumberyard"></a>

The versions Lumberyard officially supports are Wwise LTX 2018.1.2.6762 and Wwise full 2018.1.4.6807.

An older or newer Wwise build is an option too. Be aware, though, that Lumberyard has dropped support for versions 2016 and earlier.

### Configuring an Earlier Version of Wwise for Lumberyard

To move to the 2017 version of Wwise, work through this procedure.

**To configure Lumberyard for the 2017 version of Wwise**

1. Browse to the `lumberyard_version\dev\Gems\AudioEngineWwise\Code` directory.

1. Using a text editor, open `wwise_backwards_compatibility.README.txt`.

1. Work through the instructions in that file. What follows is an overview of them.

1. Grab a 2017 version of Wwise.

1. From the Wwise install directory, copy the `Wwise_version\SDK` directory across into the `lumberyard_version\3rdParty\Wwise` directory.

1. Using a text editor, open `lumberyard_version\dev\SetupAssistantConfig.json` and change the Wwise version recorded in it.

This points Lumberyard Setup Assistant at that particular version instead.

1. Drop in a `.json` file declaring the Wwise 2017 SDK for WAF.

1. With those steps finished, run Lumberyard Setup Assistant along with the `lmbr_waf configure` command to scan for errors.

Assuming none turn up, build Lumberyard Editor and Engine for Wwise 2017.

### Configuring a Later Version of Wwise for Lumberyard

Audiokinetic puts out new Wwise versions often. A later one may well play nicely with the version Lumberyard currently supports without forcing major code changes. That said, minor revisions can ship API updates that demand code changes in Lumberyard, and major revisions can demand code changes plus deeper migration.

To move up to a later Wwise version, run through the procedure below.

**To configure Lumberyard for a later version of Wwise**

1. Grab whichever Wwise version you want.

1. From the Wwise install directory, copy the `Wwise_version\SDK` directory across into the `lumberyard_version\3rdParty\Wwise\your_new_wwise_version` directory.

1. Using a text editor, open `lumberyard_version\dev\SetupAssistantConfig.json` and swap every occurrence of **2018.1.4.6807** for the version you downloaded.

This points Lumberyard Setup Assistant at the version you specify.

`SetupAssistantConfig.json` holds one section for **Wwise** and a separate one for **Wwise LTX**. Edit the **Wwise** section only.

1. Save `SetupAssistantConfig.json` and close it.

1. Launch Lumberyard Setup Assistant, then confirm on the **Install optional SDKs** page that the new Wwise SDK version is set up correctly.

You'll spot that Lumberyard Setup Assistant's setup instructions still cite Wwise 2018.1.4.6807. That text can be ignored.

1. Carry out the steps to upgrade [Wwise](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-wwise-upgrade.md).
