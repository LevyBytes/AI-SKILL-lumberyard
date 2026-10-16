# Working with Amazon Lumberyard systems APIs: Working with Amazon Lumberyard systems APIs

<a id="source-working-with-amazon-lumberyard-systems-apis"></a> <a id="source-working-with-amazon-lumberyard-systems-apis-1"></a>

Amazon Lumberyard ships a range of APIs for reaching and driving key parts of the Lumberyard engine from your game, among them a new in-game console and a new event management system.

You call these C++ APIs from your own code, and they supply core infrastructure for your game — messaging and communications plus an in-game console that supports variables and functors.

You'll find these APIs declared in the headers below:
+ Event.h (in %`INSTALL_ROOT`%\dev\Code\Framework\AzCore\AzCore\EBus\) for [AZ::Event](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-event.md)
+ IConsole.h (in %`INSTALL_ROOT`%\dev\Code\Framework\AzCore\AzCore\IConsole\) for [AZ::Console](az-console/overview.md)
+ Interface.h (in %`INSTALL_ROOT`%\dev\Code\Framework\AzCore\AzCore\Interface\) for [AZ::Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-interface.md)

Some of these systems APIs supersede functionality from earlier versions or offer alternatives — for instance AZ::Console in place of CryConsole, and AZ::Event in place of EBus.

For the C++ API reference docs, see the [Amazon Lumberyard C++ API Reference].

**Topics**
+ [AZ::Console](az-console/overview.md)
+ [AZ::Event<...>](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-event.md)
+ [AZ::Interface&lt;T&gt;](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-interface.md)
