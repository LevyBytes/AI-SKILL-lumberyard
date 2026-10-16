# Writing Your Own Interest Manager Attributes, Rules and Rule Handlers in C\+\+



```
// dev\Code\Framework\GridMate\GridMate\Replica\Interest\InterestDefs.h
  
    using InterestPeerSet = unordered_set<PeerId>;
 
    /**
     * InterestMatchResult: a structure to gather new matches from handlers.
     * Passed to handler within matching context when handler's Match method is invoked.
     * User must fill the structure with changes that handler recalculated.
     *
     * Specifically, the changes should have all the replicas that had their list of associated peers modified.
     * Each entry replica - new full list of associated peers.
     */
    class InterestMatchResult : public unordered_map<ReplicaId, InterestPeerSet> {};
```

How your rule handler pairs up rules with attributes is entirely your call. So you have a place to begin, GridMate hands you a few basic base classes for rules and attributes, shown in the code below.

```
// dev\Code\Framework\GridMate\GridMate\Replica\Interest\InterestDefs.h
 
    /**
    *  Base class for interest rules.
    */
    class InterestRule
    {
    public:
        explicit InterestRule(PeerId peerId, RuleNetworkId netId)
            : m_peerId(peerId)
            , m_netId(netId)
        {}
 
        PeerId GetPeerId() const { return m_peerId; }
        RuleNetworkId GetNetworkId() const { return m_netId; }
 
    protected:
        PeerId m_peerId; ///< the peer this rule is bound to
        RuleNetworkId m_netId; ///< network id
    };
    ///////////////////////////////////////////////////////////////////////////
 
 
    /**
    *  Base class for interest attributes.
    */
    class InterestAttribute
    {
    public:
        explicit InterestAttribute(ReplicaId replicaId)
            : m_replicaId(replicaId)
        {}
 
        ReplicaId GetReplicaId() const { return m_replicaId; }
 
    protected:
        ReplicaId m_replicaId; ///< Replica id this attribute is bound to
    };
```

To dig deeper and find worked examples, look at the code for `GridMate::BitmaskInterestHandler` and `GridMate::ProximityInterestHandler`. Those source files live under the Lumberyard directory `dev\Code\Framework\GridMate\GridMate\Replica\Interest`.


Prerequisites: [owning command, object or section context](overview.md), [full section setup and conditions](overview.md).
