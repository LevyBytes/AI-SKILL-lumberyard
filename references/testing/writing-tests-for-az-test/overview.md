# Writing Tests for AzTest

<a id="source-writing-tests-for-aztest-profiling-testing-and-debugging-game-projects-texture-settings-editor"></a> <a id="source-overview"></a> <a id="source-writing-tests-for-aztest"></a> <a id="source-writing-tests-for-aztest-1"></a>

No game project can do without automated testing. Lumberyard supplies AzTest together with the AZ test scanner so you can automate it. The focus here is on authoring the tests themselves; for the build-and-run side covering unit and integration tests, refer to [Using AZ Test Scanner](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/testing-aztestscanner.md).

For unit and integration testing, both Lumberyard and AzTest build on the [GoogleTest] and [GoogleMock] frameworks. As you author tests, it is a good idea to keep the matching documentation on hand.

There are three parts to testing code with AzTest: set the module up for testing, author the tests, and establish global environments.
