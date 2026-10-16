# Basic Structure of a Component Entity Lua Script: Basic Structure of a Component Entity Lua Script, Built-in Types and Methods

<a id="source-basic-structure-of-a-component-entity-lua-script"></a> <a id="source-basic-structure-of-a-component-entity-lua-script-1"></a> <a id="source-built-in-types-and-methods"></a>

A script meant to act as a component holds a table (called the script table) that supplies the script's functionality. Lua handles this table the way it would a class. Typically a script table is built from these pieces:
+ An optional `Properties` table nested inside the script table. The `Properties` table gives you an interface for tailoring the script's behavior from within the editor.
+ An `OnActivate()` function the engine invokes when the entity carrying the script becomes active.
+ An `OnDeactivate()` function the engine invokes when the entity carrying the script becomes inactive.

A bare-bones script appears in the following example.

```
-- ScriptName.lua 

local ScriptName = 
{
    Properties =
    {
        -- Property definitions
    }
}

function ScriptName:OnActivate()
     -- Activation Code
end

function ScriptName:OnDeactivate()
     -- Deactivation Code
end

return ScriptName
```

For every Lua script component, Lumberyard builds a table known as the entity table. The script table inside the referenced script serves as the metatable for that entity table. As a result of this link, any time a method in the script runs, the self parameter (implicit in most cases) points at the entity table.

The entity table then has access to the following properties and methods:
+ A `Properties` table cloned from the script table's `Properties` table, with default values supplied wherever they apply.
+ An `entityId` property holding an `EntityId` object that points at the current entity.
+ An `IsMaster` function the script can call to find out whether the script presently running lives on the primary node or a proxy node. It is available only when the script component has networking enabled.

### Built-in Types and Methods

The Lumberyard engine ships a range of types and methods handy for building games. A great many of these types and methods show up in the class view found in Lumberyard's Lua IDE. To learn more about that class view, see [Lua Editor](lua-editor/lua-editor-debugging-tutorial.md).
