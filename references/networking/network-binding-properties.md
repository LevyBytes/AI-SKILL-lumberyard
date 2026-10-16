# Network Binding Properties: Network Binding Properties, Properties, RPCs

<a id="source-network-binding-properties"></a> <a id="source-network-binding-properties-1"></a> <a id="source-properties"></a> <a id="source-rpcs"></a>

Network binding only works once you have a [Creating a NetBindable Component](creating-a-net-bindable-component/network-binding-function-details.md).

### Properties

To set up network binding on a property, attach a `netSynched` table to that variable's description inside the `Properties` table.

```
local ExampleScript = {
    Properties = {
        Speed = {
            default = 0,   -- Supports numbers, strings, booleans, and nils for net bindings.
            min = 0,
            max = 100,
            step = 1,
            description = "Speed in m/s for the ...",
 
            -- If this table is missing, it is assumed the value is not networked.
            netSynched =
            {
                -- Optional fields
                OnNewValue = function(self) end, -- OnNewValue is called whenever the property has a
                                        -- new value. OnNewValue accepts one parameter,which
                                        -- is the entity table for the instance that changed.
 
                -- The following flags are mainly here for debugging and profiling convenience.
                Enabled = true,          -- Controls whether the field is network enabled. If 
                                        -- missing, assumes true.
                ForceIndex = 1 -- Valid example index; choose 1 through 32.    -- Profiling helper tool to force a property to use a
                                        -- specific DataSet to make understanding what data is 
                                        -- being used where easier.
            }
        }
    }
}
return ExampleScript
```

Once a property carries networking, any edit to it propagates over the network.

### RPCs

To surface RPCs to scripts, add a new table within the component table but outside the properties table, as the example below illustrates.

```
local ExampleScript = {
    Properties = {
        -- ...
    },
  
    -- Table of remote procedure calls (RPCs) that the script wants to implement.
    NetRPCs =
    {
        RPCNoParam = {
            OnMaster = function(self) return true end, -- The function to be called on the Primary Script.
                                  -- The function should return a bool value that 
                                  -- indicates whether or not proxy components can 
                                  -- execute the RPC on themselves. Required.
            OnProxy = function(self) end,  -- The function to be called on the Proxy Script. 
                                  -- This function is optional and can be excluded if 
                                  -- the master never allows proxies to execute the function call.
        }
    }
}
 
return ExampleScript
```

Calling an RPC works the same as calling any other function; the calling script never has to name `OnMaster/OnProxy`. For instance, invoke RPCs as shown below.

```
self.NetRPCs.RPCNoParam()
self.NetRPCs.RPCParam(1.0)
```
