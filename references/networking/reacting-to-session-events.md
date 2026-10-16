# Reacting to Session Events: Reacting to Session Events, Setup, Connect, Disconnect

<a id="source-reacting-to-session-events"></a> <a id="source-reacting-to-session-events-1"></a> <a id="source-setup"></a> <a id="source-connect"></a> <a id="source-disconnect"></a>

A good deal of session behavior runs asynchronously, since a function can be invoked even though its result frequently isn't ready right away. Network transfer time, server-side processing, or the time a response takes can all delay messages, for example.

In Lumberyard, the [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md) acts as an event bus that can broadcast events once asynchronous session functions finish. The walkthrough here covers wiring your application to the event bus and handling connecting to and disconnecting from it.

### Setup

Have your application derive a class from `GridMate::SessionEventBus::Handler`. That class needs to include certain overridden session events, though you don't have to implement every one of them. Here's an example.

```
class MyClass : public GridMate::SessionEventBus::Handler
{
    public:
        void OnSessionJoined(GridMate::GridSession* session) override;
        void OnMemberJoined(GridMate::GridSession* session, GridMate::GridMember* member) override;
        void OnMemberLeaving(GridMate::GridSession* session, GridMate::GridMember* member) override;
};
```

### Connect

Here's how to hook up to the session event bus and begin receiving session events.

```
void MyClass::Init()
{
    GridMate::IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

    if(gridMate)
    {
        GridMate::SessionEventBus::Handler::BusConnect(gridMate);
    }
}
```

### Disconnect

Here's how to drop off the session event bus and stop receiving session events.

```
void MyClass::Term()
{
    GridMate::IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

    if(gridMate)
    {
        GridMate::SessionEventBus::Handler::BusDisconnect(gridMate);
    }
}
```
