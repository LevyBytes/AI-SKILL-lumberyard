# Behavior Context: Event Handlers

<a id="source-event-handlers"></a>

Reflecting event handlers lets events be implemented straight from script.

**To implement an event handler**

1. Reflect an event handler for the EBus below:

```
   class TestBusMessages
       : public AZ::EBusTraits
   {
   public:
       virtual void    SetSum1(int) = 0;
       virtual int     GetSum1(int) = 0;
   };
   using TestBus = AZ::EBus<TestBusMessages>;
```

1. Write the event handler bindings, as in the example below:

```
   class TestBusHandler
       : public TestBus::Handler
       , public AZ::BehaviorEBusHandler
   {
   public:
       AZ_EBUS_BEHAVIOR_BINDER(TestBusHandler, "{CD26E702-6F40-4FF9-816D-4DCB652D97DF}", AZ::SystemAllocator,
               SetSum1,
               GetSum1); 
           void SetSum1(int d1) override
           {
               Call(FN_SetSum1, d1);
           } 
           int GetSum1(int d1) override
           {
               int result = 0;
               CallResult(result, FN_GetSum1, d1);
               return result;
           }
       };
```

It is this handler that ties a C++ EBus interface to a scripting language such as Lua.

1. Let the behavior context reflection know the event handler is available, as in the example below.

```
   behaviorContext.EBus<TestBus>("TestBus")->
       Handler<TestBusHandler>()->
       Event("SetSum1", &TestBus::Events::SetSum1)->
       Event("GetSum1", &TestBus::Events::GetSum1);
```

1. Optionally supply the implementation for the EBus handler, as in the example below.

```
   MyBusHandlerMetaTable1 = {
       SetSum1 = function(self, _1)
           -- custom handler code can go here!
           TestAssert(_1 == 1)
       end,
       GetSum1 = function(self, _1)
           -- custom handler code can go here!
           return _1
       end,
   } 
   handler = TestBus.Connect(MyBusHandlerMetaTable1)
```


Prerequisites: [owning section or bus context](classes.md).
