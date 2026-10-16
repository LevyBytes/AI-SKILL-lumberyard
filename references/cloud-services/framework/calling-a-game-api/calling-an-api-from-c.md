# Calling a Game API: Calling A Game Api, Game Clients, Overview, Calling a Game API, Calling an API from C++, Using the Client Component to Call an API

<a id="source-calling-a-game-api-game-clients"></a> <a id="source-overview"></a> <a id="source-calling-a-game-api"></a> <a id="source-calling-a-game-api-1"></a> <a id="source-calling-an-api-from-c"></a> <a id="source-using-the-client-component-to-call-an-api"></a>

Invoking your API operations is possible through C++, the client component, a request job, or Lua.

**Topics**
+ [Calling an API from C++](calling-an-api-from-c.md)
+ [Using Lua to Call an API](using-the-request-job-to-call-an-api.md)

### Calling an API from C++

One way to fire a service API from C++ is through an EBus event handler on the generated client component. The generated service request job class can also be used straight away. When the calls originate from a component, the client component tends to be the better fit. When you need to run a chain of operations, lean toward the job class.

### Using the Client Component to Call an API

Drawn from the `CloudGemLeaderboard` service API, the example below shows a component that fires `GetServiceStatusRequestJob`. The request's response can reach you in two ways:

1. Through an object derived from the service's response handler.

1. By hooking into the generated component's notification bus.

Both approaches appear in the example.
