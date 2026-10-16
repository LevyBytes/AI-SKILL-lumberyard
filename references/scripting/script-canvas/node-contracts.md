# Node Contracts: Node Contracts

<a id="source-node-contracts"></a> <a id="source-node-contracts-1"></a>

To decide which of a node's slots may join to which other slots, Script Canvas relies on contracts. Each contract carries validation rules that block runtime connections between configurations that don't belong together, and the Script Canvas editor leans on those same contracts to stop users from forming invalid operations.

Script Canvas comes with a built-in set of contracts that validate nodes reflected to the behavior context. When you author a custom node, you're free to create contracts or attach them straight onto slots.

Here's how a contract on a custom node looks, taken from the **Delay** node:

```
ScriptCanvas_In(ScriptCanvas_In::Name("In", "When signalled, execution is delayed at this node in accordance with the specified properties.")
                ScriptCanvas_In::Contracts({ DisallowReentrantExecutionContract }));
```

Here the **In** slot gets the `DisallowReentrantExecutionContract`, which keeps the node's **Out** slot from wiring straight back into its own **In** slot.

A slot can carry several contracts, and frequently does.
