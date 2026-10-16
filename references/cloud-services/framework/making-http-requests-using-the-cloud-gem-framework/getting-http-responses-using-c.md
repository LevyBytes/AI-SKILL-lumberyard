# Making HTTP Requests Using the Cloud Gem Framework: Getting HTTP Responses Using C++

<a id="source-getting-http-responses-using-c"></a>

Receiving these notifications in C++ means writing a component derived from `HttpClientComponentNotificationBus::Handler`. That class has to supply `OnHttpRequestSuccess` and `OnHttpRequestFailure` and belongs on the same entity that carries the `HttpClientComponent` in your level.



Prerequisites: [owning section or bus context](http-request-examples.md).
