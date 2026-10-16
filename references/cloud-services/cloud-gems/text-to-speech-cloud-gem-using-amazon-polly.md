# Text to Speech Cloud Gem \(Using Amazon Polly\): Text to Speech Cloud Gem \(Using Amazon Polly\), Text to Speech Cloud Gem (Using Amazon Polly)

<a id="source-text-to-speech-cloud-gem-using-amazon-polly"></a> <a id="source-text-to-speech-cloud-gem-using-amazon-polly-1"></a>

****

| --- |
|  This cloud Gem is deprecated and no longer supported. Part of its functionality is broken because it relies on the Cloud Gem Portal, which Lumberyard 1.28 removed. Documentation for this Gem from earlier Lumberyard releases lives in the [Documentation Archive].  |

With the Text-to-Speech (TTS) Cloud Gem you can enrich gameplay and workflows using synthesized speech. The Cloud Canvas Text-to-Speech (TTS) Cloud Gem runs on [Amazon Polly], a text-to-speech service that converts text into lifelike speech. Polly supplies dozens of lifelike voices spanning many languages. It also derives lip synchronization from whatever text you supply. The audio it generates, along with [speech mark] files, can be imported into your dialogue system. As things stand, the Text-to-Speech Gem can play back PCM ([pulse-code modulation]) files.

There are two ways to put the text-to-speech service to work:
+ Bundle prepared speech content with your game so clients have it on hand right away.
+ Have your clients call the Amazon Polly service to generate speech from text while the game runs.

With the first option, you author up front the voices and dialogue your players will need and keep them on the client. That spares the client from reaching back to the backend to produce and pull down lines you already know it requires. The cost of doing so is that the client has to hold those files locally.
