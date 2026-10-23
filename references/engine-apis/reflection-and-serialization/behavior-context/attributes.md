# Behavior Context: Attributes, Class Reflection Examples

<a id="source-attributes"></a> <a id="source-class-reflection-examples"></a>

The built-in attributes covered in this section are what you use to decorate a class.

**Category**
The editor uses this to sort the object into a list.
Type: `string`
You can nest categories with the forward slash (`/`) separator, as shown below:

```
Attribute(AZ::Script::Attributes::Category, "Gameplay/Triggers")
```

**ExcludeFrom**
A flag that, if set, keeps this object hidden from particular kinds of exposure. Its main use is for internal objects that scripts are not meant to reach.
Type: `AZ::Script::Attributes::ExcludeFlags`
Possible values: `List`, `Documentation`, `Preview`, `All`

| Value | Description |
| --- | --- |
| `List` | Keeps the object out of editor lists. |
| `Documentation` | Leaves the object out of self-documentation. |
| `Preview` | Leaves the object out of preview builds unless it is turned on by hand. |
| `All` | Hides the object from every use. |

**Storage**
Names who owns the memory storage for the reflected object.
Type: `AZ::Script::Attributes::StorageType`
Possible values: `ScriptOwn`, `RuntimeOwn`, `Value`

| Value | Description |
| --- | --- |
| `ScriptOwn` | The script system (Lua, for example) owns and maintains the memory. This is the default. |
| `RuntimeOwn` | Native C++ code manages the memory. |
| `Value` | The object is stored by value inside the script system's virtual machine (VM). |

**ConstructibleFromNil**
Says whether the class is constructed by default when nil comes in.
Type: `bool`
Possible values: `true`, `false`

**ClassNameOverride**
Gives a custom script-reflection name that differs from the behavior context name.
Type: `string`

**Ignore**
Says whether the element takes part in script reflection.
Type: `bool`
Possible values: `true`, `false`

**Deprecated**
Flags a reflected class, method, EBus, or property as deprecated.
Type: `bool`
Possible values: `true`, `false`

**ToolTip**
The editor uses this to surface extra information in a tool tip.
Type: `string`

### Class Reflection Examples

Classes reflected for scripting turn into objects you can instance in Lua, as shown below:

```
local myObj = MyClass()
```

Classes may also declare custom constructors for scripting. The constructor below, for instance, switches on a custom constructor that takes an integer:

```
behaviorContext->Class<MyClass>("MyClass")
    ->Constructor<int>()
;
```

That constructor lets the class be instantiated in Lua like this:

```
-- Constructor in Lua 
local myClass = MyClass(10)
```


Prerequisites: [owning section or bus context](classes.md).
