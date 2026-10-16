# Writing Your Own Interest Manager Attributes, Rules and Rule Handlers in C\+\+

<a id="source-writing-your-own-interest-manager-attributes-rules-and-rule-handlers-in-c-marshalling-configuring-the-multiplayer-sample-for-amazon-gamelift-replicas-"></a> <a id="source-overview"></a> <a id="source-writing-your-own-interest-manager-attributes-rules-and-rule-handlers-in-c"></a> <a id="source-writing-your-own-interest-manager-attributes-rules-and-rule-handlers-in-c-1"></a>

You're free to bolt your own logic onto GridMate's interest manager system. Building a custom rule handler means inheriting from and implementing the `GridMate::BaseRulesHandler` C++ interface. Here is the code for the `BaseRulesHandler` class.

```
// dev\Code\Framework\GridMate\GridMate\Replica\Interest\RulesHandler.h
  
namespace GridMate
{
    class InterestManager;
 
    /**
    *  BaseRulesHandler: base handler class.
    *  RulesHandler's job is to provide InterestManager with matching pairs of attributes and rules.
    */
    class BaseRulesHandler
    {
    public:
        BaseRulesHandler()
            : m_slot(0)
        {}
 
        virtual ~BaseRulesHandler() { };
 
        /**
        *  Ticked by InterestManager to retrieve new matches or mismatches of interests.
        */
        virtual void Update() = 0;
 
        /**
        *  Returns result of a previous update.
        *  This only returns changes that happened on the previous tick, not the whole world state.
        */
        virtual const InterestMatchResult& GetLastResult() = 0;
 
        /**
        *  Called by InterestManager when the given handler instance is registered.
        */
        virtual void OnRulesHandlerRegistered(InterestManager* manager) = 0;
 
        /**
        *  Called by InterestManager when the given handler is unregistered.
        */
        virtual void OnRulesHandlerUnregistered(InterestManager* manager) = 0;
 
        /**
        *  Returns the InterestMananger that this handler is bound to, or nullptr if it's unbound.
        */
        virtual InterestManager* GetManager() = 0;
 
    private:
        friend class InterestManager;
 
        InterestHandlerSlot m_slot;
    };
} // namespace GridMate
```

The method worth noting is `GetLastResult`, whose return type is `InterestMatchResult`. At its core, `InterestMatchResult` is an unordered map tying each replica to the list of peers that ought to hold it. Should a peer be absent from a replica's list yet still hold the replica's proxy, the interest manager strips that proxy away. The declaration of the `InterestMatchResult` class appears below.
