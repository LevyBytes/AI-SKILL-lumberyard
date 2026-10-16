# Audio System Overview: Audio System Overview, Gems, Components, Content

<a id="source-audio-system-overview"></a> <a id="source-audio-system-overview-1"></a> <a id="source-gems"></a> <a id="source-components"></a> <a id="source-content"></a>

Lumberyard's audio system is built from Gems, components, and content.

### Gems

Lumberyard provides two audio Gems:
+ **AudioSystem**
+ **AudioEngineWwise**

AudioEngineWwise is the audio engine implementation Lumberyard supplies for Audiokinetic Wwise. What an audio engine implementation does is take the generic state requests of the Audio Translation Layer (ATL) and turn them into concrete calls on the audio middleware API. On top of that, it stands up the file-I/O and memory-allocation hooks at the low level that the audio middleware depends on.

The AudioEngineWwise Gem leans on the AudioSystem Gem. Enabling both is the recommended path to working audio, though the AudioSystem Gem stands alone with no dependencies and can run by itself. That keeps the door open for other audio middleware Gems to be written and swapped in for AudioEngineWwise.

Lumberyard audio Gems are made up of these modules:

****

| Module | Description |
| --- | --- |
| Audio System | Belongs to the Audio System Gem. Holds the audio translation layer (ATL) code and tracks the state of Lumberyard's audio system. Most of it runs on the audio thread, while also syncing up with the main thread. |
| Audio System Editor | A Lumberyard Editor plugin within the Audio System Gem. Houses the **Audio Controls Editor** (ACE) for creating and managing ATL controls. |
| Audio Engine Wwise | Belongs to the Audio Engine Wwise Gem. Carries the implementation of `AudioSystemImplementation` interfaces for Wwise and all the Audiokinetic APIs. It's the sole module linked against the Wwise SDK, and it can be set up to use either Wwise LTX or the full Wwise. |
| Audio Engine Wwise Editor | A Lumberyard Editor plugin within the Audio Engine Wwise Gem. This extra module is the one the **Audio Controls Editor** loads whenever Lumberyard runs on Wwise. |

### Components

The core audio components in Lumberyard Editor let you fire off sound effects, play ambient music, shift sound variables through RTPC, add environmental effects, drop listeners that stand in as virtual microphones, and more. For the full roster, see [Audio Components](audio-components.md).

### Content

Lumberyard audio comes with the following content:

****

| Content | Description |
| --- | --- |
| Media | At runtime Lumberyard loads soundbanks along with loose media. Those media files are compiled and produced by the audio middleware authoring tools. |
| Project | The audio middleware authoring tools rely on a project to organize source audio files, tweak sounds and settings, and turn out runtime-ready media. The Audio Controls Editor draws on that project too, helping map ATL controls onto their audio middleware counterparts. |
| ATL Libraries | While mapping ATL controls onto their audio middleware counterparts, the audio system spits out ATL libraries stored as XML files. At startup Lumberyard loads these and seeds the ATL with runtime data so the game can drive the audio system. |
